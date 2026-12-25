# JSON

`#include <cerver/http/json/json.h>`

Reads, creates, changes and writes json. The functions are the ones of [jansson](https://jansson.readthedocs.io), that cerver includes, so nothing else has to be installed.

## Usage

A route that reads an order and answers its total:

``` c
#include <signal.h>
#include <stdlib.h>
#include <string.h>

#include <cerver/http/http.h>
#include <cerver/http/json/json.h>

#define MAX_BODY_SIZE		(16 * 1024)
#define MAX_QUANTITY		1000
#define MAX_PRICE			1000000

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

static void order_send (
	const HttpReceive *http_receive, const char *product, const int quantity, const double price
) {

	json_t *order = json_pack (
		"{s:s, s:i, s:f}", "product", product, "quantity", quantity, "total", quantity * price
	);

	char *text = order ? json_dumps (order, 0) : NULL;
	if (text) {
		(void) http_response_render_json (http_receive, HTTP_STATUS_OK, text, strlen (text));
		free (text);
	}

	else {
		(void) http_response_send (server_error, http_receive);
	}

	json_decref (order);

}

// POST /orders
static void orders_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const String *body = http_request_get_body (request);

	json_t *json = body ? json_loadb (body->str, body->len, JSON_REJECT_DUPLICATES, NULL) : NULL;

	// they belong to the json
	const char *product = NULL;
	int quantity = 0;
	double price = 0;

	if (
		!json_unpack (json, "{s:s, s:i, s:F}", "product", &product, "quantity", &quantity, "price", &price)
		&& (quantity > 0) && (quantity <= MAX_QUANTITY) && (price >= 0) && (price <= MAX_PRICE)
	) {
		order_send (http_receive, product, quantity, price);
	}

	else {
		(void) http_response_json_error_send (
			http_receive, HTTP_STATUS_BAD_REQUEST, "A product, a quantity and a price are needed"
		);
	}

	json_decref (json);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("orders", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (web_cerver) {
		cerver_set_handler_type (web_cerver, CERVER_HANDLER_TYPE_THREADS);
		cerver_set_reusable_address_flags (web_cerver, true);

		HttpCerver *http_cerver = http_cerver_get (web_cerver);
		http_cerver_set_max_body_size (http_cerver, MAX_BODY_SIZE);

		HttpGroup *root = http_cerver_group_create (http_cerver, "/");
		(void) http_group_post (root, "orders", orders_handler);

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
$ curl -d '{"product": "tea", "quantity": 2, "price": 4.5}' http://127.0.0.1:8080/orders
{"product": "tea", "quantity": 2, "total": 9.0}
$ curl -d '{"product": "tea", "quantity": "2", "price": 4.5}' http://127.0.0.1:8080/orders
{"error": "A product, a quantity and a price are needed"}
```

## Concepts

### Who releases a value

A `json_t` counts its references, and it is released when the last one is gone:

- the functions that create a value give you a reference: release it with `json_decref ()`;
- the ones that get a value from an object or from an array **lend it**: do not release it, and do not use it after its parent;
- the ones that end in `_new` **take your reference**, also when they fail. The others add one of their own, so you keep yours.

<!-- check: top -->
``` c
json_t *user_create (const char *name);

json_t *user_create (const char *name) {

	json_t *user = json_object ();

	// the object takes the string, also when it fails
	if (user && json_object_set_new (user, "name", json_string (name))) {
		json_decref (user);
		user = NULL;
	}

	return user;

}
```

The functions accept a `NULL` value: the ones that add it return an error, so the result of a function that creates can go directly into another one, like in the example. A value with a reference to itself is never released: do not add a parent to its children.

### Types

`json_typeof ()` returns `JSON_OBJECT`, `JSON_ARRAY`, `JSON_STRING`, `JSON_INTEGER`, `JSON_REAL`, `JSON_TRUE`, `JSON_FALSE` or `JSON_NULL`. It does not accept `NULL`; `json_is_object ()`, `json_is_array ()`, `json_is_string ()`, `json_is_integer ()`, `json_is_real ()`, `json_is_number ()`, `json_is_boolean ()`, `json_is_true ()`, `json_is_false ()` and `json_is_null ()` do.

An integer has 64 bits, `json_int_t`. A real is a `double`. A text is UTF-8, and a getter of another type returns 0 or `NULL`.

### Reading json from outside

A document has to be an object or an array, without anything after it. Its errors have the line, the column and a text in a `json_error_t`, and `json_error_code ()` gives their code. The text can have a part of the document.

| Flag of the loads | What it does |
|---|---|
| `JSON_REJECT_DUPLICATES` | A repeated key is an error. **Without it, the last one stays** |
| `JSON_DECODE_ANY` | Accepts a document that is only a text, a number, a bool or a null |
| `JSON_DISABLE_EOF_CHECK` | Ignores what goes after the document |
| `JSON_DECODE_INT_AS_REAL` | The integers are read as reals |
| `JSON_ALLOW_NUL` | Accepts `\u0000` in a text, but not in a key. Then use `json_string_length ()` |

An integer that does not fit in 64 bits is an error, and a text that is not UTF-8 too.

A small document can need a lot of memory: each `[]` or `{}` takes more than its two bytes. So **a parse can use 64 bytes for each byte that it reads**, plus 4096, and a document that needs more fails with `json_error_out_of_memory`. It is a lot for normal data, and it is reached by thousands of empty objects or by arrays inside arrays; change it with `json_set_parser_memory_factor ()`. The nesting has also a limit of 2048.

The size of the body is limited by the cerver, see [[HttpLimits]].

### Writing json

| Flag of the dumps | What it does |
|---|---|
| `JSON_INDENT (n)` | One value in each line, with `n` spaces, up to 31 |
| `JSON_COMPACT` | Without spaces |
| `JSON_SORT_KEYS` | The keys in order. Without it, they go in the order in which they were added |
| `JSON_ENSURE_ASCII` | What is not ASCII goes as `\u` and its code |
| `JSON_ESCAPE_SLASH` | `/` goes as `\/` |
| `JSON_REAL_PRECISION (n)` | The digits of the reals, up to 31. The default is 17, that never loses anything: `0.1` is `0.10000000000000001` |
| `JSON_ENCODE_ANY` | Accepts a value that is not an object or an array |
| `JSON_EMBED` | Without the outer `{}` or `[]` |

Create a text with these functions, and not with `snprintf ()`: they escape the quotes of the values.

### Pack and unpack

`json_pack ()` creates a value with a format, and `json_unpack ()` reads one:

| Format | Pack takes | Unpack takes |
|---|---|---|
| `s` | `const char *` | `const char **`, that belongs to the json |
| `i` | `int` | `int *` |
| `I` | `json_int_t` | `json_int_t *` |
| `b` | `int` | `int *` |
| `f` | `double` | `double *`, only from a real |
| `F` | | `double *`, from a real or an integer |
| `n` | Nothing | Nothing, it checks that it is a null |
| `o` | `json_t *`, takes your reference | `json_t **`, lent |
| `O` | `json_t *`, adds a reference | `json_t **`, with a reference for you |
| `{}` | An object: a key with `s` and then its value | The same |
| `[]` | An array | The same |

In `json_unpack ()`, a `?` after the `s` of a key makes it optional: `"{s?i}"`. An optional key that is missing does not change its variable, so give it a value before. In `json_pack ()`, a value `s?`, `o?` or `O?` that is `NULL` is a null, and with `*`, like `s*`, its key is not added.

The compiler does not check the types: an `int` where a `json_int_t` goes is a wrong value or something worse.

### Threads

The references are counted atomically, so many threads can read the same value at the same time. When one of them changes it, the application needs its own lock.

## Reference

The functions that return an `int` return 0 on success and -1 on error, unless something else is said.

### References and copies

#### `json_incref ()`

``` c
json_t *json_incref (json_t *json);
```

Adds a reference, and returns the same value. `NULL` is ignored.

#### `json_decref ()`

``` c
void json_decref (json_t *json);
```

Removes a reference, and releases the value with the last one. `NULL` is ignored.

#### `json_copy ()`

``` c
struct json_t *json_copy (struct json_t *value);
```

Returns a new value, or `NULL` on error. The copy of an object or an array has **the same values** inside, not copies of them.

#### `json_deep_copy ()`

``` c
struct json_t *json_deep_copy (const struct json_t *value);
```

Returns a copy of a value and of everything inside, or `NULL` on error.

#### `json_equal ()`

``` c
int json_equal (const struct json_t *value1, const struct json_t *value2);
```

Returns 1 when two values are equal, and 0 when they are not or one is `NULL`. An integer is never equal to a real.

### Reading

#### `json_loads ()`

``` c
json_t *json_loads (const char *input, size_t flags, json_error_t *error);
```

Reads a text that ends in `\0`. Returns a new value, or `NULL`; then `error`, if it is not `NULL`, says why.

#### `json_loadb ()`

``` c
json_t *json_loadb (const char *buffer, size_t buffer_length, size_t flags, json_error_t *error);
```

Reads a text with its length. It is the one for the body of a request.

#### `json_load_file ()`

``` c
json_t *json_load_file (const char *path, size_t flags, json_error_t *error);
```

Reads a file by its name.

#### `json_loadf ()`

``` c
json_t *json_loadf (FILE *input, size_t flags, json_error_t *error);
```

Reads an open file.

#### `json_loadfd ()`

``` c
json_t *json_loadfd (int input, size_t flags, json_error_t *error);
```

Reads a file descriptor, one byte at a time.

#### `json_load_callback ()`

``` c
json_t *json_load_callback (
	json_load_callback_t callback, void *data, size_t flags, json_error_t *error
);
```

Reads what a function gives: it writes in the buffer and returns how many bytes, 0 at the end, or `(size_t) -1` on error.

#### `json_error_code ()`

``` c
enum json_error_code json_error_code (const json_error_t *error);
```

Returns the code of an error, like `json_error_invalid_syntax`.

#### `json_set_parser_memory_factor ()`

``` c
void json_set_parser_memory_factor (size_t factor);
```

Sets how many bytes a parse can use for each byte that it reads, for the whole process. The default is 64, and 0 has no limit.

### Writing

#### `json_dumps ()`

``` c
char *json_dumps (const json_t *json, size_t flags);
```

Returns a new text, released with `free ()`, or `NULL` on error.

#### `json_dumpb ()`

``` c
size_t json_dumpb (const json_t *json, char *buffer, size_t size, size_t flags);
```

Writes in a buffer, **without a `\0` at the end**. Returns the bytes that the whole text needs, that can be more than its size, or 0 on error.

#### `json_dump_file ()`

``` c
int json_dump_file (const json_t *json, const char *path, size_t flags);
```

Writes a file by its name, and replaces it.

#### `json_dumpf ()`

``` c
int json_dumpf (const json_t *json, FILE *output, size_t flags);
```

Writes in an open file.

#### `json_dumpfd ()`

``` c
int json_dumpfd (const json_t *json, int output, size_t flags);
```

Writes in a file descriptor.

#### `json_dump_callback ()`

``` c
int json_dump_callback (const json_t *json, json_dump_callback_t callback, void *data, size_t flags);
```

Gives the text to a function, by parts. The function returns 0, or -1 to stop.

#### `json_print ()`

``` c
void json_print (json_t *root);
```

Prints a value and its types. It is for debugging.

### Pack and unpack

#### `json_pack ()`

``` c
json_t *json_pack (const char *format, ...);
```

Creates a value with a format. Returns `NULL` on error, also with a `NULL` text.

#### `json_pack_ex ()`

``` c
json_t *json_pack_ex (json_error_t *error, size_t flags, const char *format, ...);
```

Like the previous one, with an error and flags. There are no flags: use 0.

#### `json_vpack_ex ()`

``` c
json_t *json_vpack_ex (json_error_t *error, size_t flags, const char *format, va_list arguments);
```

Like the previous one, with a `va_list`.

#### `json_unpack ()`

``` c
int json_unpack (json_t *root, const char *format, ...);
```

Reads a value with a format. When it returns -1, some variables can have been changed.

#### `json_unpack_ex ()`

``` c
int json_unpack_ex (json_t *root, json_error_t *error, size_t flags, const char *format, ...);
```

Like the previous one, with an error and flags. `JSON_STRICT` fails when there is something that the format does not name, and `JSON_VALIDATE_ONLY` only checks, without variables.

#### `json_vunpack_ex ()`

``` c
int json_vunpack_ex (
	json_t *root, json_error_t *error, size_t flags,
	const char *format, va_list arguments
);
```

Like the previous one, with a `va_list`.

### Creating values

They return a new value, or `NULL` on error.

#### `json_object ()`

``` c
json_t *json_object (void);
```

Creates an empty object.

#### `json_array ()`

``` c
json_t *json_array (void);
```

Creates an empty array.

#### `json_string ()`

``` c
json_t *json_string (const char *value);
```

Creates a text, that is copied. `NULL` or something that is not UTF-8 is an error.

#### `json_stringn ()`

``` c
json_t *json_stringn (const char *value, size_t length);
```

Creates a text with its length.

#### `json_string_nocheck ()`

``` c
json_t *json_string_nocheck (const char *value);
```

Creates a text without checking that it is UTF-8. Use it only when it was checked before.

#### `json_stringn_nocheck ()`

``` c
json_t *json_stringn_nocheck (const char *value, size_t length);
```

Creates a text with its length without checking it.

#### `json_sprintf ()`

``` c
struct json_t *json_sprintf (const char *format, ...);
```

Creates a text with the format of `printf ()`.

#### `json_vsprintf ()`

``` c
struct json_t *json_vsprintf (const char *format, va_list arguments);
```

Creates a text with the format of `printf ()` and a `va_list`.

#### `json_integer ()`

``` c
json_t *json_integer (json_int_t value);
```

Creates an integer.

#### `json_real ()`

``` c
json_t *json_real (double value);
```

Creates a real. Infinity and NaN are errors.

#### `json_true ()`

``` c
json_t *json_true (void);
```

Returns the true. It does not need to be released.

#### `json_false ()`

``` c
json_t *json_false (void);
```

Returns the false. It does not need to be released. `json_boolean (value)` gives one of the two.

#### `json_null ()`

``` c
json_t *json_null (void);
```

Returns the null. It does not need to be released.

### Getting and setting values

#### `json_string_value ()`

``` c
const char *json_string_value (const json_t *string);
```

Returns the text, that belongs to the value, or `NULL`.

#### `json_string_length ()`

``` c
size_t json_string_length (const json_t *string);
```

Returns the bytes of the text, or 0.

#### `json_integer_value ()`

``` c
json_int_t json_integer_value (const json_t *integer);
```

Returns the integer, or 0. A real gives 0 too.

#### `json_real_value ()`

``` c
double json_real_value (const json_t *real);
```

Returns the real, or 0. An integer gives 0 too.

#### `json_number_value ()`

``` c
double json_number_value (const json_t *json);
```

Returns an integer or a real as a `double`, or 0.

#### `json_string_set ()`

``` c
int json_string_set (json_t *string, const char *value);
```

Changes the text of a string.

#### `json_string_setn ()`

``` c
int json_string_setn (json_t *string, const char *value, size_t length);
```

Changes the text of a string, with its length.

#### `json_string_set_nocheck ()`

``` c
int json_string_set_nocheck (json_t *string, const char *value);
```

Changes the text of a string without checking that it is UTF-8.

#### `json_string_setn_nocheck ()`

``` c
int json_string_setn_nocheck (json_t *string, const char *value, size_t length);
```

Changes the text of a string, with its length, without checking it.

#### `json_integer_set ()`

``` c
int json_integer_set (json_t *integer, json_int_t value);
```

Changes an integer.

#### `json_real_set ()`

``` c
int json_real_set (json_t *real, double value);
```

Changes a real. Infinity and NaN are errors.

### Objects

#### `json_object_get ()`

``` c
json_t *json_object_get (const json_t *object, const char *key);
```

Returns the value of a key, lent, or `NULL`.

#### `json_object_size ()`

``` c
size_t json_object_size (const json_t *object);
```

Returns how many keys an object has, or 0.

#### `json_object_set ()`

``` c
int json_object_set (json_t *object, const char *key, json_t *value);
```

Sets the value of a key, and adds a reference to it. A value that was there is replaced.

#### `json_object_set_new ()`

``` c
int json_object_set_new (json_t *object, const char *key, json_t *value);
```

Sets the value of a key, and takes your reference.

#### `json_object_set_nocheck ()`

``` c
int json_object_set_nocheck (json_t *object, const char *key, json_t *value);
```

Like `json_object_set ()`, without checking that the key is UTF-8.

#### `json_object_set_new_nocheck ()`

``` c
int json_object_set_new_nocheck (json_t *object, const char *key, json_t *value);
```

Like `json_object_set_new ()`, without checking that the key is UTF-8.

#### `json_object_del ()`

``` c
int json_object_del (json_t *object, const char *key);
```

Removes a key. Returns -1 when it was not there.

#### `json_object_clear ()`

``` c
int json_object_clear (json_t *object);
```

Removes all the keys.

#### `json_object_update ()`

``` c
int json_object_update (json_t *object, json_t *other);
```

Copies all the keys of another object, and replaces the ones that are in both.

#### `json_object_update_existing ()`

``` c
int json_object_update_existing (json_t *object, json_t *other);
```

Copies only the keys that are already in the object.

#### `json_object_update_missing ()`

``` c
int json_object_update_missing (json_t *object, json_t *other);
```

Copies only the keys that are not in the object.

#### `json_object_update_recursive ()`

``` c
int json_object_update_recursive (json_t *object, json_t *other);
```

Like `json_object_update ()`, but an object that is in both is also updated and not replaced.

#### `json_object_update_new ()`

``` c
int json_object_update_new (json_t *object, json_t *other);
```

Like `json_object_update ()`, and releases your reference to the other object.

#### `json_object_update_existing_new ()`

``` c
int json_object_update_existing_new (json_t *object, json_t *other);
```

Like `json_object_update_existing ()`, and releases your reference to the other object.

#### `json_object_update_missing_new ()`

``` c
int json_object_update_missing_new (json_t *object, json_t *other);
```

Like `json_object_update_missing ()`, and releases your reference to the other object.

#### `json_object_seed ()`

``` c
void json_object_seed (size_t seed);
```

Sets the seed of the hash of the keys, once and before the first object. Without it the seed is random, that is what protects from keys that were chosen to collide. There is no need to call it.

### Iterating an object

`json_object_foreach (object, key, value)` does it, in the order in which the keys were added. To remove keys while iterating use `json_object_foreach_safe (object, n, key, value)`, with a `void *n`.

<!-- check: top -->
``` c
static void print_texts (json_t *object) {

	const char *key = NULL;
	json_t *value = NULL;
	json_object_foreach (object, key, value) {
		if (json_is_string (value)) (void) printf ("%s: %s\n", key, json_string_value (value));
	}

}

void print_all (json_t *array);

void print_all (json_t *array) {

	size_t i = 0;
	json_t *value = NULL;
	json_array_foreach (array, i, value) {
		print_texts (value);
	}

}
```

#### `json_object_iter ()`

``` c
void *json_object_iter (json_t *object);
```

Returns an iterator at the first key, or `NULL` for an empty object.

#### `json_object_iter_at ()`

``` c
void *json_object_iter_at (json_t *object, const char *key);
```

Returns an iterator at a key, or `NULL`.

#### `json_object_iter_next ()`

``` c
void *json_object_iter_next (json_t *object, void *iter);
```

Returns the iterator of the next key, or `NULL` at the end.

#### `json_object_iter_key ()`

``` c
const char *json_object_iter_key (void *iter);
```

Returns the key of an iterator.

#### `json_object_iter_value ()`

``` c
json_t *json_object_iter_value (void *iter);
```

Returns the value of an iterator, lent.

#### `json_object_iter_set ()`

``` c
int json_object_iter_set (json_t *object, void *iter, json_t *value);
```

Changes the value of an iterator, and adds a reference to it.

#### `json_object_iter_set_new ()`

``` c
int json_object_iter_set_new (json_t *object, void *iter, json_t *value);
```

Changes the value of an iterator, and takes your reference.

#### `json_object_key_to_iter ()`

``` c
void *json_object_key_to_iter (const char *key);
```

Returns the iterator of a key that `json_object_iter_key ()` returned. It does not accept another text.

### Arrays

`json_array_foreach (array, index, value)` iterates one.

#### `json_array_size ()`

``` c
size_t json_array_size (const json_t *array);
```

Returns how many values an array has, or 0.

#### `json_array_get ()`

``` c
json_t *json_array_get (const json_t *array, size_t index);
```

Returns the value of a position, lent, or `NULL`.

#### `json_array_append ()`

``` c
int json_array_append (json_t *array, json_t *value);
```

Adds a value at the end, and adds a reference to it.

#### `json_array_append_new ()`

``` c
int json_array_append_new (json_t *array, json_t *value);
```

Adds a value at the end, and takes your reference.

#### `json_array_insert ()`

``` c
int json_array_insert (json_t *array, size_t index, json_t *value);
```

Adds a value in a position, moves the ones after it, and adds a reference to it.

#### `json_array_insert_new ()`

``` c
int json_array_insert_new (json_t *array, size_t index, json_t *value);
```

Adds a value in a position, moves the ones after it, and takes your reference.

#### `json_array_set ()`

``` c
int json_array_set (json_t *array, size_t index, json_t *value);
```

Replaces the value of a position that exists, and adds a reference to the new one.

#### `json_array_set_new ()`

``` c
int json_array_set_new (json_t *array, size_t index, json_t *value);
```

Replaces the value of a position that exists, and takes your reference.

#### `json_array_remove ()`

``` c
int json_array_remove (json_t *array, size_t index);
```

Removes the value of a position, and moves the ones after it.

#### `json_array_clear ()`

``` c
int json_array_clear (json_t *array);
```

Removes all the values.

#### `json_array_extend ()`

``` c
int json_array_extend (json_t *array, json_t *other);
```

Adds all the values of another array at the end.

## See also

- [[Requests]]: the body of a request
- [[Responses]]: answering with json
- [[JWT]]: the claims of a token are json
- [jansson](https://jansson.readthedocs.io): the documentation of the original library
