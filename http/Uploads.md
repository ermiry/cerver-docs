# Uploads

`#include <cerver/http/http.h>`. This page describes `cerver/http/core/uploads.h`, `requests/multipart.h` and the functions of the parts of `requests/request.h`.

A form with files arrives as `multipart/form-data`: a body with many parts, where each one is a file or a value. cerver writes the files to the disk while they arrive, so a big file does not take memory, and the handler gets the parts already saved. A route has to say that it accepts them.

## Usage

A route that receives a photo. It has limits, it checks what the file really is, and only the photos that it accepts stay in the disk:

``` c
#include <signal.h>

#include <cerver/files/files.h>
#include <cerver/http/http.h>

#define MAX_BODY_SIZE		(6 << 20)
#define MAX_FILE_SIZE		(5 << 20)
#define MAX_PARTS			4

#define UPLOADS_PATH		"./uploads"
#define PHOTOS_PATH			"./photos"
#define DIRECTORIES_MODE	0700

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// moves the photo to its place, with a name that the client does not choose
// returns 0 on success, 1 on error
static unsigned int photo_save (MultiPart *photo) {

	char id[HTTP_REQUEST_ID_UUID_LENGTH + 1] = { 0 };

	return http_request_id_generate (id) || http_multi_part_move_file_generate_destination (
		photo, PHOTOS_PATH "/%s.png", id
	);

}

// POST /photos
static void photo_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const MultiPart *photo = http_request_multi_parts_get (request, "photo");

	if (
		!photo || !http_multi_part_is_file (photo)
		|| (files_image_get_type (http_multi_part_get_saved_filename (photo)) != IMAGE_TYPE_PNG)
	) {
		(void) http_response_json_error_send (
			http_receive, HTTP_STATUS_BAD_REQUEST, "A png photo is needed"
		);
	}

	else if (photo_save ((MultiPart *) photo)) {
		(void) http_response_send (server_error, http_receive);
	}

	else {
		(void) http_response_json_msg_send (http_receive, HTTP_STATUS_CREATED, "Photo saved");
	}

}

static void uploads_set (HttpCerver *http_cerver) {

	http_cerver_set_max_body_size (http_cerver, MAX_BODY_SIZE);
	http_cerver_set_max_file_size (http_cerver, MAX_FILE_SIZE);
	http_cerver_set_max_multipart_parts (http_cerver, MAX_PARTS);

	http_cerver_set_uploads_path (http_cerver, UPLOADS_PATH);
	http_cerver_set_default_uploads_filename_generator (http_cerver);

	// what the handler does not move is removed when the request ends
	http_cerver_set_uploads_delete_when_done (http_cerver, true);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	if (
		files_create_dir (UPLOADS_PATH, DIRECTORIES_MODE)
		|| files_create_dir (PHOTOS_PATH, DIRECTORIES_MODE)
	) return retval;

	cerver_init ();

	web_cerver = cerver_create_web ("photos", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		uploads_set (http_cerver);

		HttpGroup *root = http_cerver_group_create (http_cerver, "/");
		HttpEndpoint *photos = http_group_post (root, "photos", photo_handler);
		http_endpoint_set_modifier (photos, HTTP_ROUTE_MODIFIER_MULTI_PART);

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
$ curl -F "photo=@photo.png" http://127.0.0.1:8080/photos
{"msg": "Photo saved"}
$ curl -F "photo=@notes.txt" http://127.0.0.1:8080/photos
{"error": "A png photo is needed"}
```

This example has no authentication, so anyone who can connect fills the disk: add it before opening it to a network, see [[HttpAuth]].

## Concepts

### The route has to accept them

A route receives multipart requests only with `HTTP_ROUTE_MODIFIER_MULTI_PART`. Set it in an endpoint, in a group or in an `HttpRoute`:

<!-- check: body -->
``` c
http_endpoint_set_modifier (endpoint, HTTP_ROUTE_MODIFIER_MULTI_PART);
http_group_set_modifier (group, HTTP_ROUTE_MODIFIER_MULTI_PART);

HttpRoute *route = http_route_create (REQUEST_METHOD_POST, "upload", handler);
http_route_set_modifier (route, HTTP_ROUTE_MODIFIER_MULTI_PART);
```

The endpoints of a group take the modifier of the group. The children of an `HttpRoute` do **not** take the one of their parent.

Without the modifier, a multipart request gets a **415**: its handler does not run and none of its files is saved. It is also so for a form that only has values, like the one of `curl -F "name=value"`. The 415 is sent before the body is received and the connection is closed, so a client that is still sending a big body can see the closed connection before it reads the response.

The authentication of the route goes before the 415, except in a route that authenticates with the body: there the 415 goes first.

With the modifier, a multipart request without its boundary, or whose body does not end with its last boundary, gets a 400: the handler never gets a file that was cut. One that only has the last boundary, without any part, gets it too, and one with an empty body arrives at the handler without parts. The route still accepts any other type of body.

### The limits

The defaults are very high for most applications: **lower them** to what your files need.

| Limit | Default | What exceeds it gets |
|---|---|---|
| `http_cerver_set_max_body_size ()`, everything together | 512 MB | 413 |
| `http_cerver_set_max_file_size ()`, each file | 512 MB | 413 |
| `http_cerver_set_max_multipart_parts ()` | 1024 parts | 413 |
| `http_cerver_set_max_header_size ()`, the headers of each part | 64 KB | 431 |

The files go to the disk, but **the values stay in memory**, and only the limit of the body counts for them. One route can have its own limit of the body with `http_endpoint_set_max_body_size ()`. The request also has to arrive in time, see [[HttpLimits]].

### The names of the files

A file has several names:

| Name | Function | Can it be trusted? |
|---|---|---|
| The one that the client sent | `http_multi_part_get_original_filename ()` | **No**: it can have `../`, quotes or any byte |
| The clean one: only letters, digits, `-`, `_` and `.` | `http_multi_part_get_filename ()` | It is safe as a name, but the client chose it |
| The path where cerver saved it | `http_multi_part_get_saved_filename ()` | Yes |

Never use the original name in a path, and escape it before showing it in a page. The extension also comes from the client: a file named `photo.png` can have anything, so check its content. `files_image_get_type ()` reads the first bytes of the file: it tells a png from a program, not a good png from a broken one.

cerver saves the file with its clean name, or with the one of the filename generator. `http_cerver_set_default_uploads_filename_generator ()` gives a different name to each file. A file that exists is never overwritten: cerver adds a number to the name of the new one, up to 64, and a request that finds all of them taken gets a 500.

The name of the saved file, without its directories, has up to **251 bytes**, or 254 with that number: a longer one is cut, and keeps its extension when it is short. So save in your database the path of `http_multi_part_get_saved_filename ()`, that has up to 1023 bytes, and not a name that you build again from the original.

To give your own name, set a generator:

<!-- check: top -->
``` c
static void avatar_filename_generator (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	char id[HTTP_REQUEST_ID_UUID_LENGTH + 1] = { 0 };

	(void) http_receive;

	if (!http_request_id_generate (id)) {
		http_multi_part_set_generated_filename (
			http_request_get_current_mpart (request), "avatar-%s", id
		);
	}

}
```

A generated name is not cleaned and can have directories: do not build it with the original name.

### The directory of the files

`http_cerver_set_uploads_path ()` is where the files are saved. **Create it before**: cerver only creates it when there is a dirname generator, and a file that can not be saved is answered with a 500. Without a path nothing is saved, and the saved name of each file is empty.

Choose a directory that is not served as a [[static path|Static]] and where nothing is executed. The files have the mode 0644 by default, and the directories 0755.

With `http_cerver_set_default_uploads_dirname_generator ()` each request has its own directory inside the path. cerver creates it, and removes it at the end if it is empty.

### Who removes the files

| The request | What happens to its files |
|---|---|
| It did not arrive complete, it exceeded a limit or the client left | cerver removes them |
| Its handler ran, or a middleware answered it, by default | **They stay.** The application moves them or removes them |
| Its handler ran, with `http_cerver_set_uploads_delete_when_done ()` | cerver removes them when the request ends, except the ones that were moved. After `http_request_multi_part_keep_files ()` all of them stay |

With the default, a handler or a middleware that rejects a request has to call `http_request_multi_part_discard_files ()`, or the disk fills with files that nobody uses. It is easier to enable the removal and move what you want to keep, like the first example.

### Reading the parts

`http_request_multi_parts_get ()` finds a part by its name, and the iterator goes through all of them:

<!-- check: top -->
``` c
static void parts_print (const HttpRequest *request) {

	if (http_request_multi_parts_iter_start (request)) {
		const MultiPart *part = NULL;
		while ((part = http_request_multi_parts_iter_get_next (request)) != NULL) {
			if (http_multi_part_is_file (part)) {
				(void) printf ("file with %u bytes\n", http_multi_part_get_total_wrote (part));
			}

			else {
				(void) printf ("value with %d bytes\n", http_multi_part_get_value_len (part));
			}
		}
	}

}
```

With a repeated name, like the one of an `<input type="file" multiple>`, `http_request_multi_parts_get ()` returns the first part: use the iterator to get all of them. A file input that the user left empty is a part of type file, without a filename and without a saved file.

The parts belong to the request and live while the handler runs.

## Reference

### Settings

They are called before `cerver_start ()` and ignore a `NULL` cerver.

#### `http_cerver_set_uploads_path ()`

``` c
void http_cerver_set_uploads_path (HttpCerver *http_cerver, const char *uploads_path);
```

Sets the directory where the files are saved. There is none by default. The path is copied, up to 255 characters. `NULL` keeps the current one.

#### `http_cerver_generate_uploads_path ()`

``` c
void http_cerver_generate_uploads_path (HttpCerver *http_cerver, const char *format, ...);
```

Works like `http_cerver_set_uploads_path ()` with a path from a `printf ()` format.

#### `http_cerver_set_uploads_file_mode ()`

``` c
void http_cerver_set_uploads_file_mode (HttpCerver *http_cerver, const unsigned int file_mode);
```

Sets the mode of the files. The default is 0644.

#### `http_cerver_set_uploads_dir_mode ()`

``` c
void http_cerver_set_uploads_dir_mode (HttpCerver *http_cerver, const unsigned int dir_mode);
```

Sets the mode of the directories that cerver creates. The default is 0755.

#### `http_cerver_set_uploads_delete_when_done ()`

``` c
void http_cerver_set_uploads_delete_when_done (HttpCerver *http_cerver, bool value);
```

Removes the files of a request when it ends, except after `http_request_multi_part_keep_files ()`. The default is `false`.

#### `http_cerver_set_default_uploads_filename_generator ()`

``` c
void http_cerver_set_default_uploads_filename_generator (HttpCerver *http_cerver);
```

Names each file `<socket>-<time>-<request>-<file>-<clean name>`, that is different for each one while the cerver runs.

#### `http_cerver_set_uploads_filename_generator ()`

``` c
void http_cerver_set_uploads_filename_generator (
	HttpCerver *http_cerver,
	void (*uploads_filename_generator)(
		const HttpReceive *http_receive,
		const HttpRequest *request
	)
);
```

Sets your own generator, that runs for each file before it is saved. It calls `http_multi_part_set_generated_filename ()` with the part of `http_request_get_current_mpart ()`. When it does not set a name, the file gets its clean one, with a warning. `NULL` removes the generator.

#### `http_cerver_default_uploads_filename_generator ()`

``` c
void http_cerver_default_uploads_filename_generator (
	const HttpReceive *http_receive,
	const HttpRequest *request
);
```

The generator of `http_cerver_set_default_uploads_filename_generator ()`, to call it from yours.

#### `http_cerver_set_default_uploads_dirname_generator ()`

``` c
void http_cerver_set_default_uploads_dirname_generator (HttpCerver *http_cerver);
```

Saves the files of each request in their own directory, `<socket>-<time>-<request>`.

#### `http_cerver_set_uploads_dirname_generator ()`

``` c
void http_cerver_set_uploads_dirname_generator (
	HttpCerver *http_cerver,
	void (*uploads_dirname_generator)(
		const HttpReceive *http_receive,
		const HttpRequest *request
	)
);
```

Sets your own generator, that runs once for each multipart request. It calls `http_request_set_dirname ()`. `NULL` saves the files in the uploads path.

#### `http_cerver_default_uploads_dirname_generator ()`

``` c
void http_cerver_default_uploads_dirname_generator (
	const HttpReceive *http_receive,
	const HttpRequest *request
);
```

The generator of `http_cerver_set_default_uploads_dirname_generator ()`, to call it from yours.

### The parts of a request

They return `NULL`, or `false`, for a `NULL` request, except `http_request_multi_parts_iter_get_next ()`, that needs one. What they return belongs to the request, except the two lists.

#### `http_request_multi_parts_get ()`

``` c
const MultiPart *http_request_multi_parts_get (const HttpRequest *http_request, const char *key);
```

Returns the first part with a name, `NULL` when there is none.

#### `http_request_multi_parts_get_value ()`

``` c
const char *http_request_multi_parts_get_value (const HttpRequest *http_request, const char *key);
```

Returns the value of the first part with a name, `NULL` when there is none.

#### `http_request_multi_parts_get_filename ()`

``` c
const char *http_request_multi_parts_get_filename (const HttpRequest *http_request, const char *key);
```

Returns the clean filename of the first part with a name, `NULL` when there is none. It is empty for a value.

#### `http_request_multi_parts_get_saved_filename ()`

``` c
const char *http_request_multi_parts_get_saved_filename (
	const HttpRequest *http_request, const char *key
);
```

Returns the path of the saved file of the first part with a name, `NULL` when there is none. It is empty for a file that was not saved.

#### `http_request_multi_parts_iter_start ()`

``` c
bool http_request_multi_parts_iter_start (const HttpRequest *http_request);
```

Goes to the first part. Returns `false` when the request has none.

#### `http_request_multi_parts_iter_get_next ()`

``` c
const MultiPart *http_request_multi_parts_iter_get_next (const HttpRequest *http_request);
```

Returns the next part, `NULL` after the last one.

#### `http_request_multi_parts_get_all_filenames ()`

``` c
DoubleList *http_request_multi_parts_get_all_filenames (const HttpRequest *http_request);
```

Returns a new list with the clean filenames. Release it with `http_request_multi_parts_all_filenames_delete ()`.

#### `http_request_multi_parts_get_all_saved_filenames ()`

``` c
DoubleList *http_request_multi_parts_get_all_saved_filenames (const HttpRequest *http_request);
```

Returns a new list with the paths of the saved files. Release it with `http_request_multi_parts_all_filenames_delete ()`.

#### `http_request_multi_parts_all_filenames_delete ()`

``` c
void http_request_multi_parts_all_filenames_delete (DoubleList *all_filenames);
```

Releases one of those lists. The names belong to the parts.

#### `http_request_get_n_files ()`

``` c
unsigned int http_request_get_n_files (const HttpRequest *http_request);
```

Returns how many parts are files. The request must not be `NULL`.

#### `http_request_get_n_values ()`

``` c
unsigned int http_request_get_n_values (const HttpRequest *http_request);
```

Returns how many parts are values. The request must not be `NULL`.

### The files of a request

#### `http_request_multi_part_keep_files ()`

``` c
void http_request_multi_part_keep_files (HttpRequest *http_request);
```

Keeps the files when the request ends. It is only needed with `http_cerver_set_uploads_delete_when_done ()`.

#### `http_request_multi_part_discard_files ()`

``` c
void http_request_multi_part_discard_files (const HttpRequest *http_request);
```

Removes the saved files of the request now. The ones that were moved stay in their new place.

### A part

What they return belongs to the part. The part must not be `NULL`.

#### `http_multi_part_is_file ()`

``` c
bool http_multi_part_is_file (const MultiPart *multi_part);
```

Returns `true` when the part is a file.

#### `http_multi_part_is_value ()`

``` c
bool http_multi_part_is_value (const MultiPart *multi_part);
```

Returns `true` when the part is a value.

#### `http_multi_part_get_type ()`

``` c
MultiPartType http_multi_part_get_type (const MultiPart *multi_part);
```

Returns `MULTI_PART_TYPE_FILE`, `MULTI_PART_TYPE_VALUE`, or `MULTI_PART_TYPE_NONE` when its headers do not say what it is.

#### `http_multi_part_is_not_empty ()`

``` c
bool http_multi_part_is_not_empty (const MultiPart *multi_part);
```

Returns `true` when a file has a name or a filename, or a value has a name or a text.

#### `http_multi_part_get_name ()`

``` c
const String *http_multi_part_get_name (const MultiPart *multi_part);
```

Returns the name of the part, `NULL` when it has none.

#### `http_multi_part_get_value ()`

``` c
const char *http_multi_part_get_value (const MultiPart *multi_part);
```

Returns the value. It is empty when the part is a file.

#### `http_multi_part_get_value_len ()`

``` c
int http_multi_part_get_value_len (const MultiPart *multi_part);
```

Returns the length of the value.

#### `http_multi_part_get_original_filename ()`

``` c
const char *http_multi_part_get_original_filename (const MultiPart *multi_part);
```

Returns the filename as the client sent it. **Do not use it in a path.** Empty when there is none.

#### `http_multi_part_get_original_filename_len ()`

``` c
int http_multi_part_get_original_filename_len (const MultiPart *multi_part);
```

Returns its length.

#### `http_multi_part_get_filename ()`

``` c
const char *http_multi_part_get_filename (const MultiPart *multi_part);
```

Returns the clean filename. A name without any valid character is `file`.

#### `http_multi_part_get_filename_len ()`

``` c
int http_multi_part_get_filename_len (const MultiPart *multi_part);
```

Returns its length.

#### `http_multi_part_get_saved_filename ()`

``` c
const char *http_multi_part_get_saved_filename (const MultiPart *multi_part);
```

Returns the path where the file was saved, empty when it was not. It does not change when the file is moved.

#### `http_multi_part_get_saved_filename_len ()`

``` c
int http_multi_part_get_saved_filename_len (const MultiPart *multi_part);
```

Returns its length.

#### `http_multi_part_get_total_wrote ()`

``` c
u32 http_multi_part_get_total_wrote (const MultiPart *multi_part);
```

Returns the bytes of the saved file, up to 4294967295: for a file of more than 4 GB use the next one.

#### `http_multi_part_get_saved_size ()`

``` c
u64 http_multi_part_get_saved_size (const MultiPart *multi_part);
```

Returns the bytes of the saved file, also when they are more than 4 GB. Since 2.0.1.

#### `http_multi_part_get_n_reads ()`

``` c
u32 http_multi_part_get_n_reads (const MultiPart *multi_part);
```

Returns in how many pieces the file arrived.

#### `http_multi_part_get_error ()`

``` c
int http_multi_part_get_error (const MultiPart *multi_part);
```

Returns the `errno` of a file that could not be saved, 0 for a complete one. A handler always gets 0: a request with a file that fails is answered with a 500.

### Moving a file

#### `http_multi_part_move_file ()`

``` c
unsigned int http_multi_part_move_file (MultiPart *mpart, const char *destination_path);
```

Moves the saved file to a path, or inside it when it is a directory, also between file systems. **A file that already has that path is replaced**, so do not build it with a name of the client. A file is moved only once: the next call returns 1 (since 2.0.1). Returns 0, or 1 on error.

#### `http_multi_part_move_file_generate_destination ()`

``` c
unsigned int http_multi_part_move_file_generate_destination (
	MultiPart *mpart, const char *format, ...
);
```

Works like `http_multi_part_move_file ()` with a path from a `printf ()` format. A path longer than 510 characters is cut.

#### `http_multi_part_get_moved_file ()`

``` c
bool http_multi_part_get_moved_file (const MultiPart *multi_part);
```

Returns `true` when the file was moved.

### In a generator

#### `http_request_get_current_mpart ()`

``` c
const MultiPart *http_request_get_current_mpart (const HttpRequest *http_request);
```

Returns the part whose file is about to be saved.

#### `http_multi_part_set_generated_filename ()`

``` c
void http_multi_part_set_generated_filename (const MultiPart *multi_part, const char *format, ...);
```

Sets the name of a file from a `printf ()` format, up to 510 characters.

#### `http_multi_part_get_generated_filename ()`

``` c
const char *http_multi_part_get_generated_filename (const MultiPart *multi_part);
```

Returns that name, empty when there is none.

#### `http_multi_part_get_generated_filename_len ()`

``` c
int http_multi_part_get_generated_filename_len (const MultiPart *multi_part);
```

Returns its length.

#### `http_request_set_dirname ()`

``` c
void http_request_set_dirname (const HttpRequest *http_request, const char *format, ...);
```

Sets the directory of the files of a request from a `printf ()` format. One that does not fit is not used.

#### `http_request_get_dirname ()`

``` c
const char *http_request_get_dirname (const HttpRequest *http_request);
```

Returns that directory, without the uploads path. Empty when there is none.

#### `http_request_get_dirname_len ()`

``` c
int http_request_get_dirname_len (const HttpRequest *http_request);
```

Returns its length.

### To debug

They write what the client sent to the output: use them only while developing.

#### `http_request_multi_parts_print ()`

``` c
void http_request_multi_parts_print (const HttpRequest *http_request);
```

Prints every part.

#### `http_request_multi_parts_files_print ()`

``` c
void http_request_multi_parts_files_print (const HttpRequest *http_request);
```

Prints only the files.

#### `http_multi_part_print ()`

``` c
void http_multi_part_print (const MultiPart *mpart);
```

Prints a part.

#### `http_multi_part_headers_print ()`

``` c
void http_multi_part_headers_print (const MultiPart *mpart);
```

Logs the headers of a part.

## See also

- [[HttpLimits]]: the limits and the timeouts of a request
- [[HttpAuth]]: who can upload
- [[Requests]]: the other types of body
- [[Files]]: working with the saved files
- [[Examples]]: `web/upload` and `web/multiple`
