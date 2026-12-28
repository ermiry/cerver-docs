# Requests

`#include <cerver/http/http.h>`. This page describes `cerver/http/requests/request.h`, `requests/content.h`, `requests/method.h`, `requests/url.h`, `core/pairs.h`, `headers/types.h` and the ranges of `core/utils.h`.

A handler gets the request already parsed and checked against the [[limits|HttpLimits]] of the cerver. It reads the params of the path, the query, the headers and the body with the functions of this page. The parts of a multipart body are in [[Uploads]].

## Usage

A search that reads the query, a form, and a handler that reads a header and the raw body:

``` c
#include <signal.h>

#include <cerver/http/http.h>

#define MAX_BODY_SIZE		4096

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// GET /search?q=<text>
static void search_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const String *text = http_request_query_params_get_value (request, "q");

	if (text && text->len) {
		(void) http_response_json_key_value_send (
			http_receive, HTTP_STATUS_OK, "q", text->str
		);
	}

	else {
		(void) http_response_json_error_send (
			http_receive, HTTP_STATUS_BAD_REQUEST, "The q param is missing"
		);
	}

}

// POST /subscribe, with a x-www-form-urlencoded body
static void subscribe_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const String *email = http_request_body_get_value (request, "email");

	if (email && email->len) {
		(void) http_response_json_key_value_send (
			http_receive, HTTP_STATUS_OK, "email", email->str
		);
	}

	else {
		(void) http_response_json_error_send (
			http_receive, HTTP_STATUS_BAD_REQUEST, "The email is missing"
		);
	}

}

// POST /notes, with any other body
static void notes_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const char *author = http_request_get_custom_header (request, "X-Author");
	const String *body = http_request_get_body (request);

	if (author && body) {
		cerver_log_msg ("%s sent %zu bytes", author, (size_t) body->len);

		(void) http_response_json_int_value_send (
			http_receive, HTTP_STATUS_CREATED, "length", (int) body->len
		);
	}

	else {
		(void) http_response_json_error_send (
			http_receive, HTTP_STATUS_BAD_REQUEST, "The author or the note is missing"
		);
	}

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("requests", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		http_cerver_set_max_body_size (http_cerver, MAX_BODY_SIZE);

		HttpGroup *root = http_cerver_group_create (http_cerver, "/");
		(void) http_group_get (root, "search", search_handler);
		(void) http_group_post (root, "subscribe", subscribe_handler);
		(void) http_group_post (root, "notes", notes_handler);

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
$ curl "http://127.0.0.1:8080/search?q=hello+world"
{"q": "hello world"}
$ curl http://127.0.0.1:8080/search
{"error": "The q param is missing"}
$ curl -d "email=me@example.com" http://127.0.0.1:8080/subscribe
{"email": "me@example.com"}
$ curl -H "Content-Type: text/plain" -H "x-author: me" -d "a note" http://127.0.0.1:8080/notes
{"length": 6}
```

## Concepts

### How long a value lives

The request belongs to cerver. Its url, its query, its headers, its params and its body live **only while the handler runs**: copy what has to live longer, like the data of a job that another thread will finish. What the functions of this page return is not released, unless the function says it.

Except where a function says that it accepts it, the request must not be `NULL`. The one that a handler receives never is.

### Where each value comes from

For `POST /api/items/18?notify=1`, matched by `api/items/:id`:

| Value | Function | Decoded |
|---|---|---|
| `/api/items/18` | `http_request_get_url ()` | No |
| `notify=1` | `http_request_get_query ()` | No |
| `1` | `http_request_query_params_get_value (request, "notify")` | Yes, and a `+` is a space |
| `18` | `http_request_get_param (request, "id")` | Yes, and a `+` is kept |

A piece of the query without a `=`, like the `a` of `?a&b=1`, is not a param: `http_request_get_query ()` still has it. The value of `q=` is an empty text, so check its `len` too. A decoded value can have any byte: a `%00` is a `\0`, and then `str` read as a string ends before `len`. With a repeated key, the value is the one of the first pair.

### Headers

The headers that cerver knows are the ones of `HTTP_HEADERS_MAP`, in `headers/types.h`: each one has its `HTTP_HEADER_*` value. `http_request_get_header ()` takes that value, and `http_request_get_custom_header ()` takes a name, for any header. The names are compared without case.

A header that is repeated is joined in one value, separated by a comma. `Host`, `Content-Type`, `Content-Length` and `Authorization` must be only once: a request that repeats one of them gets a 400.

### The body

What the handler reads depends on the `Content-Type`, compared without case and without its parameters, like `; charset=utf-8`:

| `Content-Type` | The body |
|---|---|
| `application/x-www-form-urlencoded` | `http_request_body_get_value ()` and `http_request_get_body_values ()` |
| `multipart/form-data` | The parts, in [[Uploads]] |
| Any other | `http_request_get_body ()`, as it arrived |

The body can have any byte, also a `\0`: use its `len`. It always ends with a `\0` that `len` does not count, so a text can be read as a string. A route can also parse a json before its handler, see [[JSON]].

### Decoded data and custom data

A request has two pointers for the application:

- the **decoded data** is the one that the authentication or the json of a route creates before the handler, see [[HttpAuth]];
- the **custom data** is free: a middleware can set it and the handler can read it.

Both have a function that releases them when the request ends. Without one, they are not released.

<!-- check: top -->
``` c
typedef struct Session {

	int user_id;

} Session;

// a middleware that gives a session to the handler
static HttpMiddlewareResult session_middleware (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	HttpMiddlewareResult result = HTTP_MIDDLEWARE_RESULT_STOP;

	Session *session = (Session *) calloc (1, sizeof (Session));
	if (session) {
		session->user_id = 18;

		http_request_set_custom_data ((HttpRequest *) request, session);
		http_request_set_default_delete_custom_data ((HttpRequest *) request);

		result = HTTP_MIDDLEWARE_RESULT_CONTINUE;
	}

	else {
		(void) http_response_send (server_error, http_receive);
	}

	return result;

}

static void session_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const Session *session = (const Session *) http_request_get_custom_data (request);

	(void) http_response_json_int_value_send (
		http_receive, HTTP_STATUS_OK, "user", session->user_id
	);

}
```

## Reference

### The request

The type `RequestMethod` is `HttpRequestMethod` in the 2.1.

#### `http_request_get_method ()`

``` c
RequestMethod http_request_get_method (const HttpRequest *http_request);
```

Returns the method, like `REQUEST_METHOD_GET`.

#### `http_request_get_url ()`

``` c
const String *http_request_get_url (const HttpRequest *http_request);
```

Returns the path of the url, as the client sent it: without the query and without decoding it.

#### `http_request_get_id ()`

``` c
const char *http_request_get_id (const HttpRequest *http_request);
```

Returns the id of the request, when the cerver identifies its requests with `http_cerver_set_request_id ()`. Otherwise it is an empty string.

#### `http_request_get_trace_id ()`

``` c
const char *http_request_get_trace_id (const HttpRequest *http_request);
```

Returns the trace id of the `traceparent` of the request, 32 hexadecimal digits, when the cerver reads it with `http_cerver_set_trace_context ()`. Otherwise it is `NULL`. The client chooses it: use it to search, and never to know who it is. Since 2.0.4.

#### `http_request_get_client_ip ()`

``` c
const char *http_request_get_client_ip (const HttpRequest *http_request);
```

Returns the address of the client. It is the one of the connection, or the one that a trusted proxy forwarded, see [[HttpSecurity]].

### Params

#### `http_request_get_param ()`

``` c
const String *http_request_get_param (const HttpRequest *http_request, const char *name);
```

Returns the param of the path with a name: `"id"` for `:id`. `NULL` for a `NULL` name, or when the route does not have it.

#### `http_request_get_n_params ()`

``` c
unsigned int http_request_get_n_params (const HttpRequest *http_request);
```

Returns how many params the path has.

#### `http_request_get_param_at_idx ()`

``` c
const String *http_request_get_param_at_idx (
	const HttpRequest *http_request, const unsigned int idx
);
```

Returns the param in a position, from 0. `NULL` when it is out of range.

#### `http_request_get_param_name_at_idx ()`

``` c
const char *http_request_get_param_name_at_idx (
	const HttpRequest *http_request, const unsigned int idx
);
```

Returns the name of the param in a position. `NULL` when it has no name or it is out of range.

### Query

#### `http_request_query_params_get_value ()`

``` c
const String *http_request_query_params_get_value (const HttpRequest *http_request, const char *key);
```

Returns the value of a key of the query, decoded, or `NULL` when it is not there. Accepts a `NULL` request.

#### `http_request_get_query_params ()`

``` c
const DoubleList *http_request_get_query_params (const HttpRequest *http_request);
```

Returns the pairs of the query, a `DoubleList` of `KeyValuePair` already decoded. `NULL` without a query.

#### `http_request_get_query ()`

``` c
const String *http_request_get_query (const HttpRequest *http_request);
```

Returns the query without decoding it, `NULL` when the url has none.

### Headers

#### `http_request_get_header ()`

``` c
const String *http_request_get_header (const HttpRequest *http_request, const http_header header);
```

Returns the value of a known header, like `HTTP_HEADER_USER_AGENT`. `NULL` when the request does not have it.

#### `http_request_get_custom_header ()`

``` c
const char *http_request_get_custom_header (const HttpRequest *http_request, const char *header);
```

Returns the value of the header with a name, compared without case. It looks for a header that cerver does not know first, and then for a known one. `NULL` when the request does not have it.

#### `http_request_get_custom_headers_count ()`

``` c
size_t http_request_get_custom_headers_count (const HttpRequest *http_request);
```

Returns how many headers of the request are not in the table of known ones.

#### `http_request_get_content_type_string ()`

``` c
const String *http_request_get_content_type_string (const HttpRequest *http_request);
```

Returns the `Content-Type` as it arrived, `NULL` without one.

#### `http_request_get_content_type ()`

``` c
ContentType http_request_get_content_type (const HttpRequest *http_request);
```

Returns the `ContentType` of the request, compared without case and without its parameters. `HTTP_CONTENT_TYPE_NONE` without a `Content-Type` or with an unknown one.

#### `http_request_content_type_is_json ()`

``` c
bool http_request_content_type_is_json (const HttpRequest *http_request);
```

Returns `true` when the `Content-Type` is `application/json`, compared without case and without its parameters, and `false` without one.

#### `http_header_string ()`

``` c
const char *http_header_string (const http_header header);
```

Returns the name of a header, like `"Content-Type"`. A value out of the table has the one of `HTTP_HEADER_UNDEFINED`. In the 2.1 its name is `http_header_to_string ()`.

#### `http_header_description ()`

``` c
const char *http_header_description (const http_header header);
```

Returns what a header is for, a short text.

#### `http_header_type_with_string ()`

``` c
http_header http_header_type_with_string (const char *header_type_string);
```

Returns the header with a name, compared without case, or `HTTP_HEADER_UNDEFINED`.

### Body

#### `http_request_get_body ()`

``` c
const String *http_request_get_body (const HttpRequest *http_request);
```

Returns the body, `NULL` when the request has none or when it is multipart.

#### `http_request_body_get_value ()`

``` c
const String *http_request_body_get_value (const HttpRequest *http_request, const char *key);
```

Returns the value of a key of a `x-www-form-urlencoded` body, decoded, or `NULL` when it is not there.

#### `http_request_get_body_values ()`

``` c
const DoubleList *http_request_get_body_values (const HttpRequest *http_request);
```

Returns the pairs of a `x-www-form-urlencoded` body, a `DoubleList` of `KeyValuePair` already decoded. `NULL` for any other body.

### Data of the application

#### `http_request_get_custom_data ()`

``` c
const void *http_request_get_custom_data (const HttpRequest *http_request);
```

Returns the custom data, `NULL` when there is none.

#### `http_request_set_custom_data ()`

``` c
void http_request_set_custom_data (HttpRequest *http_request, void *custom_data);
```

Sets the custom data. The one that it had is not released.

#### `http_request_set_delete_custom_data ()`

``` c
void http_request_set_delete_custom_data (
	HttpRequest *http_request, void (*delete_custom_data)(void *)
);
```

Sets the function that releases the custom data when the request ends. With `NULL` it is not released.

#### `http_request_set_default_delete_custom_data ()`

``` c
void http_request_set_default_delete_custom_data (HttpRequest *http_request);
```

Releases the custom data with `free ()`.

#### `http_request_get_decoded_data ()`

``` c
const void *http_request_get_decoded_data (const HttpRequest *http_request);
```

Returns the decoded data, `NULL` when there is none.

#### `http_request_set_decoded_data ()`

``` c
void http_request_set_decoded_data (HttpRequest *http_request, void *decoded_data);
```

Sets the decoded data. The one that it had is not released.

#### `http_request_set_delete_decoded_data ()`

``` c
void http_request_set_delete_decoded_data (
	HttpRequest *http_request, void (*delete_decoded_data)(void *)
);
```

Sets the function that releases the decoded data when the request ends. With `NULL` it is not released.

#### `http_request_set_default_delete_decoded_data ()`

``` c
void http_request_set_default_delete_decoded_data (HttpRequest *http_request);
```

Releases the decoded data with `free ()`.

### Ranges

A client asks for a piece of a file with the `Range` header. `http_response_handle_video ()` already uses it (see [[Responses]]): these functions are for a handler that sends its own pieces.

| `Range` | `type` | `start` and `end` |
|---|---|---|
| `bytes=0-` | `HTTP_RANGE_TYPE_EMPTY` | 0, without an end |
| `bytes=500-` | `HTTP_RANGE_TYPE_FIRST` | 500, without an end |
| `bytes=500-999` | `HTTP_RANGE_TYPE_FULL` | 500 and 999, both included |
| `bytes=-500` | `HTTP_RANGE_TYPE_SUFFIX` | The last 500 bytes: `end` is 500 |

#### `http_request_get_bytes_range ()`

``` c
bool http_request_get_bytes_range (const HttpRequest *http_request, BytesRange *bytes_range);
```

Reads the `Range` of the request. Returns `false`, without changing the range, when there is none, when its unit is not `bytes` or when it has no numbers. The client chooses both: before using them, check that `start` is not after `end`, and compare the two with the size of the file. In a suffix, `end` is a number of bytes.

#### `http_bytes_range_init ()`

``` c
void http_bytes_range_init (BytesRange *bytes_range);
```

Sets the values of a range to 0 and its type to `HTTP_RANGE_TYPE_NONE`. Call it before `http_request_get_bytes_range ()`.

#### `http_bytes_range_print ()`

``` c
void http_bytes_range_print (const BytesRange *bytes_range);
```

Prints a range.

#### `http_range_type_string ()`

``` c
const char *http_range_type_string (const RangeType range_type);
```

Returns the name of a type of range, like `"Suffix"`. In the 2.1 its name is `http_range_type_to_string ()`.

### Methods

#### `http_request_method_str ()`

``` c
const char *http_request_method_str (const RequestMethod request_method);
```

Returns the name of a method that a route can have, like `"GET"`: `DELETE`, `GET`, `HEAD`, `POST`, `PUT`, `CONNECT`, `OPTIONS`, `TRACE` or `PATCH`. In the 2.1 its name is `http_request_method_to_string ()`.

#### `http_request_method_is_valid ()`

``` c
bool http_request_method_is_valid (const RequestMethod request_method);
```

Returns `true` when a value is one of those methods.

#### `http_method_str ()`

``` c
const char *http_method_str (const enum http_method m);
```

Returns the name of any method that the parser knows, also the ones of WebDAV and others that a route can not have. `"NONE"` for a value out of the table. In the 2.1 its name is `http_request_method_to_string ()`.

### Content types

The table is `HTTP_CONTENT_TYPE_MAP`, in `requests/content.h`: each `HTTP_CONTENT_TYPE_*` has an extension, a description and a mime. The strings are static, do not release them.

#### `http_content_type_mime ()`

``` c
const char *http_content_type_mime (const ContentType content_type);
```

Returns the mime of a content type, like `"application/json"`.

#### `http_content_type_extension ()`

``` c
const char *http_content_type_extension (const ContentType content_type);
```

Returns its extension, like `"json"`.

#### `http_content_type_description ()`

``` c
const char *http_content_type_description (const ContentType content_type);
```

Returns its description.

#### `http_content_type_with_mime ()`

``` c
ContentType http_content_type_with_mime (const char *mime_string);
```

Returns the content type of a mime, compared without case and without its parameters. `HTTP_CONTENT_TYPE_NONE` for one that is not in the table.

#### `http_content_type_with_extension ()`

``` c
ContentType http_content_type_with_extension (const char *extension_string);
```

Returns the content type of an extension without its dot, compared exactly. `HTTP_CONTENT_TYPE_NONE` for one that is not in the table.

#### `http_content_type_mime_with_extension ()`

``` c
const char *http_content_type_mime_with_extension (const char *extension_string);
```

Returns the mime of an extension without its dot, or `NULL` for one that is not in the table.

#### `http_content_type_from_filename ()`

``` c
ContentType http_content_type_from_filename (const char *filename);
```

Returns the content type of a file from its extension. It does not read the file, so it says nothing about its real content.

#### `http_content_type_is_json ()`

``` c
bool http_content_type_is_json (const char *description);
```

Returns `true` when a text is `application/json`, compared without case and without its parameters.

### Urls

#### `http_url_encode ()`

``` c
char *http_url_encode (const char *str);
```

Returns a new string with the text encoded for a query: the letters, the digits and `-_.~` are kept, a space is a `+` and any other byte is a `%XX`. Release it with `free ()`. `NULL` for a `NULL` text or without memory.

#### `http_url_decode ()`

``` c
char *http_url_decode (const char *str);
```

Returns a new string with the text decoded: a `%XX` is its byte and a `+` is a space. An escape that is not valid is copied as it is. Release it with `free ()`. `NULL` for a `NULL` text or without memory.

#### `http_url_decode_path ()`

``` c
size_t http_url_decode_path (char *destination, const char *source, const size_t length);
```

Decodes a segment of a path into a buffer with room for `length` bytes, and returns the length of the result. A `+` is kept, and the result does not end with a `\0`.

### Pairs

What the lists of the query and of a form have: a `KeyValuePair` with its `key` and its `value`, two `String` that can be `NULL`.

#### `key_value_pairs_get_value ()`

``` c
const String *key_value_pairs_get_value (const DoubleList *pairs, const char *key);
```

Returns the value of the first pair with a key. It belongs to the pair. `NULL` when it is not there or for a `NULL` argument.

#### `http_query_pairs_get_value ()`

``` c
const String *http_query_pairs_get_value (const DoubleList *pairs, const char *key);
```

Works like `key_value_pairs_get_value ()`.

#### `key_value_pairs_print ()`

``` c
void key_value_pairs_print (const DoubleList *pairs);
```

Prints the pairs of a list.

#### `http_query_pairs_print ()`

``` c
void http_query_pairs_print (const DoubleList *pairs);
```

Works like `key_value_pairs_print ()`.

#### `http_parse_query_into_pairs ()`

``` c
DoubleList *http_parse_query_into_pairs (const char *first, const char *last);
```

Creates the pairs of a text like `a=1&b=2`, from its first character to the one after its last. The keys and the values are not decoded. Release the list with `dlist_delete ()`. `NULL` for a `NULL` argument or without memory.

#### `key_value_pair_create ()`

``` c
KeyValuePair *key_value_pair_create (const char *key, const char *value);
```

Creates a pair with copies of a key and a value. Release it with `key_value_pair_delete ()`.

#### `key_value_pair_new ()`

``` c
KeyValuePair *key_value_pair_new (void);
```

Creates an empty pair.

#### `key_value_pair_delete ()`

``` c
void key_value_pair_delete (void *kvp_ptr);
```

Releases a pair with its key and its value.

### To debug

They write the data of the client to the output, that can have tokens and passwords: use them only while developing.

#### `http_request_headers_print ()`

``` c
void http_request_headers_print (const HttpRequest *http_request);
```

Logs the known headers that the request has.

#### `http_request_headers_print_full ()`

``` c
void http_request_headers_print_full (const HttpRequest *http_request);
```

Logs every known header, with `NULL` for the ones that the request does not have.

#### `http_request_query_params_print ()`

``` c
void http_request_query_params_print (const HttpRequest *http_request);
```

Prints the pairs of the query.

### Creating a request

cerver creates the request of a handler. These are for the code that needs one without a client, like a test.

#### `http_request_create ()`

``` c
HttpRequest *http_request_create (void);
```

Creates an empty request. `NULL` without memory.

#### `http_request_new ()`

``` c
HttpRequest *http_request_new (void);
```

Works like `http_request_create ()`.

#### `http_request_delete ()`

``` c
void http_request_delete (HttpRequest *http_request);
```

Releases a request that was created with them. Never call it with the request of a handler.

#### `http_request_id_is_valid ()`

``` c
bool http_request_id_is_valid (const char *value, const size_t length);
```

Returns `true` when a text can be the id of a request: from 1 to 64 characters of `[A-Za-z0-9._-]`.

#### `http_request_id_generate ()`

``` c
u8 http_request_id_generate (char *id);
```

Writes a new UUID v4 in a buffer of at least 37 bytes. Returns 0, or 1 for a `NULL` buffer or when there are no random bytes.

## See also

- [[Routes]]: the params of a path and the middlewares
- [[Responses]]: what a handler sends
- [[Uploads]]: the parts of a multipart body
- [[JSON]]: a json body
- [[HttpLimits]]: how big a request can be and how long it can take
