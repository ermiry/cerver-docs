# HttpSecurity

`#include <cerver/http/http.h>`. This page describes `cerver/http/security/origin.h`, `cerver/http/security/proxy.h` and their settings in `cerver/http/core/settings.h`.

Which sites can read the API from a browser, which proxies can say who the client is, and what else to check before a cerver is open to a network.

## Usage

An API for one site, behind a proxy in the same machine:

``` c
#include <signal.h>

#include <cerver/http/http.h>

#define SITE_ORIGIN			"https://app.example.com"
#define PROXY_ADDRESS		"127.0.0.1"

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// GET /api/address
static void address_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) http_response_json_msg_send (
		http_receive, HTTP_STATUS_OK, http_request_get_client_ip (request)
	);

}

static void configure (HttpCerver *http_cerver) {

	// who can say the address of the client
	http_cerver_set_trusted_proxies (http_cerver, HTTP_TRUSTED_PROXIES_LIST);
	(void) http_cerver_add_trusted_proxy (http_cerver, PROXY_ADDRESS);

	// who can read the answers from a browser
	(void) http_cerver_add_origin_to_whitelist (http_cerver, SITE_ORIGIN);

	(void) http_cerver_add_responses_header (http_cerver, HTTP_HEADER_REFERRER_POLICY, "no-referrer");

	HttpGroup *api = http_cerver_group_create (http_cerver, "api");
	http_group_set_cors (api, true);
	(void) http_group_get (api, "address", address_handler);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("security", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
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

``` bash
$ curl -H "X-Forwarded-For: 203.0.113.7" http://127.0.0.1:8080/api/address
{"msg": "203.0.113.7"}
```

An `Origin` of the whitelist is in the response, and another one is not:

``` bash
$ curl -i -H "Origin: https://app.example.com" http://127.0.0.1:8080/api/address
HTTP/1.1 200 OK
...
Access-Control-Allow-Origin: https://app.example.com
...
```

## Concepts

### CORS

A browser does not let the code of a site read the answer of another one, unless the answer says that it can. CORS is off by default. To let a site do it:

1. add its origin to the whitelist with `http_cerver_add_origin_to_whitelist ()`;
2. enable it in the group or in the endpoint, with `http_group_set_cors ()` or `http_endpoint_set_cors ()` (see [[Routes]]).

Then:

- a response to a request with an `Origin` of the whitelist has `Access-Control-Allow-Origin` with it;
- every response of those endpoints has `Vary: Origin`, so a cache does not mix them. When a handler sets its own `Vary`, it has to include `Origin`;
- a preflight, the `OPTIONS` that the browser sends before some requests, with an origin of the whitelist gets a 204 with `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods` with the methods of the path, and `Access-Control-Allow-Headers` with the headers that it asked for. It does not need authentication. When those headers do not fit in the response, the answer is a 431. With another origin the 204 only has `Allow`, and the browser stops.

The origin is compared exactly: it has its scheme, its port when it is not the default one, and no `/` at the end. There are no wildcards, and up to 16 origins.

### CORS with cookies

A token in the `Authorization` header does not need anything else. A request with cookies does: the browser only gives its answer to the site when it has `Access-Control-Allow-Credentials: true`, and cerver only adds it by itself in the admin routes with authentication, see [[HttpAdmin]]. With it, that origin acts **as the user**, so do it only for a site that you control, and only with an origin of the whitelist:

- in the response, with `http_response_add_whitelist_cors_header_from_request ()` and, only when it returns 0, `http_response_add_cors_allow_credentials_header ()` (see [[Responses]]);
- in the preflight, with a handler for `OPTIONS` in the route, because the automatic one does not have that header:

<!-- check: top -->
``` c
static void account_options_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	HttpResponse *response = http_response_create (HTTP_STATUS_NO_CONTENT, NULL, 0);
	if (response) {
		if (!http_response_add_whitelist_cors_header_from_request (http_receive, response)) {
			(void) http_response_add_cors_allow_credentials_header (response);
			(void) http_response_add_cors_allow_methods_header (response, "PUT");
			(void) http_response_add_header (
				response, HTTP_HEADER_ACCESS_CONTROL_ALLOW_HEADERS, "Content-Type"
			);
		}

		(void) http_response_send (response, http_receive);
		http_response_delete (response);
	}

}

void account_routes (HttpGroup *api);

void account_routes (HttpGroup *api) {

	(void) http_group_route_add (api, REQUEST_METHOD_OPTIONS, "account", account_options_handler);

}
```

Never copy the `Origin` of the request into the response without the whitelist: with credentials, any site could read the data of your users. And a cookie is also sent by requests that do not need CORS, like a form, so protect the ones that change something with a token.

**CORS does not protect the API.** The request reaches its handler also from another origin, and a client that is not a browser ignores all of this. Who can use a route is what [[HttpAuth]] decides. For the same reason, a `GET` should never change anything.

### Who is the client

Behind a proxy every connection comes from the proxy, and the address of the client comes in `X-Forwarded-For` or in `X-Real-IP`. Anybody can send those headers, so cerver only believes them when the connection comes from a **trusted proxy**:

| Setting | Trusted proxies |
|---|---|
| `HTTP_TRUSTED_PROXIES_NONE` | None; the default |
| `HTTP_TRUSTED_PROXIES_LIST` | The networks of `http_cerver_add_trusted_proxy ()` |
| `HTTP_TRUSTED_PROXIES_PRIVATE` | The loopback, the private networks and the link local ones |
| `HTTP_TRUSTED_PROXIES_ALL` | Any |

`X-Forwarded-For` is read from right to left, and the client is the first address that is not a trusted proxy. So, with a list of proxies, what the client wrote on the left does not count. The reading stops at an address that is not valid, and then the client is the last one before it, or the one of the connection. Without that header `X-Real-IP` is used.

Use the list, with only the addresses of your proxies: each one of them can say any address, so it has to write the header itself, like the nginx below, that adds the address that it sees at the end. With `HTTP_TRUSTED_PROXIES_PRIVATE`, any machine of the private network can say that it is another client. **With `HTTP_TRUSTED_PROXIES_ALL` the client is the first address of the header, the one that the client itself can write.** Use it only when nothing but the proxy reaches the cerver, and the proxy replaces the header instead of adding to it: `proxy_set_header X-Forwarded-For $remote_addr;`.

`http_request_get_client_ip ()` returns the address, see [[Requests]]. An address is not authentication.

In nginx:

``` nginx
location / {
	proxy_pass http://127.0.0.1:8080;
	proxy_http_version 1.1;
	proxy_set_header Host $host;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

### Headers for the browser

`http_cerver_add_responses_header ()` adds a header to every response, see [[HTTP]]. For a header that has no `HTTP_HEADER_` name, use the proxy, or `http_response_add_custom_header ()` in a handler.

### Before you open it to a network

- **TLS** in a proxy: a web cerver does not encrypt.
- **The interface:** `cerver_set_bind_address ()` with the one that the proxy reaches.
- **The limits** of the body and the times of a request, see [[HttpLimits]].
- **Authentication** in every group that is not public, see [[HttpAuth]], and in the admin routes, see [[HttpAdmin]].
- **The files** of [[Static]]: only what is public in the directory.
- **The names of the uploads:** never a path with the name that the client sent, see [[Uploads]].

## Reference

### The settings

Call them before `cerver_start ()`.

#### `http_cerver_add_origin_to_whitelist ()`

``` c
u8 http_cerver_add_origin_to_whitelist (HttpCerver *http_cerver, const char *domain);
```

Adds an origin, that is copied. It has up to 255 bytes. Returns 0, or 1 for a `NULL` argument or when there are already 16.

#### `http_cerver_print_origins_whitelist ()`

``` c
void http_cerver_print_origins_whitelist (const HttpCerver *http_cerver);
```

Prints the whitelist in the standard output.

#### `http_cerver_set_trusted_proxies ()`

``` c
void http_cerver_set_trusted_proxies (
	HttpCerver *http_cerver, const HttpTrustedProxies trusted_proxies
);
```

Sets which proxies are trusted. The default is `HTTP_TRUSTED_PROXIES_NONE`.

#### `http_cerver_add_trusted_proxy ()`

``` c
u8 http_cerver_add_trusted_proxy (HttpCerver *http_cerver, const char *cidr);
```

Adds a network, like `"10.1.0.0/16"` or `"fd00::/8"`, or one address, for `HTTP_TRUSTED_PROXIES_LIST`. Returns 0, or 1 for one that is not valid or when there are already 32. **After an error the cerver does not start.**

### Origins

An `HttpOrigin` is for `http_response_add_cors_header_from_origin ()`. The whitelist does not need these functions.

#### `http_origin_new ()`

``` c
HttpOrigin *http_origin_new (void);
```

Creates an empty origin.

#### `http_origin_delete ()`

``` c
void http_origin_delete (void *origin_ptr);
```

Releases an origin. `NULL` is ignored.

#### `http_origin_init ()`

``` c
void http_origin_init (HttpOrigin *origin, const char *value);
```

Sets the value of an origin, up to 255 bytes.

#### `http_origin_reset ()`

``` c
void http_origin_reset (HttpOrigin *origin);
```

Empties an origin.

#### `http_origin_get_value ()`

``` c
const char *http_origin_get_value (const HttpOrigin *origin);
```

Returns the value, that belongs to the origin.

#### `http_origin_get_len ()`

``` c
int http_origin_get_len (const HttpOrigin *origin);
```

Returns the length of the value.

#### `http_origin_print ()`

``` c
void http_origin_print (const HttpOrigin *origin);
```

Prints an origin in the standard output.

### Networks and proxies

#### `http_proxy_network_parse ()`

``` c
bool http_proxy_network_parse (const char *cidr, HttpProxyNetwork *network);
```

Reads a network. An address without a prefix is only that address. Returns `false` when it is not valid.

#### `http_proxy_network_contains ()`

``` c
bool http_proxy_network_contains (
	const HttpProxyNetwork *network, const char *ip, const size_t ip_length
);
```

Returns `true` when an address is inside a network. An IPv4 address inside an IPv6 one, like `::ffff:10.0.0.1`, is compared as IPv4.

#### `http_proxy_is_trusted ()`

``` c
bool http_proxy_is_trusted (const HttpCerver *http_cerver, const char *ip, const size_t ip_length);
```

Returns `true` when an address is a trusted proxy of a cerver.

#### `http_trusted_proxies_string ()`

``` c
const char *http_trusted_proxies_string (const HttpTrustedProxies trusted_proxies);
```

Returns the name of a setting: `"None"`, `"List"`, `"Private"` or `"All"`. A value that is not a setting gives `"None"`. In the 2.1 its name is `http_trusted_proxies_to_string ()`.

#### `http_trusted_proxies_description ()`

``` c
const char *http_trusted_proxies_description (const HttpTrustedProxies trusted_proxies);
```

Returns a sentence that describes a setting. A value that is not a setting gives the one of none.

## See also

- [[HttpAuth]]: who can use a route
- [[HttpLimits]]: how big and how slow a request can be
- [[Requests]]: the address of the client
- [[Responses]]: the CORS headers in a handler
