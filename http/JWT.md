# JWT

`#include <cerver/http/jwt/jwt.h>`, `#include <cerver/http/jwt/key.h>` and `#include <cerver/http/jwt/alg.h>`

Creates, signs, decodes and verifies tokens (RFC 7519) without a cerver. A web cerver already does it for its routes: start with [[HttpAuth]], and use this page for a token with arrays or objects, or for a client.

## Usage

Sign a token with a private key, and verify it with the public one:

``` c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#include <cerver/files/files.h>

#include <cerver/http/json/json.h>
#include <cerver/http/jwt/jwt.h>
#include <cerver/http/jwt/key.h>

#define TOKEN_ISSUER		"https://auth.example.com"
#define TOKEN_AUDIENCE		"example-api"
#define TOKEN_SECONDS		900

// the keys come from the files of the environment
static JwtKey *key_load (const char *variable, const JwtKeyType type) {

	JwtKey *key = NULL;
	JwtKeyError error = JWT_KEY_ERROR_EMPTY;

	const char *filename = getenv (variable);
	size_t length = 0;
	char *material = filename ? file_read (filename, &length) : NULL;
	if (material) {
		key = jwt_key_create (
			JWT_ALG_RS256, type, (const unsigned char *) material, length, &error
		);

		free (material);
	}

	if (key) error = jwt_key_check_strength (key);

	if (error != JWT_KEY_ERROR_NONE) {
		(void) fprintf (stderr, "%s: %s\n", variable, jwt_key_error_to_string (error));
		jwt_key_delete (key);
		key = NULL;
	}

	return key;

}

// returns a new token, released with jwt_free_str ()
static char *token_create (const JwtKey *key) {

	char *token = NULL;

	jwt_t *jwt = NULL;
	if (!jwt_new (&jwt)) {
		const time_t now = time (NULL);

		if (
			!jwt_add_grant (jwt, "iss", TOKEN_ISSUER)
			&& !jwt_add_grant (jwt, "aud", TOKEN_AUDIENCE)
			&& !jwt_add_grant_int (jwt, "iat", (long) now)
			&& !jwt_add_grant_int (jwt, "exp", (long) now + TOKEN_SECONDS)
			&& !jwt_add_grants_json (jwt, "{\"scopes\": [\"read\", \"write\"]}")
		) {
			token = jwt_encode_with_key (jwt, key);
		}

		jwt_free (jwt);
	}

	return token;

}

// returns true when the token is valid
static bool token_verify (const JwtKey *key, const char *token) {

	bool valid = false;

	jwt_t *jwt = NULL;
	if (!jwt_decode_with_key (&jwt, token, strlen (token), key)) {
		jwt_valid_t *rules = NULL;
		if (!jwt_valid_new (&rules, JWT_ALG_RS256)) {
			valid = !jwt_valid_set_now (rules, time (NULL))
				&& !jwt_valid_add_grant (rules, "iss", TOKEN_ISSUER)
				&& !jwt_valid_add_grant (rules, "aud", TOKEN_AUDIENCE)
				&& (jwt_validate (jwt, rules) == JWT_VALIDATION_SUCCESS)
				// a token without "exp" never expires
				&& (jwt_get_grant_int (jwt, "exp") > 0);

			jwt_valid_free (rules);
		}

		jwt_free (jwt);
	}

	return valid;

}

int main (void) {

	int retval = 1;

	JwtKey *private_key = key_load ("JWT_PRIVATE_KEY", JWT_KEY_TYPE_PRIVATE);
	JwtKey *public_key = key_load ("JWT_PUBLIC_KEY", JWT_KEY_TYPE_PUBLIC);

	char *token = (private_key && public_key) ? token_create (private_key) : NULL;
	if (token) {
		const bool valid = token_verify (public_key, token);

		// the last byte before the signature
		*(strrchr (token, '.') - 1) ^= 1;
		const bool changed = token_verify (public_key, token);

		(void) printf ("valid: %d, after a change: %d\n", valid, changed);
		retval = (valid && !changed) ? 0 : 1;

		jwt_free_str (token);
	}

	jwt_key_delete (private_key);
	jwt_key_delete (public_key);

	return retval;

}
```

With a pair of keys, created like in [[HttpAuth]]:

``` bash
$ JWT_PRIVATE_KEY=private.pem JWT_PUBLIC_KEY=public.pem ./tokens
valid: 1, after a change: 0
```

## Concepts

### Always verify with a key of one algorithm

A `JwtKey` belongs to one algorithm. `jwt_decode_with_key ()` only accepts a token whose header names that algorithm, so neither `none` nor another one is accepted. **It is the function to verify a token.**

`jwt_decode ()` takes the algorithm **from the token**, and with a `NULL` key it does not verify anything. Do not use it for a token that comes from outside.

### A decoded token is not a valid one yet

Decoding checks the signature. The claims are checked with a `jwt_valid_t`:

| Rule | It fails with |
|---|---|
| The algorithm of `jwt_valid_new ()` | `JWT_VALIDATION_ALG_MISMATCH` |
| `exp`, with the time of `jwt_valid_set_now ()` | `JWT_VALIDATION_EXPIRED` |
| `nbf`, with the same time | `JWT_VALIDATION_TOO_NEW` |
| A claim that is required is missing | `JWT_VALIDATION_GRANT_MISSING` |
| A claim that is required has another value | `JWT_VALIDATION_GRANT_MISMATCH` |
| `iss`, `sub` or `aud` is in the header with another value (`iss` and `sub`, only when both are texts) | `JWT_VALIDATION_ISS_MISMATCH`, `JWT_VALIDATION_SUB_MISMATCH`, `JWT_VALIDATION_AUD_MISMATCH` |

`jwt_validate ()` returns 0, or all the ones that failed joined with `|`.

A required claim is compared with the whole value. **An `aud` that is an array never matches a required text**, also when the array has it: `jwt_validate ()` returns `JWT_VALIDATION_GRANT_MISMATCH`. The routes of [[HttpAuth]] do accept that array. For such a token, read the claim with `jwt_get_grants_json ()` and look for your value.

**Without `jwt_valid_set_now ()` the times are not checked, and a token without `exp` is not an error**: check that it has one, like the example. The cerver of [[HttpAuth]] does it with a setting.

### Grants and headers

The grants are the claims of the token, and the headers are what goes before them. Each one is a text, an integer or a bool; an array or an object goes in and out as json. The functions that add one fail when it already exists, and the ones that add json replace it.

The getters of a text return `NULL` when the claim is missing or has another type. The ones of an integer or a bool return **-1 when it is missing** and 0 when it has another type, so compare a bool with 1:

<!-- check: top -->
``` c
bool is_admin (jwt_t *jwt);

// true only when the claim is there and it is true
bool is_admin (jwt_t *jwt) {

	return jwt_get_grant_bool (jwt, "admin") == 1;

}
```

After a getter of a text, an integer or a bool, `errno` is `ENOENT` when the claim is missing, and 0 when it has another type.

### Keys

`jwt_key_create ()` checks that the key is of the algorithm, and `jwt_key_check_strength ()` that it is not weak: call both. A secret of HS needs at least the bytes of its hash, 32 for HS256, and RSA needs 2048 bits.

A key can be used by many threads at the same time. A `jwt_t` can not.

`jwt_set_alg ()` with `jwt_encode_str ()` signs with the bytes of a key, without a `JwtKey`. With `JWT_ALG_NONE`, the default of a new token, the token has **no signature**.

## Reference

The functions that return an `int` return 0 on success and an `errno` value on error, unless something else is said.

### Tokens

#### `jwt_new ()`

``` c
int jwt_new (jwt_t **jwt);
```

Creates an empty token, released with `jwt_free ()`.

#### `jwt_free ()`

``` c
void jwt_free (jwt_t *jwt);
```

Releases a token. Its key is cleared before. `NULL` is ignored.

#### `jwt_dup ()`

``` c
jwt_t *jwt_dup (jwt_t *jwt);
```

Returns a copy of a token, or `NULL` on error.

#### `jwt_decode_with_key ()`

``` c
int jwt_decode_with_key (
	jwt_t **jwt, const char *token, const size_t token_length,
	const JwtKey *key
);
```

Decodes a token and verifies it with a key. Its header must name the algorithm of the key. Returns 0 and sets `jwt`, or `EINVAL` for a token that is not valid, or `ENOMEM`.

#### `jwt_decode ()`

``` c
int jwt_decode (jwt_t **jwt, const char *token, const unsigned char *key, size_t key_length);
```

Decodes a token with the algorithm of its header, and verifies it only when there is a key. Use `jwt_decode_with_key ()`.

#### `jwt_encode_with_key ()`

``` c
char *jwt_encode_with_key (jwt_t *jwt, const JwtKey *key);
```

Signs a token with a key, and its algorithm becomes the one of the key. Returns the text, released with `jwt_free_str ()`, or `NULL` on error.

#### `jwt_encode_str ()`

``` c
char *jwt_encode_str (jwt_t *jwt);
```

Returns the text of a token, signed with the key of `jwt_set_alg ()` and released with `jwt_free_str ()`. Returns `NULL` on error.

#### `jwt_encode_fp ()`

``` c
int jwt_encode_fp (jwt_t *jwt, FILE *fp);
```

Writes the text of a token in a file.

#### `jwt_free_str ()`

``` c
void jwt_free_str (char *str);
```

Releases a text that these functions returned.

#### `jwt_dump_str ()`

``` c
char *jwt_dump_str (jwt_t *jwt, int pretty);
```

Returns the header and the claims of a token as readable text, without a signature, released with `jwt_free_str ()`. With `pretty` it has lines and spaces. It is for debugging.

#### `jwt_dump_fp ()`

``` c
int jwt_dump_fp (jwt_t *jwt, FILE *fp, int pretty);
```

Writes the same text in a file.

### Grants

#### `jwt_add_grant ()`

``` c
int jwt_add_grant (jwt_t *jwt, const char *grant, const char *value);
```

Adds a text. Returns `EEXIST` when the claim already exists.

#### `jwt_add_grant_int ()`

``` c
int jwt_add_grant_int (jwt_t *jwt, const char *grant, long value);
```

Adds an integer. Returns `EEXIST` when the claim already exists.

#### `jwt_add_grant_bool ()`

``` c
int jwt_add_grant_bool (jwt_t *jwt, const char *grant, int value);
```

Adds a bool. Returns `EEXIST` when the claim already exists.

#### `jwt_add_grants_json ()`

``` c
int jwt_add_grants_json (jwt_t *jwt, const char *json);
```

Adds all the claims of a json object, and replaces the ones that already exist.

#### `jwt_get_grant ()`

``` c
const char *jwt_get_grant (jwt_t *jwt, const char *grant);
```

Returns a text, that belongs to the token, or `NULL`.

#### `jwt_get_grant_int ()`

``` c
long jwt_get_grant_int (jwt_t *jwt, const char *grant);
```

Returns an integer, 0 when it has another type, or **-1 when it is missing**.

#### `jwt_get_grant_bool ()`

``` c
int jwt_get_grant_bool (jwt_t *jwt, const char *grant);
```

Returns 1 or 0, or **-1 when it is missing**: compare it with 1.

#### `jwt_get_grants_json ()`

``` c
char *jwt_get_grants_json (jwt_t *jwt, const char *grant);
```

Returns a claim of any type as json, or all of them with a `NULL` name. It is released with `jwt_free_str ()`.

#### `jwt_del_grants ()`

``` c
int jwt_del_grants (jwt_t *jwt, const char *grant);
```

Removes a claim, or all of them with a `NULL` name. A claim that does not exist is not an error.

### Headers

#### `jwt_add_header ()`

``` c
int jwt_add_header (jwt_t *jwt, const char *header, const char *value);
```

Adds a text. Returns `EEXIST` when the header already exists.

#### `jwt_add_header_int ()`

``` c
int jwt_add_header_int (jwt_t *jwt, const char *header, long value);
```

Adds an integer. Returns `EEXIST` when the header already exists.

#### `jwt_add_header_bool ()`

``` c
int jwt_add_header_bool (jwt_t *jwt, const char *header, int value);
```

Adds a bool. Returns `EEXIST` when the header already exists.

#### `jwt_add_headers_json ()`

``` c
int jwt_add_headers_json (jwt_t *jwt, const char *json);
```

Adds all the headers of a json object, and replaces the ones that already exist.

#### `jwt_get_header ()`

``` c
const char *jwt_get_header (jwt_t *jwt, const char *header);
```

Returns a text, that belongs to the token, or `NULL`.

#### `jwt_get_header_int ()`

``` c
long jwt_get_header_int (jwt_t *jwt, const char *header);
```

Returns an integer, 0 when it has another type, or **-1 when it is missing**.

#### `jwt_get_header_bool ()`

``` c
int jwt_get_header_bool (jwt_t *jwt, const char *header);
```

Returns 1 or 0, or **-1 when it is missing**: compare it with 1.

#### `jwt_get_headers_json ()`

``` c
char *jwt_get_headers_json (jwt_t *jwt, const char *header);
```

Returns a header of any type as json, or all of them with a `NULL` name. It is released with `jwt_free_str ()`.

#### `jwt_del_headers ()`

``` c
int jwt_del_headers (jwt_t *jwt, const char *header);
```

Removes a header, or all of them with a `NULL` name. A header that does not exist is not an error.

### Algorithms

#### `jwt_set_alg ()`

``` c
int jwt_set_alg (jwt_t *jwt, jwt_alg_t alg, const unsigned char *key, size_t length);
```

Sets the algorithm and the bytes of the key that `jwt_encode_str ()` uses. The key is copied. `JWT_ALG_NONE` goes without a key, and the others need one.

#### `jwt_get_alg ()`

``` c
jwt_alg_t jwt_get_alg (jwt_t *jwt);
```

Returns the algorithm of a token.

#### `jwt_alg_str ()`

``` c
const char *jwt_alg_str (const jwt_alg_t alg);
```

Returns the name of an algorithm, like `"RS256"`, or `"Invalid"` for a value that is not one.

#### `jwt_str_alg ()`

``` c
jwt_alg_t jwt_str_alg (const char *alg);
```

Returns the algorithm of a name, or `JWT_ALG_INVAL`. The names have to be exact: `"rs256"` is not one.

### Keys

#### `jwt_key_create ()`

``` c
JwtKey *jwt_key_create (
	const jwt_alg_t alg, const JwtKeyType type,
	const unsigned char *material, const size_t material_length,
	JwtKeyError *error
);
```

Creates a key from a secret or from a PEM, that is copied. Returns `NULL` when it is not for the algorithm, and `error`, if it is not `NULL`, says why.

#### `jwt_key_check_strength ()`

``` c
JwtKeyError jwt_key_check_strength (const JwtKey *key);
```

Returns `JWT_KEY_ERROR_NONE` for a key that can be used, or why it is weak.

#### `jwt_key_delete ()`

``` c
void jwt_key_delete (JwtKey *key);
```

Clears the secret and releases the key. `NULL` is ignored.

#### `jwt_key_error_to_string ()`

``` c
const char *jwt_key_error_to_string (const JwtKeyError error);
```

Returns a sentence that describes an error, or `NULL` for a value that is not one.

#### `jwt_key_type_to_string ()`

``` c
const char *jwt_key_type_to_string (const JwtKeyType type);
```

Returns `"Private"` or `"Public"`, or `NULL` for a value that is not a type.

### Validation

#### `jwt_valid_new ()`

``` c
int jwt_valid_new (jwt_valid_t **jwt_valid, jwt_alg_t alg);
```

Creates the rules, with the algorithm that the token must have. They are released with `jwt_valid_free ()`.

#### `jwt_valid_free ()`

``` c
void jwt_valid_free (jwt_valid_t *jwt_valid);
```

Releases the rules. `NULL` is ignored.

#### `jwt_validate ()`

``` c
unsigned int jwt_validate (jwt_t *jwt, jwt_valid_t *jwt_valid);
```

Checks a token with the rules. Returns 0 when it is valid, or the errors joined with `|`.

#### `jwt_valid_get_status ()`

``` c
unsigned int jwt_valid_get_status (jwt_valid_t *jwt_valid);
```

Returns the result of the last validation.

#### `jwt_error_str ()`

``` c
const char *jwt_error_str (const jwt_error_t error);
```

Returns the description of one error, or `NULL` for a value that is not one.

#### `jwt_valid_set_now ()`

``` c
int jwt_valid_set_now (jwt_valid_t *jwt_valid, const time_t now);
```

Sets the time that `exp` and `nbf` are compared with. The default is 0, that does not check them.

#### `jwt_valid_set_headers ()`

``` c
int jwt_valid_set_headers (jwt_valid_t *jwt_valid, int headers);
```

It is kept for compatibility, and there is no need to call it: the claims that are repeated in the header are always compared.

#### `jwt_valid_add_grant ()`

``` c
int jwt_valid_add_grant (jwt_valid_t *jwt_valid, const char *grant, const char *value);
```

Adds a text that the token must have.

#### `jwt_valid_add_grant_int ()`

``` c
int jwt_valid_add_grant_int (jwt_valid_t *jwt_valid, const char *grant, long value);
```

Adds an integer that the token must have.

#### `jwt_valid_add_grant_bool ()`

``` c
int jwt_valid_add_grant_bool (jwt_valid_t *jwt_valid, const char *grant, int value);
```

Adds a bool that the token must have.

#### `jwt_valid_add_grants_json ()`

``` c
int jwt_valid_add_grants_json (jwt_valid_t *jwt_valid, const char *json);
```

Adds all the claims of a json object, that the token must have.

#### `jwt_valid_get_grant ()`

``` c
const char *jwt_valid_get_grant (jwt_valid_t *jwt_valid, const char *grant);
```

Returns a text that is required, or `NULL`.

#### `jwt_valid_get_grant_int ()`

``` c
long jwt_valid_get_grant_int (jwt_valid_t *jwt_valid, const char *grant);
```

Returns an integer that is required, or -1 when it is missing.

#### `jwt_valid_get_grant_bool ()`

``` c
int jwt_valid_get_grant_bool (jwt_valid_t *jwt_valid, const char *grant);
```

Returns a bool that is required, or -1 when it is missing.

#### `jwt_valid_get_grants_json ()`

``` c
char *jwt_valid_get_grants_json (jwt_valid_t *jwt_valid, const char *grant);
```

Returns a claim that is required as json, or all of them with a `NULL` name. It is released with `jwt_free_str ()`.

#### `jwt_valid_del_grants ()`

``` c
int jwt_valid_del_grants (jwt_valid_t *jwt, const char *grant);
```

Removes a claim that is required, or all of them with a `NULL` name.

## See also

- [[HttpAuth]]: the tokens of the routes of a cerver
- [[JSON]]: the values of a claim
- [[Files]]: reading the file of a key
