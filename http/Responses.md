# Responses

`#include <cerver/http/http.h>`. This page describes `cerver/http/responses/response.h`, `responses/stream.h`, `responses/compression.h`, `responses/conditional.h`, `responses/date.h`, `responses/status.h`, `headers/buffer.h` and `headers/header.h`.

A handler answers its request with one of the functions of this page: a json in one call, a text, a file, a response with its own headers, or a stream whose body is sent while it is produced. cerver adds to all of them the headers of the cerver and of the route.

## Usage

A json, a page, a response with its own headers and a stream:

``` c
#include <signal.h>

#include <cerver/http/http.h>

#define REPORT_ROWS			3
#define REPORT_ROW_SIZE		32

static const char home_page[] = { "<h1>Hello</h1>" };
static const char item_json[] = { "{\"id\": 18}" };

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// GET /
static void home_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_render_text (
		http_receive, HTTP_STATUS_OK, home_page, sizeof (home_page) - 1
	);

}

// GET /status
static void status_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "alive");

}

// POST /items
static void item_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	const size_t json_len = sizeof (item_json) - 1;

	HttpResponse *response = http_response_create (HTTP_STATUS_CREATED, item_json, json_len);
	if (response) {
		http_response_add_json_headers (response, json_len);
		(void) http_response_add_header (response, HTTP_HEADER_LOCATION, "/items/18");

		(void) http_response_send (response, http_receive);

		http_response_delete (response);
	}

}

// GET /report
static void report_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	HttpResponse *response = http_response_create (HTTP_STATUS_OK, NULL, 0);
	if (response) {
		(void) http_response_add_header (response, HTTP_HEADER_CONTENT_TYPE, "text/csv");

		u8 failed = http_response_stream_begin (http_receive, response);
		for (int row = 1; !failed && (row <= REPORT_ROWS); row++) {
			char line[REPORT_ROW_SIZE] = { 0 };
			const int length = snprintf (line, REPORT_ROW_SIZE, "row,%d\n", row);

			failed = http_response_stream_write (http_receive, line, (size_t) length);
		}

		if (!failed) (void) http_response_stream_end (http_receive);

		http_response_delete (response);
	}

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("responses", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		(void) http_cerver_add_responses_header (
			http_cerver, HTTP_HEADER_CACHE_CONTROL, "no-cache"
		);

		HttpGroup *root = http_cerver_group_create (http_cerver, "/");
		http_group_set_etag (root, true);

		(void) http_group_root_add (root, REQUEST_METHOD_GET, home_handler);
		(void) http_group_get (root, "status", status_handler);
		(void) http_group_post (root, "items", item_handler);
		(void) http_group_get (root, "report", report_handler);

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
$ curl http://127.0.0.1:8080/
<h1>Hello</h1>
$ curl http://127.0.0.1:8080/status
{"msg": "alive"}
$ curl -X POST http://127.0.0.1:8080/items
{"id": 18}
$ curl http://127.0.0.1:8080/report
row,1
row,2
row,3
```

## Concepts

### One response for each request

A handler sends **one** response. When it returns without sending any, cerver answers with a 500, so the client never waits for nothing. After the response the connection is closed: every response has `Connection: close`.

The functions that send return 0 when the response was sent and 1 when it was not. A 1 usually means that the client left: there is nobody to send another response to. The handler only has to release what it created.

### Which function to use

| To send | Use | The body |
|---|---|---|
| `{"msg": …}`, `{"error": …}` or one key | `http_response_json_*_send ()` | Is created and escaped |
| A json that you already have | `http_response_render_json ()` | Is not copied |
| An HTML page in memory | `http_response_render_text ()` | Is not copied |
| A file | `http_response_send_file ()` | Is read from the disk |
| A video, with ranges | `http_response_handle_video ()` | Is read from the disk |
| Anything with its own headers | `http_response_create ()` and `http_response_send ()` | Is copied |
| A body whose size is not known | `http_response_stream_begin ()` | Is sent in pieces |

To create a json with many values, see [[JSON]].

### The headers

Every response has `Server` and `Connection: close`. cerver adds the others when it sends it, only when the response does not have them:

- the ones of `http_cerver_add_responses_header ()`, `Date` and `X-Request-Id`, see [[HTTP]];
- `Access-Control-Allow-Origin` on a route with CORS, see [[HttpSecurity]];
- `Vary` on a route with CORS or with compression;
- `ETag` and `Content-Encoding` on a route that has them.

`http_response_add_header ()` replaces the header with the same type; `http_response_header_add ()` keeps it and adds another one, like a second `Set-Cookie`. `http_response_header_add_with_name ()` adds one that cerver does not know. All of them reject a value with a line break, so a value that came from the client can not add headers to the response.

`http_response_create ()` does not add a `Content-Type` nor a `Content-Length`: add them, with `http_response_add_json_headers ()` for a json.

### Responses that are used many times

A response can be created once, when the program starts, and be sent by many handlers at the same time: `http_response_send ()` does not change a response that is already compiled. Those created by `http_response_json_msg ()`, `http_response_json_error ()` and the others that return a response are compiled. cerver has six of its own, like `not_found_error`, see [[the common responses|HTTP]].

### Files

`http_response_send_file ()` sends the file with its `Content-Type`, that comes from its extension, its `Content-Length`, its `ETag` and its `Last-Modified`. With a status 200, a client that already has that version gets a 304 without a body, and a `GET` with a `Range` gets a piece (since 2.0.4):

| The request | Response |
|---|---|
| One range that the file has | 206 with `Content-Range` |
| A range that starts after the end of the file | 416 |
| More than one range, or one that is not valid | 200 with the whole file |
| An `If-Range` of another version of the file | 200 with the whole file |
| An `If-Match` or an `If-Unmodified-Since` | 200 with the whole file: cerver does not check them |

``` bash
$ curl -C - -O http://127.0.0.1:8080/report.pdf	# goes on with a download that was cut
```

The entity tag comes from the size of the file, its times and its inode, so it changes with each change of the file, and it is not the same in two machines. Do not compare its text. A file that changed in the last two seconds has a weak one, that starts with `W/`: with it, an `If-Range` gets the whole file.

When the file can not be opened nothing is sent, and the handler sends its own response:

<!-- check: body -->
``` c
if (
	http_response_send_file (http_receive, HTTP_STATUS_OK, "./report.pdf")
	&& !http_receive->responded
) {
	(void) http_response_send (not_found_error, http_receive);
}
```

The path is opened as it is. **Never use a path that comes from the client**: with `../` it can leave the directory and send any file that the process can read. Choose the file from a value that you check, or serve a directory with [[Static]].

### Entity tags and compression

A route can add an `ETag` to its 200 responses to `GET` and `HEAD`, and answer with a 304 when the client already has the same body. It can also compress its bodies with gzip:

<!-- check: body -->
``` c
http_endpoint_set_etag (endpoint, true);
http_endpoint_set_compression (endpoint, true);
```

`http_group_set_etag ()` and `http_group_set_compression ()` do it for a whole group, see [[Routes]]. The body is still created: a 304 saves the network, not the work of the handler.

A body is compressed when all of this is true:

- cerver was compiled with `make ZLIB=1`, that needs zlib and is off by default (see [[Building]] for the other options);
- the `Accept-Encoding` of the request accepts gzip;
- the body has at least the size of `http_cerver_set_compression_min_size ()`, 1024 bytes by default;
- its `Content-Type` is a text, a json, JavaScript, XML, SVG or a form;
- the response has no `Content-Encoding`, and its status is not 204, 206 or 304;
- the result is smaller.

The bodies of a stream and the files are not compressed.

Do not compress a response that mixes a secret with a text that the client chose: its size can reveal the secret.

### Streams

A stream sends the headers first and the body in pieces. An HTTP/1.1 client gets it with `Transfer-Encoding: chunked`; an HTTP/1.0 one, until the connection closes. The response must not have a `Content-Length`.

The status is already sent when the body starts, so an error in the middle can not change it: check first what can fail. When a piece fails, the client left or it is too slow: stop producing. The time of `http_cerver_set_send_timeout_milliseconds ()` is for each piece, not for the whole stream, see [[HttpLimits]].

## Reference

### A json in one call

They create the body, send it and release it. The keys and the texts are escaped as json. They return 0, or 1 when the response could not be created or sent: also for a `NULL` key or text, and for one that is not UTF-8.

#### `http_response_json_msg_send ()`

``` c
u8 http_response_json_msg_send (
	const HttpReceive *http_receive,
	const http_status status, const char *msg
);
```

Sends `{"msg": "<msg>"}`.

#### `http_response_json_error_send ()`

``` c
u8 http_response_json_error_send (
	const HttpReceive *http_receive,
	const http_status status, const char *error_msg
);
```

Sends `{"error": "<error_msg>"}`.

#### `http_response_json_key_value_send ()`

``` c
u8 http_response_json_key_value_send (
	const HttpReceive *http_receive,
	const http_status status, const char *key, const char *value
);
```

Sends `{"<key>": "<value>"}`.

#### `http_response_json_int_value_send ()`

``` c
u8 http_response_json_int_value_send (
	const HttpReceive *http_receive,
	const http_status status, const char *key, const int value
);
```

Sends `{"<key>": <value>}` with an `int`.

#### `http_response_json_large_int_value_send ()`

``` c
u8 http_response_json_large_int_value_send (
	const HttpReceive *http_receive,
	const http_status status, const char *key, const long value
);
```

Sends `{"<key>": <value>}` with a `long`.

#### `http_response_json_real_value_send ()`

``` c
u8 http_response_json_real_value_send (
	const HttpReceive *http_receive,
	const http_status status, const char *key, const double value
);
```

Sends `{"<key>": <value>}` with a `double`. A NaN or an infinite value is an error.

#### `http_response_json_bool_value_send ()`

``` c
u8 http_response_json_bool_value_send (
	const HttpReceive *http_receive,
	const http_status status, const char *key, const bool value
);
```

Sends `{"<key>": true}` or `{"<key>": false}`.

#### `http_response_json_custom_send ()`

``` c
u8 http_response_json_custom_send (
	const HttpReceive *http_receive,
	const http_status status, const char *json
);
```

Sends a copy of a json that is a string. It is sent as it is, without checking it.

#### `http_response_json_custom_reference_send ()`

``` c
u8 http_response_json_custom_reference_send (
	const HttpReceive *http_receive,
	const http_status status,
	const char *json, const size_t json_len
);
```

Sends a json with its length, without copying it. It is sent as it is, without checking it.

### A text, a json or a file

#### `http_response_render_json ()`

``` c
u8 http_response_render_json (
	const HttpReceive *http_receive,
	const http_status status,
	const char *json, const size_t json_len
);
```

Sends a json with the type `application/json`. It is not copied and it is not checked.

#### `http_response_render_text ()`

``` c
u8 http_response_render_text (
	const HttpReceive *http_receive,
	const http_status status,
	const char *text, const size_t text_len
);
```

Sends a text with the type `text/html; charset=UTF-8`. It is not copied and it is not escaped: escape what came from a client before adding it to a page.

#### `http_response_send_file ()`

``` c
u8 http_response_send_file (
	const HttpReceive *http_receive,
	const http_status status,
	const char *filename
);
```

Sends a file, see [Files](#files). Returns 0, or 1 when the file does not exist, is not a regular file, can not be opened or could not be sent complete. Only when `http_receive->responded` is `false` nothing was sent, and the handler can answer with a 404.

#### `http_response_send_file_generate ()`

``` c
u8 http_response_send_file_generate (
	const HttpReceive *http_receive,
	const http_status status,
	const char *format, ...
);
```

Works like `http_response_send_file ()` with a path from a `printf ()` format. A path longer than 1023 characters is cut.

#### `http_response_handle_video ()`

``` c
u8 http_response_handle_video (const HttpReceive *http_receive, const char *filename);
```

Sends a video as the `Range` of the request says: a piece with 206, the whole video with 200 when there is no range or it is not valid, and a 416 when the range starts after its end. A range without an end sends at most the size of `http_cerver_set_video_chunk_size ()`, and the player asks for the next one. A `HEAD` gets the header of the whole video, without its `Range`. Returns 1 in the same cases as `http_response_send_file ()`.

#### `http_response_handle_video_generate ()`

``` c
u8 http_response_handle_video_generate (const HttpReceive *http_receive, const char *format, ...);
```

Works like `http_response_handle_video ()` with a path from a `printf ()` format. A path longer than 1023 characters is cut.

### Creating a response

#### `http_response_create ()`

``` c
HttpResponse *http_response_create (const http_status status, const void *data, size_t data_len);
```

Creates a response with a status and a copy of a body, that can be `NULL`. Release it with `http_response_delete ()`. `NULL` when it can not be created.

#### `http_response_get ()`

``` c
HttpResponse *http_response_get (void);
```

Takes a response from the pool of cerver, that exists while an HTTP cerver is running. It has the status 200 and no headers. Give it back with `http_response_return ()`. `NULL` when there is none.

#### `http_response_return ()`

``` c
void http_response_return (HttpResponse *response);
```

Gives back a response of `http_response_get ()`. A `NULL` one is ignored.

#### `http_response_delete ()`

``` c
void http_response_delete (void *res_ptr);
```

Releases a response and its body, unless the body is a reference. A `NULL` one is ignored.

#### `http_response_set_status ()`

``` c
void http_response_set_status (HttpResponse *response, const http_status status);
```

Sets the status. The default is `HTTP_STATUS_OK`.

#### `http_response_set_data ()`

``` c
void http_response_set_data (HttpResponse *response, const void *data, const size_t data_len);
```

Sets the body. The response owns it and releases it with `free ()`, so it must come from `malloc ()`. The one that it had is released.

#### `http_response_set_data_ref ()`

``` c
u8 http_response_set_data_ref (HttpResponse *response, const void *data, const size_t data_size);
```

Sets a body that the response does not copy nor release: it has to live until the response is sent. Returns 0, or 1 for a `NULL` argument.

The next ones create a response that is already compiled, to send it many times. Release it with `http_response_delete ()`. They return `NULL` for a `NULL` argument or when the response can not be created.

#### `http_response_json_msg ()`

``` c
HttpResponse *http_response_json_msg (const http_status status, const char *msg);
```

Creates the response `{"msg": "<msg>"}`.

#### `http_response_json_error ()`

``` c
HttpResponse *http_response_json_error (const http_status status, const char *error_msg);
```

Creates the response `{"error": "<error_msg>"}`.

#### `http_response_json_key_value ()`

``` c
HttpResponse *http_response_json_key_value (
	const http_status status, const char *key, const char *value
);
```

Creates the response `{"<key>": "<value>"}`.

#### `http_response_create_json_key_value ()`

``` c
HttpResponse *http_response_create_json_key_value (
	const http_status status, const char *key, const char *value
);
```

Creates the response `{"<key>": "<value>"}`, and its headers can be changed, see `http_response_compile ()`.

#### `http_response_json_int_value ()`

``` c
HttpResponse *http_response_json_int_value (
	const http_status status, const char *key, const int value
);
```

Creates the response `{"<key>": <value>}` with an `int`.

#### `http_response_json_large_int_value ()`

``` c
HttpResponse *http_response_json_large_int_value (
	const http_status status, const char *key, const long value
);
```

Creates the response `{"<key>": <value>}` with a `long`.

#### `http_response_json_real_value ()`

``` c
HttpResponse *http_response_json_real_value (
	const http_status status, const char *key, const double value
);
```

Creates the response `{"<key>": <value>}` with a `double`. `NULL` for a NaN or an infinite value.

#### `http_response_json_bool_value ()`

``` c
HttpResponse *http_response_json_bool_value (
	const http_status status, const char *key, const bool value
);
```

Creates the response `{"<key>": true}` or `{"<key>": false}`.

#### `http_response_json_custom ()`

``` c
HttpResponse *http_response_json_custom (const http_status status, const char *json);
```

Creates a response with a copy of a json that is a string. The json is not checked.

#### `http_response_json_custom_reference ()`

``` c
HttpResponse *http_response_json_custom_reference (
	const http_status status,
	const char *json, const size_t json_len
);
```

Creates a response with a json that is not copied nor released. The json is not checked.

#### `http_response_create_json ()`

``` c
HttpResponse *http_response_create_json (
	const http_status status, const char *json, const size_t json_len
);
```

Creates a response with a json that is not copied nor released, and its headers can be changed, see `http_response_compile ()`. The json is not checked.

### Headers

They return 0, or 1 when the header was not added: a `NULL` argument, a type that does not exist, a value with a line break, or a header that does not fit in the limit of `http_cerver_set_max_response_headers_size ()`, 16 KB by default. The `Content-Type` and the `Content-Length` of their own functions do not have that limit. `http_response_add_json_headers ()` and `http_response_add_video_headers ()` return nothing. The value is copied.

#### `http_response_add_header ()`

``` c
u8 http_response_add_header (
	HttpResponse *response,
	const http_header type, const char *actual_header
);
```

Sets a header. It replaces the ones with the same type.

#### `http_response_header_add ()`

``` c
u8 http_response_header_add (HttpResponse *response, const http_header type, const char *value);
```

Adds a header and keeps the ones with the same type. Use it for `HTTP_HEADER_SET_COOKIE`; never for `Content-Type`, `Content-Length` or `Location`, that must be only once.

#### `http_response_header_add_with_name ()`

``` c
u8 http_response_header_add_with_name (
	HttpResponse *response, const char *name, const char *value
);
```

Adds a header by its name, like `X-Robots-Tag`, and keeps the others with the same name. It also returns 1 for a name that is not valid, and for `Connection`, `Content-Length` and `Transfer-Encoding`, that cerver manages. Since 2.0.2.

#### `http_response_add_custom_header ()`

``` c
u8 http_response_add_custom_header (
	HttpResponse *response,
	const http_header type, const char *format, ...
);
```

Works like `http_response_add_header ()` with a value from a `printf ()` format.

#### `http_response_add_content_type_header ()`

``` c
u8 http_response_add_content_type_header (HttpResponse *response, const ContentType type);
```

Sets the `Content-Type` from a `ContentType`, like `HTTP_CONTENT_TYPE_PDF`, see [[Requests]].

#### `http_response_add_content_length_header ()`

``` c
u8 http_response_add_content_length_header (HttpResponse *response, const size_t length);
```

Sets the `Content-Length`.

#### `http_response_add_json_headers ()`

``` c
void http_response_add_json_headers (HttpResponse *response, const size_t json_len);
```

Sets the `Content-Type` of a json and its `Content-Length`.

#### `http_response_add_content_range_header ()`

``` c
u8 http_response_add_content_range_header (HttpResponse *response, const BytesRange *bytes_range);
```

Sets `Content-Range: bytes <start>-<end>/<file size>` from a range.

#### `http_response_add_video_headers ()`

``` c
void http_response_add_video_headers (
	HttpResponse *response,
	const ContentType content_type, const BytesRange *bytes_range
);
```

Sets the headers of a piece of a video: `Accept-Ranges`, `Content-Type`, `Content-Length` and `Content-Range`.

#### `http_response_set_header ()`

``` c
void http_response_set_header (HttpResponse *response, const void *header, const size_t header_len);
```

Sets the whole header as bytes: the status line, the headers and the empty line. The response owns it and releases it with `free ()`. The bytes are not checked: never add to them a value that came from a client.

### CORS

On a route with CORS cerver adds the header by itself, see [[HttpSecurity]]. These are for a handler that does it.

#### `http_response_add_whitelist_cors_header_from_request ()`

``` c
u8 http_response_add_whitelist_cors_header_from_request (
	const HttpReceive *http_receive,
	HttpResponse *response
);
```

Sets `Access-Control-Allow-Origin` when the `Origin` of the request is in the whitelist of its cerver. Returns 1 when it is not there or the request has none.

#### `http_response_add_whitelist_cors_header_from_cerver ()`

``` c
u8 http_response_add_whitelist_cors_header_from_cerver (
	HttpResponse *response, const HttpCerver *http_cerver, const char *domain
);
```

Sets `Access-Control-Allow-Origin` when a domain is in the whitelist of a cerver. The domain is compared exactly.

#### `http_response_add_cors_header ()`

``` c
u8 http_response_add_cors_header (HttpResponse *response, const char *origin);
```

Sets `Access-Control-Allow-Origin` without checking the origin.

#### `http_response_add_cors_header_from_origin ()`

``` c
u8 http_response_add_cors_header_from_origin (HttpResponse *response, const HttpOrigin *origin);
```

Works like `http_response_add_cors_header ()` with an `HttpOrigin`.

#### `http_response_add_cors_allow_credentials_header ()`

``` c
u8 http_response_add_cors_allow_credentials_header (HttpResponse *response);
```

Sets `Access-Control-Allow-Credentials` to `true`. Use it only with an origin of the whitelist.

#### `http_response_add_cors_allow_methods_header ()`

``` c
u8 http_response_add_cors_allow_methods_header (HttpResponse *response, const char *methods);
```

Sets `Access-Control-Allow-Methods`, like `"GET, HEAD, OPTIONS"`.

#### `http_response_add_whitelist_cors_header ()`

``` c
u8 http_response_add_whitelist_cors_header (HttpResponse *response, const char *domain);
```

Deprecated: use `http_response_add_whitelist_cors_header_from_cerver ()` or `http_response_add_whitelist_cors_header_from_request ()`.

#### `http_response_add_whitelist_cors_header_from_origin ()`

``` c
u8 http_response_add_whitelist_cors_header_from_origin (
	HttpResponse *response, const HttpOrigin *origin
);
```

Deprecated: use `http_response_add_whitelist_cors_header_from_cerver ()` or `http_response_add_whitelist_cors_header_from_request ()`.

### Sending a response

They do not release the response. They return 0 when it was sent and 1 when it was not.

#### `http_response_send ()`

``` c
u8 http_response_send (HttpResponse *response, const HttpReceive *http_receive);
```

Sends a response. It is compiled first when it was not.

#### `http_response_send_split ()`

``` c
u8 http_response_send_split (HttpResponse *response, const HttpReceive *http_receive);
```

Sends a response that has its header compiled and a body, and returns 1 without sending it when one of them is missing.

#### `http_response_create_and_send ()`

``` c
u8 http_response_create_and_send (
	const http_status status, const void *data, size_t data_len,
	const HttpReceive *http_receive
);
```

Creates a response with a copy of a body, sends it and releases it. It has no `Content-Type` nor `Content-Length`: the client knows the end of the body when the connection closes.

#### `http_response_compile ()`

``` c
u8 http_response_compile (HttpResponse *response);
```

Joins the header and the body in one buffer, that is what `http_response_send ()` sends from then on. A response that was compiled does not see its later changes: call `http_response_compile_header ()` and then this function. Returns 0, or 1 for a `NULL` response or without memory.

#### `http_response_compile_header ()`

``` c
void http_response_compile_header (HttpResponse *response);
```

Writes the status and the headers again. It does nothing for a `NULL` response.

#### `http_response_print ()`

``` c
void http_response_print (const HttpResponse *response);
```

Prints a response that is compiled.

### Streams

#### `http_response_stream_begin ()`

``` c
u8 http_response_stream_begin (const HttpReceive *http_receive, HttpResponse *response);
```

Sends the status and the headers. Returns 1, without starting, when the response has a `Content-Length` or the stream had already started; also when the headers could not be sent.

#### `http_response_stream_write ()`

``` c
u8 http_response_stream_write (
	const HttpReceive *http_receive,
	const void *data, const size_t length
);
```

Sends a piece of the body. An empty one is ignored. Returns 1 when it was not sent, and then the stream ended: the next pieces also return 1.

#### `http_response_stream_end ()`

``` c
u8 http_response_stream_end (const HttpReceive *http_receive);
```

Ends the body. cerver ends a stream that its handler did not end. Returns 1 when the stream had not started or it failed.

#### `http_response_stream_abort ()`

``` c
u8 http_response_stream_abort (const HttpReceive *http_receive);
```

Ends the connection without the end of the body, when the handler can not create the rest: the client knows that the response is not complete. Without it cerver ends the stream, and the client takes a cut body as a complete one. The connection ends when the handler returns. Returns 0, or 1 when the stream had not started or had already ended. Since 2.0.2.

#### `http_response_stream_is_active ()`

``` c
bool http_response_stream_is_active (const HttpReceive *http_receive);
```

Returns `true` between the begin and the end of a stream that has not failed.

### Settings

#### `http_cerver_set_compression_min_size ()`

``` c
void http_cerver_set_compression_min_size (HttpCerver *http_cerver, const size_t min_size);
```

Sets the smallest body that is compressed. The default is 1024 bytes.

#### `http_cerver_set_compression_level ()`

``` c
void http_cerver_set_compression_level (HttpCerver *http_cerver, const int level);
```

Sets the level of zlib, from 1 (the fastest) to 9 (the smallest). The default is 6. Another value is ignored with a warning.

#### `http_cerver_set_video_chunk_size ()`

``` c
void http_cerver_set_video_chunk_size (HttpCerver *http_cerver, const size_t chunk_size);
```

Sets the most bytes that `http_response_handle_video ()` sends for a range without an end. The default is 2097152 (2 MB), and 0 restores it.

### Compression

#### `http_compression_available ()`

``` c
bool http_compression_available (void);
```

Returns `true` when cerver was compiled with zlib. Without it, the settings are accepted and nothing is compressed.

#### `http_compression_accepts_gzip ()`

``` c
bool http_compression_accepts_gzip (const char *accept_encoding, const size_t length);
```

Returns `true` when the value of an `Accept-Encoding` accepts gzip, by its name or with a `*`, with a quality over 0.

#### `http_compression_is_compressible ()`

``` c
bool http_compression_is_compressible (const char *content_type, const size_t length);
```

Returns `true` when a `Content-Type` is worth compressing. Its parameters are ignored.

### Entity tags and conditions

For a handler that wants to answer a 304 before it creates the body, with the version of its data. The buffer of a tag has `HTTP_ETAG_SIZE` bytes, 48.

#### `http_etag_from_data ()`

``` c
size_t http_etag_from_data (
	const void *data, const size_t length,
	const bool compressed, char *etag
);
```

Writes the tag of a body, from a hash of its bytes. `compressed` adds a suffix, because a compressed body is another version. Returns its length, 0 on error.

#### `http_etag_from_file ()`

``` c
size_t http_etag_from_file (const struct stat *file_status, char *etag);
```

Writes the weak tag of a file, from its size and its modification time. Returns its length, 0 on error.

#### `http_etag_none_match ()`

``` c
bool http_etag_none_match (
	const char *if_none_match, const size_t if_none_match_length,
	const char *etag, const size_t etag_length
);
```

Returns `true` when the value of an `If-None-Match`, a list of tags or a `*`, has a tag.

#### `http_conditional_not_modified ()`

``` c
bool http_conditional_not_modified (
	const HttpRequest *request,
	const char *etag, const size_t etag_length,
	const time_t last_modified
);
```

Returns `true` when a `GET` or a `HEAD` can be answered with a 304: its `If-None-Match` has the tag, or it has no `If-None-Match` and the data did not change after its `If-Modified-Since`. An empty tag and a time of 0 are not used.

### Dates

The format of HTTP, like `Sun, 06 Nov 1994 08:49:37 GMT`. The buffer has `HTTP_DATE_SIZE` bytes, 30.

#### `http_date_format ()`

``` c
size_t http_date_format (const time_t seconds, char *date);
```

Writes a time. Returns its length, 29, or 0 on error.

#### `http_date_current ()`

``` c
const char *http_date_current (void);
```

Returns the current time. The text belongs to the thread and is valid until its next call.

#### `http_date_parse ()`

``` c
bool http_date_parse (const char *value, const size_t length, time_t *seconds);
```

Reads a date in that same format. Returns `false` for any other. It does not check that the day exists in its month.

### Others

#### `http_status_string ()`

``` c
const char *http_status_string (const http_status status);
```

Returns the phrase of a status, like `"Not Found"`. `"Undefined"` for one that is not in the table. In the 2.1 its name is `http_status_to_string ()`.

#### `http_headers_buffer_find ()`

``` c
bool http_headers_buffer_find (
	const char *buffer, const size_t length,
	const char *name, const size_t name_length,
	const char **value, size_t *value_length
);
```

Finds a header in a header that is already compiled, by its name without case. The value points inside the buffer, without the spaces around it. Returns `false` when it is not there.

#### `http_header_print ()`

``` c
void http_header_print (const HttpHeader *header);
```

Prints a header that is kept in a fixed buffer, an `HttpHeader`.

## See also

- [[HTTP]]: the headers that every response has
- [[Routes]]: the settings of a route
- [[JSON]]: creating a json with many values
- [[Static]]: serving a directory
- [[HttpSecurity]]: CORS and the origins
