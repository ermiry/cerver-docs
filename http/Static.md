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

It has the `Content-Type` of the extension, `Content-Length`, `ETag` and `Last-Modified`, and a client that already has the file gets a 304, see [[Responses]]. The file is not compressed, and a `Range` is ignored: for a video use a route with `http_response_handle_video ()`.

### What is never served

- **A file outside the directory.** A url with `..`, `.` or an empty segment does not get a file, and a symbolic link that goes outside does not either.
- **A file of a route.** When its path inside the directory is the one of a route for that method, it is not served, also with another name that is a symbolic link to it. So a route with authentication can not be avoided by asking for its file.

### What is served

**Everything else in the directory.** cerver does not hide any file by its name: `.env`, `.git/config` or `backup.sql` are served like the others. Use a directory that only has what is public, and never the one of the project.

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

A proxy like nginx serves files with more features: ranges, compression and caches. The static paths are for a small site, or for an application that has to be only one program.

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

## See also

- [[Routes]]: the routes, that go before the files
- [[Responses]]: sending a file from a handler
- [[HttpAuth]]: the types of authentication
- [[HTTP]]: the answer to a request without a route
