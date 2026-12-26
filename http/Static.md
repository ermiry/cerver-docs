# Static

`#include <cerver/http/http.h>`. This page describes `cerver/http/core/public.h`.

A static path is a directory whose files are served by their url: the pages, the styles and the images of a site. The routes always go first, and a whole directory can ask for authentication.

## Usage

An API and the files of its site:

``` c
#include <signal.h>

#include <cerver/http/http.h>

#define PUBLIC_PATH		"./public"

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

	const u8 failed = http_response_send_file (
		http_receive, HTTP_STATUS_OK, PUBLIC_PATH "/index.html"
	);

	// once the file starts to be sent, there is no other response
	if (failed && !http_receive->responded) {
		(void) http_response_send (not_found_error, http_receive);
	}

}

// GET /api/status
static void status_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "alive");

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("site", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		http_cerver_set_not_found_handler (http_cerver);

		(void) http_cerver_static_path_add (http_cerver, PUBLIC_PATH);

		HttpGroup *root = http_cerver_group_create (http_cerver, "/");
		(void) http_group_root_add (root, REQUEST_METHOD_GET, home_handler);
		(void) http_group_get (root, "api/status", status_handler);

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

With `public/index.html` and `public/css/site.css`:

``` bash
$ curl http://127.0.0.1:8080/
<h1>The site</h1>
$ curl http://127.0.0.1:8080/css/site.css
h1 { color: teal; }
$ curl http://127.0.0.1:8080/css/other.css
{"error": "Not found!"}
```

## Concepts

### Which requests get a file

A request gets a file when all of this is true:

- it is a `GET` or a `HEAD` and no route handles it;
- its url has a `.` in any place: `/LICENSE` is not served, and `/v1.0/LICENSE` is;
- the path inside one of the directories is a regular file, with less than 256 bytes in total. The directories are searched in the order in which they were added, and the first one that has the file serves it.

The url is used **without decoding it**: a file with a space or an accent in its name is not found. A directory is never listed, and it has no index page: add a route for `/`, like the example.

A file that can not be opened is answered with a 500. A request that does not find its file is answered like any other without a route: the catch all handler, or a 404 with `http_cerver_set_not_found_handler ()`, see [[HTTP]].

### The response

It has the `Content-Type` of the extension, `Content-Length`, `Accept-Ranges`, `ETag` and `Last-Modified`. A client that already has the file gets a 304, and one that asks for a `Range` gets only those bytes (since 2.0.4), so a download that was cut can be resumed. Both work like in `http_response_send_file ()`, see [[Responses]].

### Cache

With the entity tag a client still asks for the file each time. `http_static_path_set_cache_control ()` tells it for how long it does not need to ask (since 2.0.4):

<!-- check: top -->
``` c
static void assets_add (HttpCerver *http_cerver) {

	// the name of these files has the hash of their content
	HttpStaticPath *assets = http_cerver_static_path_add (http_cerver, "/srv/site/assets");
	(void) http_static_path_set_cache_control (assets, "public, max-age=31536000, immutable");
	http_static_path_set_precompressed (assets, true);

}
```

Use a long time only for files whose name changes with their content: a client does not see a change before that time ends. It is in the 200, the 206 and the 304, and never in an error.

### Compressed files

cerver does not compress a file when it sends it. With `http_static_path_set_precompressed ()` it sends the one that you compressed before (since 2.0.4): a request for `app.js` that accepts gzip gets `app.js.gz`, with the `Content-Type` of `app.js`.

``` bash
$ gzip -k public/app.js
$ curl -s -o /dev/null -D - -H "Accept-Encoding: gzip" http://127.0.0.1:8080/app.js | grep -i encoding
Content-Encoding: gzip
Vary: Accept-Encoding
```

Create it again each time that the file changes: one that is older than its original is not used.

### What is never served

- **A file outside the directory.** A url with `..`, `.` or an empty segment does not get a file, and a symbolic link that goes outside does not either.
- **A file of a route.** When its path inside the directory is the one of a route for that method, it is not served, also with another name that is a symbolic link to it. So a route with authentication can not be avoided by asking for its file.

- **A hidden file** (since 2.0.2), like `/.env` or `/.git/config`: any segment of its path that starts with a dot. A link to a hidden file is hidden too. Only `/.well-known` is served, without the hidden files inside it.

A volume of a ConfigMap or a Secret of Kubernetes keeps its files behind hidden directories, so they are not found. To serve them, use `http_static_path_set_hidden_files ()` in a directory that only has that volume.

### What is served

**Everything else in the directory.** cerver only hides the names that start with a dot: `backup.sql` or `config.json` are served like the others. Use a directory that only has what is public, and never the one of the project.

A symbolic link that stays inside the directory is served.

### Files with authentication

The authentication is of a whole directory:

<!-- check: top -->
``` c
static void reports_add (HttpCerver *http_cerver) {

	HttpStaticPath *reports = http_cerver_static_path_add (http_cerver, "/srv/reports");
	http_static_path_set_auth (reports, HTTP_ROUTE_AUTH_TYPE_BEARER);

}
```

A request without a valid token gets a 401. When there is any protected directory, a request for a file that does not exist also gets the 401, so nobody can find out which files there are.

The same file can be in more than one directory, or have several names with a hard link. **Protect every directory that has it**: the first one that finds the file decides. The keys of the tokens and the other types of authentication are in [[HttpAuth]].

### In production

The static paths are for a small site, or for an application that has to be only one program. Behind a balancer with many replicas, the same file has another entity tag in each one: a client that changes of replica downloads it again, and does not resume a download.

## Reference

Add the directories before `cerver_start ()`.

#### `http_cerver_static_path_add ()`

``` c
HttpStaticPath *http_cerver_static_path_add (HttpCerver *http_cerver, const char *static_path);
```

Adds a directory. The path is copied; use an absolute one, because a relative one depends on where the program runs. It is not checked: a directory that does not exist has no files. Returns the static path, that the cerver owns, or `NULL` for a `NULL` argument or without memory.

#### `http_receive_public_path_remove ()`

``` c
u8 http_receive_public_path_remove (HttpCerver *http_cerver, const char *static_path);
```

Removes a directory, with the same path that was added, and releases its static path. Returns 0, or 1 when it was not there.

#### `http_static_path_set_auth ()`

``` c
void http_static_path_set_auth (HttpStaticPath *static_path, HttpRouteAuthType auth_type);
```

Sets the authentication of the files of a directory. The default is `HTTP_ROUTE_AUTH_TYPE_NONE`. The types are in [[HttpAuth]].

#### `http_static_path_set_decode_data ()`

``` c
void http_static_path_set_decode_data (
	HttpStaticPath *static_path,
	void *(*decode_data)(void *),
	void (*delete_decoded_data)(void *)
);
```

Sets the function that creates the decoded data from the token, with `HTTP_ROUTE_AUTH_TYPE_BEARER`, and the one that releases it.

#### `http_static_path_set_authentication_handler ()`

``` c
void http_static_path_set_authentication_handler (
	HttpStaticPath *static_path,
	HttpAuthenticationHandler authentication_handler
);
```

Sets the function that authenticates the requests, with `HTTP_ROUTE_AUTH_TYPE_CUSTOM`. It returns 0 when the request can continue and 1 when it can not.

#### `http_static_path_set_hidden_files ()`

``` c
void http_static_path_set_hidden_files (HttpStaticPath *static_path, const bool hidden_files);
```

Sets whether the hidden files of a directory are served. The default is `false`. Since 2.0.2.

#### `http_static_path_set_cache_control ()`

``` c
u8 http_static_path_set_cache_control (HttpStaticPath *static_path, const char *cache_control);
```

Sets the `Cache-Control` of the files of a directory. There is none by default. The value is copied, and `NULL` removes it. Returns 0, or 1 for a `NULL` static path, a value that is empty, has a control character or does not fit in 256 bytes, or without memory: then the one that it had stays. Since 2.0.4.

#### `http_static_path_set_precompressed ()`

``` c
void http_static_path_set_precompressed (HttpStaticPath *static_path, const bool precompressed);
```

Sets whether a request that accepts gzip gets the file with `.gz` at the end of its name. The default is `false`. A `.gz` that does not exist, that is older than its original, or that would not be served by itself is not used, and a `.gz` alone does not serve its original. Since 2.0.4.

## See also

- [[Routes]]: the routes, that go before the files
- [[Responses]]: sending a file from a handler
- [[HttpAuth]]: the types of authentication
- [[HTTP]]: the answer to a request without a route
