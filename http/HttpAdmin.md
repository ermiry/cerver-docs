# HttpAdmin

`#include <cerver/http/http.h>`. This page describes `cerver/http/core/admin.h`, `cerver/http/core/metrics.h`, `cerver/http/core/stats.h` and the stats of `cerver/http/routes/route.h`.

A web cerver can answer its own state: its version, the requests of each route, its threads, the disks, the workers, and the metrics for Prometheus. These routes are off by default, **and when they are on they are public until you set their authentication**.

## Usage

The admin routes with a key, in a group of their own:

``` c
#include <signal.h>
#include <stdlib.h>
#include <string.h>

#include <openssl/crypto.h>

#include <cerver/http/http.h>

static Cerver *web_cerver = NULL;
static const char *admin_key = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// returns 0 when the request has the key
static unsigned int admin_authenticate (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) http_receive;

	const char *key = http_request_get_custom_header (request, "X-Admin-Key");
	const size_t length = strlen (admin_key);

	return (
		key && (strlen (key) == length) && !CRYPTO_memcmp (key, admin_key, length)
	) ? 0 : 1;

}

// GET /api/hello
static void hello_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "hello");

}

static void configure (HttpCerver *http_cerver) {

	// the admin routes go in the first group
	(void) http_cerver_group_create (http_cerver, "internal");

	http_cerver_enable_admin_routes (http_cerver, true);
	http_cerver_enable_admin_routes_authentication (http_cerver, HTTP_ROUTE_AUTH_TYPE_CUSTOM);
	http_cerver_admin_routes_set_authentication_handler (http_cerver, admin_authenticate);
	http_cerver_register_admin_file_system (http_cerver, "/");

	HttpGroup *api = http_cerver_group_create (http_cerver, "api");
	(void) http_group_get (api, "hello", hello_handler);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	admin_key = getenv ("ADMIN_KEY");
	if (!admin_key || !*admin_key) return retval;

	cerver_init ();

	web_cerver = cerver_create_web ("admin", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		configure (http_cerver_get (web_cerver));

		// only this machine can connect
		if (!cerver_set_bind_address (web_cerver, "127.0.0.1")) {
			retval = cerver_start (web_cerver) ? 1 : 0;
		}

		// a second signal can not use a cerver that is being released
		(void) signal (SIGINT, SIG_IGN);
		(void) signal (SIGTERM, SIG_IGN);

		(void) cerver_teardown (web_cerver);
	}

	cerver_end ();

	return retval;

}
```

It links with `-lcrypto` too, for `CRYPTO_memcmp ()`.

``` bash
$ export ADMIN_KEY=$(openssl rand -hex 32)
```

``` bash
$ curl http://127.0.0.1:8080/internal/cerver/info
{"error": "Failed to authenticate!"}
$ curl -H "X-Admin-Key: $ADMIN_KEY" http://127.0.0.1:8080/internal/cerver/info
{...}
$ curl -H "X-Admin-Key: $ADMIN_KEY" http://127.0.0.1:8080/internal/cerver/metrics
# HELP cerver_info The version of cerver.
# TYPE cerver_info gauge
...
```

## Concepts

### The routes

| Route | What it answers |
|---|---|
| `GET cerver/info` | The version of cerver and the info of this one |
| `GET cerver/stats` | The requests, their times and their sizes by route, the responses by status, and the clients that left |
| `GET cerver/stats/filesystems` | The space of the disks that were registered |
| `GET cerver/stats/workers` | The state of the workers that were registered, see [[Workers]] |
| `GET cerver/metrics` | The metrics, in the text format of Prometheus |

They go after the prefix of **the first group** that was created, or under the main route when the cerver has routes of the first API (see [[Routes]]). They do not take the authentication of that group: they only have the one of `http_cerver_enable_admin_routes_authentication ()`.

### Keep them private

They tell the version, every path of the API and how much it is used, so they are not for the public. Set the authentication, and use as well a port that the internet does not reach. The group of the admin routes can be served only in another listener:

<!-- check: body -->
``` c
// it has to be the first group: the admin routes go in it
u32 internal = 0;
if (!cerver_listener_add (cerver, "127.0.0.1", 9091, &internal)) {
	HttpGroup *admin = http_cerver_group_create (http_cerver, "internal");
	http_group_set_listener (admin, internal);

	http_cerver_enable_admin_routes (http_cerver, true);
	http_cerver_enable_admin_routes_authentication (http_cerver, HTTP_ROUTE_AUTH_TYPE_BEARER);
}
```

Create that group before any other, and do not register an `HttpRoute`: if not, the admin routes stay in the public port. `cerver/metrics` and the others also count the requests of the public one.

The types of authentication are the ones of [[HttpAuth]].

### The metrics

The metrics have the uptime, the responses by status, the requests that were rejected by a limit or a timeout, the clients that left, the threads of the pool and its queue, and for each endpoint its requests, its bytes and a histogram of its times. The path of a metric is the one of the route, like `/items/:id`, and not the one of the request, so a client can not create new series.

A Prometheus with a bearer token reads them with:

``` yaml
scrape_configs:
  - job_name: api
    metrics_path: /internal/cerver/metrics
    authorization:
      credentials_file: /etc/prometheus/token
    static_configs:
      - targets: ["127.0.0.1:9091"]
```

The counters start at 0 each time that the cerver starts.

### From a browser

A page of another origin reads these routes with `http_cerver_enable_admin_cors_headers ()`. The origin is the one of `http_cerver_admin_set_origin ()`, or the one of the request when it is in the whitelist of [[HttpSecurity]]. With authentication they also have `Access-Control-Allow-Credentials: true`. The preflight of an allowed origin is answered without it, only with the headers of CORS; every other request needs it. Even so, prefer to read the protected routes from a server: a page needs the credentials in the browser.

### The stats of one route

Each method of a route keeps its stats, and many threads change them at the same time: read a copy with `http_route_stats_snapshot ()`.

## Reference

### The routes

The setters are called before `cerver_start ()`, and ignore a `NULL` cerver.

#### `http_cerver_enable_admin_routes ()`

``` c
void http_cerver_enable_admin_routes (HttpCerver *http_cerver, const bool enable);
```

Adds the admin routes. The default is `false`.

#### `http_cerver_enable_admin_info_route ()`

``` c
void http_cerver_enable_admin_info_route (HttpCerver *http_cerver, const bool enable);
```

Sets whether `cerver/info` is one of them. The default is `true`.

#### `http_cerver_enable_admin_head_handlers ()`

``` c
void http_cerver_enable_admin_head_handlers (HttpCerver *http_cerver, const bool enable);
```

Adds a handler for `HEAD` to each one. The default is `false`, and then the one of `GET` answers it in a cerver that uses groups.

#### `http_cerver_enable_admin_options_handlers ()`

``` c
void http_cerver_enable_admin_options_handlers (HttpCerver *http_cerver, const bool enable);
```

Adds a handler for `OPTIONS` to each one, with the same authentication. The default is `false`.

#### `http_cerver_register_admin_file_system ()`

``` c
void http_cerver_register_admin_file_system (HttpCerver *http_cerver, const char *path);
```

Adds the file system of a path to `cerver/stats/filesystems`. The path is copied, up to 127 bytes.

#### `http_cerver_register_admin_worker ()`

``` c
void http_cerver_register_admin_worker (HttpCerver *http_cerver, const Worker *worker);
```

Adds a worker to `cerver/stats/workers`. The worker has to live as long as the cerver.

#### `http_cerver_admin_routes_set_custom_data ()`

``` c
void http_cerver_admin_routes_set_custom_data (HttpCerver *http_cerver, void *custom_data);
```

Sets the custom data of the admin routes.

#### `http_cerver_admin_routes_set_delete_custom_data ()`

``` c
void http_cerver_admin_routes_set_delete_custom_data (
	HttpCerver *http_cerver, void (*delete_custom_data)(void *)
);
```

Sets the function that releases that data with the cerver. The default, `NULL`, does not release it.

### Their authentication

#### `http_cerver_enable_admin_routes_authentication ()`

``` c
void http_cerver_enable_admin_routes_authentication (
	HttpCerver *http_cerver, const HttpRouteAuthType auth_type
);
```

Sets the type of authentication. By default there is none.

#### `http_cerver_admin_routes_set_authentication_handler ()`

``` c
void http_cerver_admin_routes_set_authentication_handler (
	HttpCerver *http_cerver,
	unsigned int (*authentication_handler)(
		const HttpReceive *http_receive,
		const HttpRequest *request
	)
);
```

Sets the function that authenticates with `HTTP_ROUTE_AUTH_TYPE_CUSTOM`. It returns 0 to accept the request and 1 to reject it.

#### `http_cerver_admin_routes_auth_set_decode_data ()`

``` c
void http_cerver_admin_routes_auth_set_decode_data (
	HttpCerver *http_cerver,
	void *(*decode_data)(void *), void (*delete_decoded_data)(void *)
);
```

Sets the function that creates the decoded data from the claims of a token, and the one that releases it.

#### `http_cerver_admin_routes_auth_decode_to_json ()`

``` c
void http_cerver_admin_routes_auth_decode_to_json (HttpCerver *http_cerver);
```

The decoded data is a string with the json of the claims.

### Their CORS

#### `http_cerver_enable_admin_cors_headers ()`

``` c
void http_cerver_enable_admin_cors_headers (HttpCerver *http_cerver, const bool enable);
```

Adds the CORS headers to the admin responses. The default is `false`.

#### `http_cerver_admin_set_origin ()`

``` c
void http_cerver_admin_set_origin (HttpCerver *http_cerver, const char *domain);
```

Sets the only origin of those headers, that every admin response has then. It is copied.

### Metrics

#### `http_cerver_metrics_generate ()`

``` c
String *http_cerver_metrics_generate (const HttpCerver *http_cerver);
```

Returns the metrics as a text, released with `str_delete ()`. Without memory it is `NULL` or empty. It is for a route of your own; its content type is `HTTP_METRICS_CONTENT_TYPE`.

### Stats

#### `http_route_stats_snapshot ()`

``` c
void http_route_stats_snapshot (const HttpRouteStats *route_stats, HttpRouteStats *snapshot);
```

Copies the stats of a method of a route, with the mean values. An `HttpRoute` has them in `stats`, by method.

#### `http_route_file_stats_snapshot ()`

``` c
void http_route_file_stats_snapshot (
	const HttpRouteFileStats *file_stats, HttpRouteFileStats *snapshot
);
```

Copies the stats of the uploads of a route, with the mean values.

#### `http_route_stats_duration_buckets ()`

``` c
const double *http_route_stats_duration_buckets (void);
```

Returns the 11 limits of the histogram, in seconds: from 0.005 to 10.

#### `http_cerver_all_stats_print ()`

``` c
void http_cerver_all_stats_print (const HttpCerver *http_cerver);
```

Prints the stats of the routes of the first API and of the requests of a cerver in the log.

#### `http_cerver_routes_stats_print ()`

``` c
void http_cerver_routes_stats_print (const HttpCerver *http_cerver);
```

Prints how many routes of the first API there are.

#### `http_cerver_route_stats_print ()`

``` c
void http_cerver_route_stats_print (const HttpRoute *route);
```

Prints the stats of a route of the first API and of its children.

## See also

- [[HttpAuth]]: the types of authentication
- [[Routes]]: groups and listeners
- [[Workers]]: the workers of an application
- [[Admin]]: the admin connections of a cerver that is not web
