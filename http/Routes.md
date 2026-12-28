# Routes

`#include <cerver/http/http.h>`. This page describes `cerver/http/core/routes.h`, `routes/tree.h`, `routes/route.h`, `routes/middleware.h` and `routes/validator.h`.

A route is a method and a path with the handler that answers them. The routes are organized in **groups**, that share a prefix and their settings: the authentication, the limits, CORS or the middlewares of a whole section of an API are set once.

## Usage

An API of items, with a param, a middleware and a limit:

``` c
#include <signal.h>

#include <cerver/http/http.h>

#define MAX_ITEM_SIZE		4096

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// every request of the api needs a X-Request-Id
static HttpMiddlewareResult id_middleware (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	if (http_request_get_header (request, HTTP_HEADER_REQUEST_ID)) {
		return HTTP_MIDDLEWARE_RESULT_CONTINUE;
	}

	(void) http_response_send (bad_request_error, http_receive);

	return HTTP_MIDDLEWARE_RESULT_STOP;

}

// GET /api/items
static void items_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "items");

}

// GET /api/items/:id<int>
static void item_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const String *id = http_request_get_param (request, "id");

	(void) http_response_json_key_value_send (
		http_receive, HTTP_STATUS_OK, "id", id->str
	);

}

// POST /api/items
static void item_create_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_CREATED, "created");

}

static void routes_register (HttpCerver *http_cerver) {

	HttpGroup *api = http_cerver_group_create (http_cerver, "api");
	(void) http_group_add_before (api, id_middleware);

	HttpGroup *items = http_group_create (api, "items");
	(void) http_group_root_add (items, REQUEST_METHOD_GET, items_handler);
	(void) http_group_get (items, ":id<int>", item_handler);

	HttpEndpoint *create = http_group_root_add (items, REQUEST_METHOD_POST, item_create_handler);
	http_endpoint_set_max_body_size (create, MAX_ITEM_SIZE);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("items", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		http_cerver_set_not_found_handler (http_cerver);
		http_cerver_set_method_not_allowed (http_cerver, true);

		routes_register (http_cerver);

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
$ curl -H "X-Request-Id: 1" http://127.0.0.1:8080/api/items/18
{"id": "18"}
$ curl -H "X-Request-Id: 1" http://127.0.0.1:8080/api/items/abc
{"error": "Not found!"}
$ curl -X DELETE http://127.0.0.1:8080/api/items
{"error": "Method not allowed!"}
$ curl http://127.0.0.1:8080/api/items
{"error": "Bad request!"}
```

## Concepts

### Paths

A path is relative to the prefix of its group, with or without its first `/`. Its segments can be:

| Segment | Matches | Example |
|---|---|---|
| `name` | That text, with its case | `items` |
| `:name` | Any single segment | `:id` |
| `:name<validator>` | A single segment that the validator accepts | `:id<int>` |
| `*name` | The rest of the path, one or more segments; only at the end | `*file` |

The names have letters, digits and `_`; the one of a wildcard is optional. The handler reads the params with `http_request_get_param ()`, already percent-decoded.

> A decoded param can have any byte, also a `/` or a `..` that came as `%2F` or `%2e%2e`. Never use one as part of a path of a file without checking it; a validator does it before the handler runs.

The validators of cerver:

| Validator | Accepts |
|---|---|
| `objectid` | 24 hexadecimal characters, an ObjectId of MongoDB |
| `int` | Digits, with an optional `-` first |
| `uuid` | The `8-4-4-4-12` hexadecimal form |

They check the segment as it came in the url. `http_cerver_register_param_validator ()` adds your own:

<!-- check: top -->
``` c
#include <ctype.h>

// lowercase letters, digits and '-'
static bool slug_validate (const char *value, const size_t length) {

	bool valid = length > 0;
	for (size_t idx = 0; valid && (idx < length); idx++) {
		const unsigned char character = (unsigned char) value[idx];
		valid = islower (character) || isdigit (character) || (character == '-');
	}

	return valid;

}

static void slug_register (HttpCerver *http_cerver) {

	(void) http_cerver_register_param_validator (http_cerver, "slug", slug_validate);

}
```

### Which route wins

The order in which the routes are registered does not change the result, except for two params with different validators in the same place that accept the same text: do not register them together. In each segment cerver tries the static text first, then the params with a validator, then the ones without it, and at last the wildcard. With `items/me`, `items/:id<objectid>`, `items/:name` and `items/*rest`, the path `/items/me` always goes to the first one.

An empty segment (`//`) does not match any route, except inside the rest that a wildcard takes.

### Trailing slashes

`http_cerver_set_trailing_slash ()` chooses what `/items/` does when the route is `items`:

| Policy | Result |
|---|---|
| `HTTP_TRAILING_SLASH_TOLERANT` | The same route, the default |
| `HTTP_TRAILING_SLASH_STRICT` | It does not match |
| `HTTP_TRAILING_SLASH_REDIRECT` | A 308 to the path without it, with its query |

### What a group shares

An endpoint inherits the settings that it did not set from its group, and the group from its parent: the nearest one counts.

| Setting | Default | Page |
|---|---|---|
| Authentication, its handler and the data of its token | Public | [[HttpAuth]] |
| Modifier (`HTTP_ROUTE_MODIFIER_MULTI_PART`) | None | [[Uploads]] |
| Max size of a body | The one of the cerver | [[HttpLimits]] |
| CORS | Off | [[HttpSecurity]] |
| Entity tags and compression | Off | [[Responses]] |
| Custom data | None | This page |
| Listener | Every one | This page |

The middlewares are not replaced: they add up.

### Middlewares

A **before** middleware runs after the authentication and before the handler, and says if the request continues. The one that returns `HTTP_MIDDLEWARE_RESULT_STOP` has to send the response. An **after** middleware runs when the handler ended, and also when a before middleware stopped the request.

The before ones run from the outside in: the ones of the cerver, of the outer group, of the inner group and of the endpoint, each in the order in which they were added. The after ones run in the opposite order. They only run in the requests that matched an endpoint: the ones that cerver answers by itself, like a 404, a 401 or a 413, do not have them.

### Errors in the routes

An invalid path, a validator that does not exist, a repeated method and path, or a missing handler is an error: the function returns `NULL` or it is found when the cerver starts. Either way **`cerver_start ()` fails** and logs the first error, so a broken route is never served. A test can check it without starting the cerver:

<!-- check: body -->
``` c
if (http_cerver_routes_compile (http_cerver)) {
	(void) printf (
		"%zu errors, the first one: %s\n",
		http_cerver_routes_errors_count (http_cerver),
		http_cerver_routes_error (http_cerver)
	);
}
```

### A group in one listener

A cerver can listen in more than one port (`cerver_listener_add ()`, see [[Cerver]]). `http_group_set_listener ()` serves a group only in one of them, like the internal routes in a port that the internet does not reach. In the others these routes do not exist: they are answered with a 404, before their authentication.

<!-- check: body -->
``` c
u32 internal = 0;
if (!cerver_listener_add (cerver, "127.0.0.1", 9090, &internal)) {
	HttpGroup *metrics = http_cerver_group_create (http_cerver, "internal");
	http_group_set_listener (metrics, internal);
	(void) http_group_get (metrics, "status", handler);
}
```

### The routes of `HttpRoute`

`HttpRoute` is the first API of routes of cerver, and most of the examples of the repository use it. Each route has one path and a handler for each method, and it can have children:

<!-- check: body -->
``` c
// GET /users, POST /users
HttpRoute *users = http_route_create (REQUEST_METHOD_GET, "users", handler);
http_route_set_handler (users, REQUEST_METHOD_POST, handler);

// GET /users/:id
http_route_child_add (users, http_route_create (REQUEST_METHOD_GET, ":id", handler));

http_cerver_route_register (http_cerver, users);
```

Both APIs work together in a cerver, with the same paths and the same rules to match. They differ in three things:

- a child does **not** inherit the settings of its parent: each route sets its own authentication and its own modifier;
- a route with an error is logged as a warning and is not registered, and the cerver starts without it; the same happens with one that a group already has;
- they do not have their own limit, CORS, entity tags, compression, listener nor middlewares. The middlewares of the cerver run in them.

Use the groups in new code.

## Reference

The functions that register are called before `cerver_start ()`. The setters ignore a `NULL` cerver, group, endpoint or route. The setters of the authentication are in [[HttpAuth]]. The type `RequestMethod` is `HttpRequestMethod` in the 2.1.

### The cerver

#### `http_cerver_group_create ()`

``` c
HttpGroup *http_cerver_group_create (HttpCerver *http_cerver, const char *prefix);
```

Creates a top level group. The prefix can be `""`, `"/"` or `NULL` for the root, and it can have params. Returns the group, that the cerver owns, or `NULL` with an invalid prefix, that is an error of the routes.

#### `http_cerver_set_not_found_handler ()`

``` c
void http_cerver_set_not_found_handler (HttpCerver *http_cerver);
```

Answers the requests without a route with a 404 instead of with the catch all handler. It is off by default.

#### `http_cerver_set_not_found_route ()`

``` c
void http_cerver_set_not_found_route (
	HttpCerver *http_cerver,
	void (*not_found)(
		const HttpReceive *http_receive,
		const HttpRequest *request
	)
);
```

Sets your own handler for them, and enables it. It should send a 404. `NULL` keeps the one that it had.

#### `http_cerver_set_catch_all_route ()`

``` c
void http_cerver_set_catch_all_route (
	HttpCerver *http_cerver,
	void (*catch_all_route)(
		const HttpReceive *http_receive,
		const HttpRequest *request
	)
);
```

Sets the handler of the requests without a route when the 404 is not enabled. The default sends a 200, `{"msg": "HTTP Cerver!"}`. `NULL` keeps the one that it had.

#### `http_cerver_set_method_not_allowed ()`

``` c
void http_cerver_set_method_not_allowed (HttpCerver *http_cerver, const bool method_not_allowed);
```

Answers with a 405 and its `Allow` when the path has a route, but not for the method. The default is `false`: it is answered like a path without a route.

#### `http_cerver_set_method_not_allowed_handler ()`

``` c
void http_cerver_set_method_not_allowed_handler (HttpCerver *http_cerver, const HttpHandler handler);
```

Sets the handler that sends the 405, with any body. It has to add the `Allow` header, with the value of `http_receive_get_allow ()`. It only runs with `http_cerver_set_method_not_allowed ()` enabled.

#### `http_cerver_set_trailing_slash ()`

``` c
void http_cerver_set_trailing_slash (
	HttpCerver *http_cerver, const HttpTrailingSlash trailing_slash
);
```

Sets the policy of the [trailing slashes](#trailing-slashes). The default is `HTTP_TRAILING_SLASH_TOLERANT`; a value out of the table keeps the current one.

#### `http_cerver_set_max_route_params ()`

``` c
void http_cerver_set_max_route_params (HttpCerver *http_cerver, const unsigned int max_params);
```

Sets the most params of a route, with its wildcard. The default is 16 (`HTTP_TREE_DEFAULT_MAX_PARAMS`), and 0 keeps the current one. A route with more is an error.

#### `http_cerver_register_param_validator ()`

``` c
u8 http_cerver_register_param_validator (
	HttpCerver *http_cerver, const char *name, const HttpParamValidate validate
);
```

Registers a validator, that the routes use as `:param<name>`. The name is copied, and has up to 31 letters, digits or `_`; one with the name of a validator of cerver replaces it. The function gets the segment without a NUL at its end, and runs in several threads. Returns 0, or 1 on error.

#### `http_cerver_add_before ()`

``` c
u8 http_cerver_add_before (HttpCerver *http_cerver, const HttpBeforeMiddleware middleware);
```

Adds a before middleware to every endpoint. Returns 0, or 1 with a `NULL` argument.

#### `http_cerver_add_after ()`

``` c
u8 http_cerver_add_after (HttpCerver *http_cerver, const HttpAfterMiddleware middleware);
```

Adds an after middleware to every endpoint. Returns 0, or 1 with a `NULL` argument.

#### `http_cerver_route_register ()`

``` c
void http_cerver_route_register (HttpCerver *http_cerver, HttpRoute *route);
```

Registers an `HttpRoute` with its children. The cerver owns it from then on.

#### `http_cerver_set_main_route ()`

``` c
void http_cerver_set_main_route (HttpCerver *http_cerver, const HttpRoute *route);
```

Sets the `HttpRoute` that is the parent of the admin routes (see [[HttpAdmin]]). By default it is the first one that was registered.

### Checking and printing

#### `http_cerver_routes_compile ()`

``` c
u8 http_cerver_routes_compile (HttpCerver *http_cerver);
```

Builds the tree of routes, what `cerver_start ()` does. Returns 0, or 1 when there is any error. The errors are kept: calling it again does not remove them.

#### `http_cerver_routes_error ()`

``` c
const char *http_cerver_routes_error (const HttpCerver *http_cerver);
```

Returns the first error, that belongs to the cerver, or `NULL`.

#### `http_cerver_routes_errors_count ()`

``` c
size_t http_cerver_routes_errors_count (const HttpCerver *http_cerver);
```

Returns how many errors there are.

#### `http_cerver_routes_print ()`

``` c
void http_cerver_routes_print (const HttpCerver *http_cerver);
```

Prints the compiled routes to the log, with their methods, modifier and authentication.

#### `http_cerver_routes_generate_json ()`

``` c
char *http_cerver_routes_generate_json (const HttpCerver *http_cerver);
```

Returns the compiled endpoints as `{"n_endpoints": N, "endpoints": [...]}`, each with its `method`, `path`, `auth`, `modifier`, `compatibility` (it comes from an `HttpRoute`), `cors`, `etag` and `compression`, and its `listener` when it has one. Release it with `http_cerver_routes_json_delete ()`. `NULL` before the routes are compiled.

#### `http_cerver_routes_json_delete ()`

``` c
void http_cerver_routes_json_delete (char *json);
```

Releases that json; `NULL` is ignored.

#### `http_tree_path_validate ()`

``` c
u8 http_tree_path_validate (const char *path, char *error, const size_t error_size);
```

Checks the syntax of a path. Returns 0 when it is valid, or 1 with the reason in `error`.

#### `http_tree_get_n_endpoints ()`

``` c
size_t http_tree_get_n_endpoints (const HttpTree *tree);
```

Returns how many endpoints the compiled tree (`http_cerver->tree`) has.

#### `http_tree_print ()`

``` c
void http_tree_print (const HttpTree *tree);
```

Prints a tree, like `http_cerver_routes_print ()`.

### Groups

#### `http_group_create ()`

``` c
HttpGroup *http_group_create (HttpGroup *parent, const char *prefix);
```

Creates a group inside another one, with a prefix that is relative to it. The parent owns it. Returns `NULL` on error.

#### `http_group_get_prefix ()`

``` c
const String *http_group_get_prefix (const HttpGroup *group);
```

Returns the complete prefix, like `/api/items`.

#### `http_group_route_add ()`

``` c
HttpEndpoint *http_group_route_add (
	HttpGroup *group,
	const RequestMethod method, const char *path, const HttpHandler handler
);
```

Adds an endpoint for any method. The group owns it. Returns the endpoint, to set its own settings, or `NULL` with an invalid method or path, or without a handler; that is an error of the routes.

#### `http_group_root_add ()`

``` c
HttpEndpoint *http_group_root_add (
	HttpGroup *group,
	const RequestMethod method, const HttpHandler handler
);
```

Adds an endpoint in the path of the group itself.

#### `http_group_get ()`

``` c
HttpEndpoint *http_group_get (HttpGroup *group, const char *path, const HttpHandler handler);
```

Adds a `GET`. It also answers the `HEAD`, unless the path has its own.

#### `http_group_post ()`

``` c
HttpEndpoint *http_group_post (HttpGroup *group, const char *path, const HttpHandler handler);
```

Adds a `POST`.

#### `http_group_put ()`

``` c
HttpEndpoint *http_group_put (HttpGroup *group, const char *path, const HttpHandler handler);
```

Adds a `PUT`.

#### `http_group_patch ()`

``` c
HttpEndpoint *http_group_patch (HttpGroup *group, const char *path, const HttpHandler handler);
```

Adds a `PATCH`.

#### `http_group_delete_route ()`

``` c
HttpEndpoint *http_group_delete_route (
	HttpGroup *group, const char *path, const HttpHandler handler
);
```

Adds a `DELETE`.

#### `http_group_add_before ()`

``` c
u8 http_group_add_before (HttpGroup *group, const HttpBeforeMiddleware middleware);
```

Adds a before middleware. Returns 0, or 1 on error.

#### `http_group_add_after ()`

``` c
u8 http_group_add_after (HttpGroup *group, const HttpAfterMiddleware middleware);
```

Adds an after middleware. Returns 0, or 1 on error.

#### `http_group_set_modifier ()`

``` c
void http_group_set_modifier (HttpGroup *group, const HttpRouteModifier modifier);
```

Sets the modifier. `HTTP_ROUTE_MODIFIER_MULTI_PART` accepts forms with files (see [[Uploads]]). `HTTP_ROUTE_MODIFIER_WEB_SOCKET` is reserved: its routes are answered with 501.

#### `http_group_set_max_body_size ()`

``` c
void http_group_set_max_body_size (HttpGroup *group, const size_t max_body_size);
```

Sets the largest body, in bytes. 0 uses the one of the cerver.

#### `http_group_set_cors ()`

``` c
void http_group_set_cors (HttpGroup *group, const bool cors);
```

Answers the preflights, and adds the CORS headers for the origins of the whitelist (see [[HttpSecurity]]).

#### `http_group_set_etag ()`

``` c
void http_group_set_etag (HttpGroup *group, const bool etag);
```

Adds an entity tag to the 200 responses of `GET` and `HEAD`, and answers with 304 when it matches (see [[Responses]]).

#### `http_group_set_compression ()`

``` c
void http_group_set_compression (HttpGroup *group, const bool compression);
```

Compresses the responses with gzip when the client accepts it (see [[Responses]]).

#### `http_group_set_custom_data ()`

``` c
void http_group_set_custom_data (
	HttpGroup *group, void *custom_data, void (*delete_custom_data)(void *)
);
```

Sets the data that the handlers get with `http_receive_get_route_custom_data ()`. The group releases it with `delete_custom_data`; `NULL` does not release it. Setting another one releases the one that it had.

#### `http_group_set_listener ()`

``` c
void http_group_set_listener (HttpGroup *group, const u32 listener_id);
```

Serves the group and its subgroups in only one listener: the id of `cerver_listener_add ()`, or `CERVER_LISTENER_MAIN`. One that does not exist is an error of the routes. A method and path can not have a handler for each listener.

### Endpoints

The setters are the ones of a group, for a single endpoint.

#### `http_endpoint_get_path ()`

``` c
const String *http_endpoint_get_path (const HttpEndpoint *endpoint);
```

Returns the complete path, with its params, like `/api/items/:id<int>`. Use it, and not the url, to group the logs by route.

#### `http_endpoint_get_method ()`

``` c
RequestMethod http_endpoint_get_method (const HttpEndpoint *endpoint);
```

Returns the method, `REQUEST_METHOD_UNDEFINED` for a `NULL` endpoint.

#### `http_endpoint_get_custom_data ()`

``` c
const void *http_endpoint_get_custom_data (const HttpEndpoint *endpoint);
```

Returns its data, or the one that it inherits, that is only known after the cerver starts.

#### `http_endpoint_set_custom_data ()`

``` c
void http_endpoint_set_custom_data (
	HttpEndpoint *endpoint, void *custom_data, void (*delete_custom_data)(void *)
);
```

Sets its data and how it is released, like the one of a group.

#### `http_endpoint_set_modifier ()`

``` c
void http_endpoint_set_modifier (HttpEndpoint *endpoint, const HttpRouteModifier modifier);
```

Sets its modifier. `HTTP_ROUTE_MODIFIER_NONE` removes the one of its group.

#### `http_endpoint_set_max_body_size ()`

``` c
void http_endpoint_set_max_body_size (HttpEndpoint *endpoint, const size_t max_body_size);
```

Sets its largest body. 0 uses the one of the cerver, not the one of its group.

#### `http_endpoint_set_cors ()`

``` c
void http_endpoint_set_cors (HttpEndpoint *endpoint, const bool cors);
```

Enables or disables CORS.

#### `http_endpoint_set_etag ()`

``` c
void http_endpoint_set_etag (HttpEndpoint *endpoint, const bool etag);
```

Enables or disables the entity tags.

#### `http_endpoint_set_compression ()`

``` c
void http_endpoint_set_compression (HttpEndpoint *endpoint, const bool compression);
```

Enables or disables the compression.

#### `http_endpoint_add_before ()`

``` c
u8 http_endpoint_add_before (HttpEndpoint *endpoint, const HttpBeforeMiddleware middleware);
```

Adds a before middleware, that runs after the ones of its groups. Returns 0, or 1 on error.

#### `http_endpoint_add_after ()`

``` c
u8 http_endpoint_add_after (HttpEndpoint *endpoint, const HttpAfterMiddleware middleware);
```

Adds an after middleware, that runs before the ones of its groups. Returns 0, or 1 on error.

### `HttpRoute`

#### `http_route_create ()`

``` c
HttpRoute *http_route_create (
	const RequestMethod method,
	const char *actual_route,
	const HttpHandler handler
);
```

Creates a route with a handler, for a path without its first `/`. Returns `NULL` without a path. Release it with `http_route_delete ()` only when it was not registered nor added to another route.

#### `http_route_set_handler ()`

``` c
void http_route_set_handler (
	HttpRoute *route,
	const RequestMethod method,
	const HttpHandler handler
);
```

Sets the handler of another method; an invalid method is logged and ignored.

#### `http_route_child_add ()`

``` c
void http_route_child_add (HttpRoute *parent, HttpRoute *child);
```

Adds a child, that the parent owns from then on. Its path follows the one of the parent.

#### `http_route_set_modifier ()`

``` c
void http_route_set_modifier (HttpRoute *route, const HttpRouteModifier modifier);
```

Sets the modifier of the route, for all its methods.

#### `http_route_get_custom_data ()`

``` c
const void *http_route_get_custom_data (const HttpRoute *route);
```

Returns the data of the route. In a handler, use `http_receive_get_route_custom_data ()`.

#### `http_route_set_custom_data ()`

``` c
void http_route_set_custom_data (HttpRoute *route, void *custom_data);
```

Sets the data of the route. The one that it had is not released.

#### `http_route_set_delete_custom_data ()`

``` c
void http_route_set_delete_custom_data (HttpRoute *route, void (*delete_custom_data)(void *));
```

Sets the function that releases the data with the route. By default it is not released.

#### `http_route_print ()`

``` c
void http_route_print (const HttpRoute *route);
```

Prints a route with its children.

#### `http_route_methods_string ()`

``` c
size_t http_route_methods_string (
	HttpHandler const *handlers, char *buffer, const size_t buffer_size
);
```

Writes the methods that have a handler in `buffer`, like `"GET, POST"`, and returns the length. `HTTP_ROUTE_METHODS_STRING_SIZE` (128) bytes have room for all.

#### `http_route_new ()`

``` c
HttpRoute *http_route_new (void);
```

Allocates an empty route. Use `http_route_create ()`: a route without its path can not be registered.

#### `http_route_delete ()`

``` c
void http_route_delete (void *route_ptr);
```

Releases a route, its children and its data. `NULL` is ignored.

### Validators

#### `http_param_validate_int ()`

``` c
bool http_param_validate_int (const char *value, const size_t length);
```

The validator `int`.

#### `http_param_validate_objectid ()`

``` c
bool http_param_validate_objectid (const char *value, const size_t length);
```

The validator `objectid`.

#### `http_param_validate_uuid ()`

``` c
bool http_param_validate_uuid (const char *value, const size_t length);
```

The validator `uuid`.

#### `http_param_validator_builtin ()`

``` c
const HttpParamValidator *http_param_validator_builtin (const char *name, const size_t length);
```

Returns the validator of cerver with a name, or `NULL`.

### Names

Each one returns a static string; a value out of its table has the string of none.

#### `http_route_modifier_to_string ()`

``` c
const char *http_route_modifier_to_string (const HttpRouteModifier modifier);
```

Returns the name of a modifier, like `"Multi-Part"`.

#### `http_route_modifier_description ()`

``` c
const char *http_route_modifier_description (const HttpRouteModifier modifier);
```

Returns what a modifier does.

#### `http_trailing_slash_to_string ()`

``` c
const char *http_trailing_slash_to_string (const HttpTrailingSlash trailing_slash);
```

Returns the name of a policy, like `"Tolerant"`.

#### `http_trailing_slash_description ()`

``` c
const char *http_trailing_slash_description (const HttpTrailingSlash trailing_slash);
```

Returns what a policy does.

#### `http_middleware_result_to_string ()`

``` c
const char *http_middleware_result_to_string (const HttpMiddlewareResult result);
```

Returns the name of the result of a middleware, like `"Continue"`.

#### `http_middleware_result_description ()`

``` c
const char *http_middleware_result_description (const HttpMiddlewareResult result);
```

Returns what a result does.

## See also

- [[HTTP]]: the handlers and the life of a request
- [[Requests]]: the params, the query and the body
- [[HttpAuth]]: routes that need a token
- [[HttpAdmin]]: the routes that report the stats
