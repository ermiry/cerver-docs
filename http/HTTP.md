# HTTP

`#include <cerver/http/http.h>`, that includes the core of cerver and every header of HTTP. This page describes `cerver/http/core/http.h`, `core/handler.h` and most of `core/settings.h`.

A **web cerver** is a cerver of type `CERVER_TYPE_WEB`: it speaks HTTP/1.1, finds the route of each request, and runs your handler in one of its threads. Everything that belongs to HTTP, its routes, limits, authentication and stats, is in its `HttpCerver`; the rest, like the threads or the address, is configured like in any other [[Cerver]].

## Usage

A complete server with one route, `GET /hello`:

``` c
#include <signal.h>

#include <cerver/http/http.h>

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// GET /hello
static void hello_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (
		http_receive, HTTP_STATUS_OK, "Hello from cerver!"
	);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("hello", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		http_cerver_set_not_found_handler (http_cerver);

		HttpGroup *root = http_cerver_group_create (http_cerver, "/");
		(void) http_group_get (root, "hello", hello_handler);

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

Build it with `-D _GNU_SOURCE`, that the headers require, and run it:

``` bash
gcc -D _GNU_SOURCE hello.c -o hello -l cerver
./hello
```

``` bash
$ curl http://127.0.0.1:8080/hello
{"msg": "Hello from cerver!"}
```

1. **`cerver_create_web ()`** creates a TCP and IPv4 cerver with its `HttpCerver`. For IPv6, bind an IPv6 address.
2. **`cerver_set_handler_type ()`** is required, like in every TCP cerver. With any of the two types the requests are handled in the thpool, 4 threads by default (`cerver_set_thpool_n_threads ()`). **`cerver_set_reusable_address_flags ()`** lets the program start again right after it stops; without it the port can be busy for a while.
3. **`http_cerver_get ()`** returns the `HttpCerver`, that the setters of HTTP take.
4. **`http_cerver_group_create ()`** and **`http_group_get ()`** register the route (see [[Routes]]).
5. **`cerver_start ()`** blocks until `cerver_shutdown ()`, and returns 0. `cerver_shutdown ()` can be called from a signal handler, and `cerver_teardown ()` can not (see [[Lifecycle]]). An error in the routes, or a key that can not be loaded, makes it return 1 without serving anything.
6. **`cerver_teardown ()`** waits for the requests in progress and releases the cerver with its `HttpCerver`, also when it did not start.

## Concepts

### Handlers

Every handler has the same type, `HttpHandler`:

<!-- check: skip -->
``` c
void handler (const HttpReceive *http_receive, const HttpRequest *request);
```

- the **`HttpRequest`** is what the client sent: its params, query, headers and body (see [[Requests]]);
- the **`HttpReceive`** is where the response goes: every function that sends takes it (see [[Responses]]).

Both belong to cerver and live until the handler returns: copy what has to outlive it, and never keep a pointer to them. Several threads run handlers at the same time, also the same one, so the data that they share needs its own lock.

**A handler sends one response.** One that returns without sending any is logged, and the client gets a 500, `{"error": "Internal error!"}`.

### The life of a request

1. The request line and the headers arrive, inside their limits and their timeout.
2. cerver finds the client's address, and its request id when they are enabled, and selects the route.
3. A `Content-Length` larger than the limit of the route is answered with 413, without receiving the body.
4. The request is authenticated (see [[HttpAuth]]), so the body of a rejected one is never saved, except in a route that authenticates with the body: its files are saved, and removed when it is rejected.
5. The body arrives. A client that sent `Expect: 100-continue` gets its `100 Continue` here.
6. The query and the form values are decoded, and the before middlewares, the handler and the after middlewares run.
7. The connection is closed: **each connection has one request**, and its response has `Connection: close`.

### What is answered without your code

| Request | Response |
|---|---|
| No route has its path | By default a **200**, `{"msg": "HTTP Cerver!"}`, from the catch all handler. With `http_cerver_set_not_found_handler ()`, a 404 |
| The path has a route, but not for the method | The same as above. With `http_cerver_set_method_not_allowed ()`, a 405 with `Allow` |
| `HEAD` in a path with a `GET` | The `GET` handler runs, and the response is sent without its body |
| `OPTIONS` in a path with a route, without its own handler | 204 with `Allow`, and the headers of [[CORS|HttpSecurity]] when they are enabled |
| It is not valid HTTP | 400 |
| It exceeds a limit | 413, 414 or 431 (see [[HttpLimits]]) |
| It does not arrive in time | 408 |
| It fails its authentication | 401 |
| Its client goes over the rate of a [[limiter|HttpLimits]] | 429 |
| A limiter has no place for it | 503 |
| It is a multipart, and the route does not accept it | 415 (see [[Uploads]]) |
| Its path has a trailing slash, with the policy that redirects | 308 (see [[Routes]]) |
| Its handler ended without a response | 500 |

Most applications want the 404 and the 405, so the examples of this wiki enable them.

### The common responses

cerver keeps some responses ready to send, in global variables:

| Variable | Status | Body |
|---|---|---|
| `oki_doki` | 200 | `{"oki": "doki"}` |
| `bad_request_error` | 400 | `{"error": "Bad request!"}` |
| `bad_user_error` | 400 | `{"error": "Bad user!"}` |
| `bad_auth_error` | 401 | `{"error": "Failed to authenticate!"}` |
| `not_found_error` | 404 | `{"error": "Not found!"}` |
| `server_error` | 500 | `{"error": "Internal error!"}` |

<!-- check: body -->
``` c
(void) http_response_send (not_found_error, http_receive);
```

They exist while an HTTP cerver of the process is running, and are `NULL` before. Every thread shares them: do not change them, and do not delete them.

### Data of the application

A handler gets the data of the application, like a pool of connections to a database, from its cerver or from its route:

<!-- check: top -->
``` c
typedef struct App { const char *name; } App;

static void name_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	const App *app = (const App *) http_receive_get_cerver_custom_data (http_receive);

	(void) http_response_json_key_value_send (
		http_receive, HTTP_STATUS_OK, "name", app->name
	);

}

static void app_set (HttpCerver *http_cerver, App *app) {

	http_cerver_set_custom_data (http_cerver, app);

}
```

### A handler that takes long

A client can leave while its handler works. `http_receive_is_client_gone ()` asks for it without waiting, so the handler can stop:

<!-- check: top -->
``` c
static bool report_step (unsigned int step) { return step < 100; }

static void report_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	unsigned int step = 0;
	while (report_step (step)) {
		if (http_receive_is_client_gone (http_receive)) return;
		step += 1;
	}

	(void) http_response_send (oki_doki, http_receive);

}
```

A handler that returns without a response is counted as unanswered, also in this case, see [[HttpAdmin]].

In TCP, a client that closed its connection and one that only finished sending look the same, so by default both are gone. A server whose clients close their side and still wait for the response sets `http_cerver_set_half_close_is_gone ()` to `false` (see [[HttpLimits]]).

### Opening it to the network

Without `cerver_set_bind_address ()` a cerver listens in **every interface** of the machine. Before you do it:

- **TLS:** a web cerver speaks HTTP without encryption. Put a proxy that ends TLS in front of it, like nginx, and keep the cerver in an address that only the proxy reaches.
- **The client's address:** behind a proxy, configure which peers are trusted (see [[HttpSecurity]]).
- **The limits:** the default ones let a body have 512 MB. Set the ones that your routes need (see [[HttpLimits]]).
- **The authentication:** the routes are public until you set theirs, also the ones of [[HttpAdmin]].

## Reference

The setters are called before `cerver_start ()`, and ignore a `NULL` `HttpCerver`.

### The cerver

#### `http_cerver_get ()`

``` c
HttpCerver *http_cerver_get (Cerver *cerver);
```

Returns the `HttpCerver` of a cerver, or `NULL` for a `NULL` one. The cerver has to be of type `CERVER_TYPE_WEB`, that is not checked. The cerver owns it.

#### `http_cerver_set_date_header ()`

``` c
void http_cerver_set_date_header (HttpCerver *http_cerver, const bool date_header);
```

Adds the `Date` header to every response. The default is `true`.

#### `http_cerver_set_request_id ()`

``` c
void http_cerver_set_request_id (HttpCerver *http_cerver, const bool request_id);
```

Identifies each request. The default is `false`. The id is the `X-Request-Id` that the client sent, when it has up to 64 characters of `[A-Za-z0-9._-]`, or a new UUID v4. It is sent back in the `X-Request-Id` of the response, and `http_request_get_id ()` returns it.

#### `http_cerver_set_trace_context ()`

``` c
void http_cerver_set_trace_context (HttpCerver *http_cerver, const bool trace_context);
```

Reads the `traceparent` header of each request, that says which trace it belongs to when it goes through many services. The default is `false`. `http_request_get_trace_id ()` returns its trace id, and it is in the [[log in JSON|Logs]]. One that is not valid, or that comes twice, is ignored. cerver does not create one, and does not send it to other services. Since 2.0.4.

#### `http_cerver_add_responses_header ()`

``` c
u8 http_cerver_add_responses_header (
	HttpCerver *http_cerver,
	const http_header type, const char *actual_header
);
```

Adds a header to every response; the value is copied. A response that has the same header keeps its own, and a second call with the same type replaces the value. Returns 0, or 1 with a `NULL` argument, a type that does not exist, a value with a line break, a header that does not fit in the limit of the headers of a response, or a cerver that already started.

#### `http_cerver_get_custom_data ()`

``` c
const void *http_cerver_get_custom_data (const HttpCerver *http_cerver);
```

Returns the data of the application, `NULL` when there is none.

#### `http_cerver_set_custom_data ()`

``` c
void http_cerver_set_custom_data (HttpCerver *http_cerver, void *custom_data);
```

Sets the data of the application. The one that it had is not released.

#### `http_cerver_set_delete_custom_data ()`

``` c
void http_cerver_set_delete_custom_data (
	HttpCerver *http_cerver, void (*delete_custom_data)(void *)
);
```

Sets the function that releases the data when the cerver is torn down. By default it is not released.

#### `http_cerver_set_default_delete_custom_data ()`

``` c
void http_cerver_set_default_delete_custom_data (HttpCerver *http_cerver);
```

Releases the data with `free ()`.

### From a handler

They take the `HttpReceive` of the request. What they return belongs to cerver.

#### `http_receive_get_cerver ()`

``` c
const HttpCerver *http_receive_get_cerver (const HttpReceive *http_receive);
```

Returns the `HttpCerver` that received the request, `NULL` for a `NULL` receive.

#### `http_receive_get_cerver_custom_data ()`

``` c
const void *http_receive_get_cerver_custom_data (const HttpReceive *http_receive);
```

Returns the data of `http_cerver_set_custom_data ()`, or `NULL`.

#### `http_receive_get_route_custom_data ()`

``` c
const void *http_receive_get_route_custom_data (const HttpReceive *http_receive);
```

Returns the data of the route: its own, or the one that it inherits from its groups (see [[Routes]]). `NULL` without one.

#### `http_receive_get_endpoint ()`

``` c
const HttpEndpoint *http_receive_get_endpoint (const HttpReceive *http_receive);
```

Returns the endpoint that handles the request, or `NULL` when no route matched, like in the not found handler.

#### `http_receive_get_allow ()`

``` c
const char *http_receive_get_allow (const HttpReceive *http_receive);
```

Returns the methods that the path accepts, like `"GET, POST"`: the value of `Allow` for a custom 405 handler. `NULL` when the path did not match any route.

#### `http_receive_is_head ()`

``` c
bool http_receive_is_head (const HttpReceive *http_receive);
```

Returns `true` when the request is a `HEAD` that the `GET` handler is answering. The body is not sent, so a handler can skip the work of creating it.

#### `http_receive_get_client_state ()`

``` c
HttpClientState http_receive_get_client_state (const HttpReceive *http_receive);
```

Checks if the client is still connected, without waiting and without reading its data. Returns `HTTP_CLIENT_STATE_CONNECTED`, `HTTP_CLIENT_STATE_CLOSED` (it closed its side) or `HTTP_CLIENT_STATE_RESET` (the connection failed, also for a `NULL` receive).

#### `http_receive_is_client_gone ()`

``` c
bool http_receive_is_client_gone (const HttpReceive *http_receive);
```

Returns `true` when nobody will read the response: the client reset its connection, it closed its side and that counts as gone, or a send of the response already failed.

#### `http_receive_get_stage ()`

``` c
HttpStage http_receive_get_stage (const HttpReceive *http_receive);
```

Returns the stage of the request, from the table below: in a handler, `HTTP_STAGE_HANDLER` until the response starts.

#### `http_receive_get_sock_fd ()`

``` c
int http_receive_get_sock_fd (const HttpReceive *http_receive);
```

Returns the socket of the connection, or -1 for a `NULL` receive. Do not write to it: the functions of [[Responses]] do.

#### `http_receive_get_cerver_receive ()`

``` c
const CerverReceive *http_receive_get_cerver_receive (const HttpReceive *http_receive);
```

Returns the `CerverReceive` of the core, with the cerver, the client and the connection of the request.

### Names

The [[metrics|HttpAdmin]] count the clients that left by the stage of their request and by how they left. Each function returns a static string; a value out of its table has the string of the first one.

| Stage | When the client left |
|---|---|
| `HTTP_STAGE_QUEUED` | Before its first byte was read |
| `HTTP_STAGE_REQUEST_LINE` | In the request line |
| `HTTP_STAGE_HEADERS` | In the headers |
| `HTTP_STAGE_BODY` | In the body |
| `HTTP_STAGE_UPLOAD` | In a file of a multipart body |
| `HTTP_STAGE_HANDLER` | While its handler worked |
| `HTTP_STAGE_RESPONSE` | While its response was sent |

#### `http_stage_string ()`

``` c
const char *http_stage_string (const HttpStage stage);
```

Returns the name of a stage, like `"Request Line"`. In the 2.1 its name is `http_stage_to_string ()`.

#### `http_stage_label ()`

``` c
const char *http_stage_label (const HttpStage stage);
```

Returns the label of a stage in the metrics, like `"request_line"`.

#### `http_abort_reason_string ()`

``` c
const char *http_abort_reason_string (const HttpAbortReason reason);
```

Returns the name of how a client left: `"Closed"` or `"Reset"`. In the 2.1 its name is `http_abort_reason_to_string ()`.

#### `http_abort_reason_label ()`

``` c
const char *http_abort_reason_label (const HttpAbortReason reason);
```

Returns its label in the metrics: `"closed"` or `"reset"`.

#### `http_client_state_string ()`

``` c
const char *http_client_state_string (const HttpClientState state);
```

Returns the name of a client state, like `"Connected"`. In the 2.1 its name is `http_client_state_to_string ()`.

#### `http_receive_status_str ()`

``` c
const char *http_receive_status_str (const HttpReceiveStatus status);
```

Returns the name of how a request ended, an `HttpReceiveStatus`, like `"Completed"` or `"Timeout"`. In the 2.1 its name is `http_receive_status_to_string ()`.

## See also

- [[Routes]]: groups, params, middlewares and validators
- [[Requests]] and [[Responses]]: what a handler reads and what it sends
- [[HttpLimits]]: the limits and the timeouts of a request
- [[Lifecycle]]: how a cerver starts, stops and is released
- [[Examples]]: `web/web` and the other web examples
