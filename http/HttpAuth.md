# HttpAuth

`#include <cerver/http/http.h>`. This page describes `cerver/http/security/auth.h` and the authentication of the routes in `cerver/http/routes/tree.h` and `cerver/http/routes/route.h`.

A route can ask for authentication before its handler runs: a signed token in the `Authorization` header, or a function of the application. cerver also creates and signs the tokens.

## Usage

An API that gives a token to who has the API key, and a route that needs the token:

``` c
#include <signal.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#include <openssl/crypto.h>

#include <cerver/http/http.h>

#define TOKEN_ISSUER		"https://auth.example.com"
#define TOKEN_AUDIENCE		"example-api"
#define TOKEN_SECONDS		900

static Cerver *web_cerver = NULL;
static const char *api_key = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// returns 0 when the request has the API key
static unsigned int api_key_authenticate (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) http_receive;

	const char *key = http_request_get_custom_header (request, "X-Api-Key");
	const size_t length = strlen (api_key);

	return (
		key && (strlen (key) == length) && !CRYPTO_memcmp (key, api_key, length)
	) ? 0 : 1;

}

// POST /tokens
static void tokens_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	HttpCerver *http_cerver = http_cerver_get (web_cerver);
	const int64_t now = (int64_t) time (NULL);

	HttpJwt *token = http_cerver_auth_jwt_new ();
	if (token) {
		http_cerver_auth_jwt_add_value (token, "iss", TOKEN_ISSUER);
		http_cerver_auth_jwt_add_value (token, "aud", TOKEN_AUDIENCE);
		http_cerver_auth_jwt_add_value (token, "sub", "reports");
		http_cerver_auth_jwt_add_value_int (token, "iat", now);
		http_cerver_auth_jwt_add_value_int (token, "exp", now + TOKEN_SECONDS);
	}

	if (token && !http_cerver_auth_generate_bearer_jwt_json (http_cerver, token)) {
		(void) http_response_render_json (
			http_receive, HTTP_STATUS_OK,
			http_jwt_get_json (token), http_jwt_get_json_len (token)
		);
	}

	else {
		(void) http_response_send (server_error, http_receive);
	}

	http_cerver_auth_jwt_delete (token);

}

// GET /me
static void me_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	const char *claims = (const char *) http_request_get_decoded_data (request);
	if (claims) {
		(void) http_response_render_json (
			http_receive, HTTP_STATUS_OK, claims, strlen (claims)
		);
	}

	else {
		(void) http_response_send (server_error, http_receive);
	}

}

static void configure (HttpCerver *http_cerver) {

	(void) http_cerver_auth_set_jwt_algorithm (http_cerver, JWT_ALG_RS256);
	http_cerver_auth_set_jwt_priv_key_filename (http_cerver, getenv ("JWT_PRIVATE_KEY"));
	http_cerver_auth_set_jwt_pub_key_filename (http_cerver, getenv ("JWT_PUBLIC_KEY"));

	http_cerver_auth_set_jwt_require_expiration (http_cerver, true);
	http_cerver_auth_set_jwt_issuer (http_cerver, TOKEN_ISSUER);
	http_cerver_auth_set_jwt_audience (http_cerver, TOKEN_AUDIENCE);

	HttpGroup *root = http_cerver_group_create (http_cerver, "/");

	HttpEndpoint *tokens = http_group_post (root, "tokens", tokens_handler);
	http_endpoint_set_auth (tokens, HTTP_ROUTE_AUTH_TYPE_CUSTOM);
	http_endpoint_set_authentication_handler (tokens, api_key_authenticate);

	HttpEndpoint *me = http_group_get (root, "me", me_handler);
	http_endpoint_set_auth (me, HTTP_ROUTE_AUTH_TYPE_BEARER);
	http_endpoint_set_decode_data_into_json (me);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	api_key = getenv ("API_KEY");
	if (!api_key || !*api_key || !getenv ("JWT_PRIVATE_KEY") || !getenv ("JWT_PUBLIC_KEY")) {
		return retval;
	}

	cerver_init ();

	web_cerver = cerver_create_web ("auth", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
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

The program links with `-lcrypto` too, for `CRYPTO_memcmp ()`. The keys and the API key are outside of the code:

``` bash
$ openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
$ openssl pkey -in private.pem -pubout -out public.pem
$ export JWT_PRIVATE_KEY=private.pem JWT_PUBLIC_KEY=public.pem API_KEY=$(openssl rand -hex 32)
```

A request without a token is rejected, and the bearer of the first answer opens the route:

``` bash
$ curl http://127.0.0.1:8080/me
{"error": "Failed to authenticate!"}
$ curl -X POST -H "X-Api-Key: $API_KEY" http://127.0.0.1:8080/tokens
{"token": "Bearer eyJ..."}
$ curl -H "Authorization: Bearer eyJ..." http://127.0.0.1:8080/me
{"aud": "example-api", "exp": ..., "iat": ..., "iss": "https://auth.example.com", "sub": "reports"}
```

## Concepts

### The types

| Type | The request is accepted when |
|---|---|
| `HTTP_ROUTE_AUTH_TYPE_NONE` | Always; the default |
| `HTTP_ROUTE_AUTH_TYPE_BEARER` | Its `Authorization` header is `Bearer <token>` and the token is valid |
| `HTTP_ROUTE_AUTH_TYPE_CUSTOM` | The authentication handler of the route returns 0 |

A rejected request gets a 401 with `{"error": "Failed to authenticate!"}`, and its handler does not run. A route with `CUSTOM` and without a handler rejects every request, and one with `BEARER` rejects every request when the cerver has no public key.

### Where it is set

Set it in a group and all its endpoints have it, the ones of its groups too; an endpoint or an inner group can change it, see [[Routes]]:

<!-- check: body -->
``` c
HttpGroup *api = http_cerver_group_create (http_cerver, "api");
http_group_set_auth (api, HTTP_ROUTE_AUTH_TYPE_BEARER);

// GET /api/health does not need a token
HttpEndpoint *health = http_group_get (api, "health", handler);
http_endpoint_set_auth (health, HTTP_ROUTE_AUTH_TYPE_NONE);
```

With the first routes API each `HttpRoute` has its own: **a child does not take the authentication of its parent**.

The files of a directory have their own authentication, see [[Static]], and the admin routes too, see [[HttpAdmin]].

### When it happens

A request is authenticated when its headers are complete and before its body is received. So the body and the files of a rejected request are never saved.

An authentication handler that needs the body, for example to check its signature, asks for it with `http_endpoint_set_authentication_with_body ()`. Then the body is received first, with its files: give the route small limits, see [[HttpLimits]].

### The authentication handler

It gets the receive and the request, and returns 0 to accept it or 1 to reject it. It does not answer: cerver sends the 401. It can keep what it found for the handler of the route with `http_request_set_decoded_data ()`, see [[Requests]]. It can run in many threads at the same time.

Compare a secret in constant time, like the example, and not with `strcmp ()`.

### What makes a token valid

All of this is checked, in this order:

1. The token is not longer than the maximum, 8192 bytes by default.
2. Its header names **exactly the algorithm of the cerver**. A token with another one, or with `none`, is rejected: the token never chooses.
3. The signature is right with the public key.
4. `exp` is in the future, and `nbf` is not. Both have to be integers. A token without `exp` is accepted by default: **ask for it** with `http_cerver_auth_set_jwt_require_expiration ()`.
5. `iss` and `aud`, when the cerver has them set. `aud` can also be an array that has the value.
6. `iss`, `sub` and `aud`, when they are repeated in the header, have the same value in both.

Set the issuer and the audience when the key signs tokens for more than one application: without them, a token of another one is valid here.

A token can not be cancelled before its `exp`, so use a short time, or check in the handler that its user is still active.

### The algorithm and the keys

The default is `HS256`. Choose one explicitly:

| Algorithms | Private key | Public key |
|---|---|---|
| `JWT_ALG_HS256`, `HS384`, `HS512` | A secret of at least 32, 48 or 64 bytes | The same secret |
| `JWT_ALG_RS256`, `RS384`, `RS512` | An RSA key of at least 2048 bits, in PEM | Its public key |
| `JWT_ALG_ES256`, `ES384`, `ES512` | A key of P-256, P-384 or P-521, in PEM | Its public key |

The files are read when the cerver starts. **A key that can not be read, that is weak or that is not for the algorithm is an error, and the cerver does not start.** A PEM with a passphrase is not accepted, and neither is a PEM as an HS secret. All the bytes of the file of a secret are used, also a new line at its end.

A service that only verifies tokens needs only the public key. With RS or ES it can not sign them; with HS, whoever verifies can also sign.

### The claims in the handler

The decode function gets the claims of a valid token, as a `json_t *`, and what it returns is the decoded data of the request. `http_endpoint_set_decode_data_into_json ()` makes a json string. For a struct, use your own:

<!-- check: top -->
``` c
typedef struct User {

	char id[64];
	bool admin;

} User;

static void *user_create (void *claims) {

	User *user = (User *) calloc (1, sizeof (User));
	if (user) {
		const char *id = json_string_value (json_object_get ((json_t *) claims, "sub"));
		if (id) (void) snprintf (user->id, sizeof (user->id), "%s", id);

		user->admin = json_is_true (json_object_get ((json_t *) claims, "admin"));
	}

	return user;

}

static void users_authenticate (HttpGroup *users) {

	http_group_set_auth (users, HTTP_ROUTE_AUTH_TYPE_BEARER);
	http_group_set_decode_data (users, user_create, free);

}
```

The claims are released after the function returns, so copy what you need. When it returns `NULL` the request is still valid, and its handler gets `NULL`.

The claims are signed but **not encrypted**: whoever has the token can read them.

### Creating a token

An `HttpJwt` has up to 16 values, each one a text, a bool or an integer. Take one with `http_cerver_auth_jwt_new ()`, add the values, generate the token and give it back with `http_cerver_auth_jwt_delete ()`. For arrays or objects, create the token with [[JWT]].

A key or a text has up to 127 bytes. **A longer one is cut**, with a warning in the log, so check the length of what comes from outside.

## Reference

The setters are called before `cerver_start ()`, and ignore a `NULL` cerver, group, endpoint or route.

### Groups and endpoints

#### `http_group_set_auth ()`

``` c
void http_group_set_auth (HttpGroup *group, const HttpRouteAuthType auth_type);
```

Sets the type of authentication of the endpoints of a group.

#### `http_endpoint_set_auth ()`

``` c
void http_endpoint_set_auth (HttpEndpoint *endpoint, const HttpRouteAuthType auth_type);
```

Sets the type of authentication of an endpoint.

#### `http_group_set_authentication_handler ()`

``` c
void http_group_set_authentication_handler (
	HttpGroup *group, const HttpAuthenticationHandler authentication_handler
);
```

Sets the function that authenticates the requests of a group with `HTTP_ROUTE_AUTH_TYPE_CUSTOM`.

#### `http_endpoint_set_authentication_handler ()`

``` c
void http_endpoint_set_authentication_handler (
	HttpEndpoint *endpoint, const HttpAuthenticationHandler authentication_handler
);
```

Sets the function that authenticates the requests of an endpoint with `HTTP_ROUTE_AUTH_TYPE_CUSTOM`.

#### `http_group_set_authentication_with_body ()`

``` c
void http_group_set_authentication_with_body (HttpGroup *group, const bool authentication_with_body);
```

Sets whether the requests of a group are authenticated after their body was received. The default is `false`.

#### `http_endpoint_set_authentication_with_body ()`

``` c
void http_endpoint_set_authentication_with_body (
	HttpEndpoint *endpoint, const bool authentication_with_body
);
```

Sets whether the requests of an endpoint are authenticated after their body was received. The default is `false`.

#### `http_group_set_decode_data ()`

``` c
void http_group_set_decode_data (
	HttpGroup *group,
	void *(*decode_data)(void *), void (*delete_decoded_data)(void *)
);
```

Sets the function that creates the decoded data from the claims of a token, and the one that releases it. With a `NULL` second function it is not released.

#### `http_endpoint_set_decode_data ()`

``` c
void http_endpoint_set_decode_data (
	HttpEndpoint *endpoint,
	void *(*decode_data)(void *), void (*delete_decoded_data)(void *)
);
```

Sets the function that creates the decoded data from the claims of a token, and the one that releases it. With a `NULL` second function it is not released.

#### `http_group_set_decode_data_into_json ()`

``` c
void http_group_set_decode_data_into_json (HttpGroup *group);
```

The decoded data of the requests of a group is a string with the json of the claims.

#### `http_endpoint_set_decode_data_into_json ()`

``` c
void http_endpoint_set_decode_data_into_json (HttpEndpoint *endpoint);
```

The decoded data of the requests of an endpoint is a string with the json of the claims.

### The first routes API

#### `http_route_set_auth ()`

``` c
void http_route_set_auth (HttpRoute *route, const HttpRouteAuthType auth_type);
```

Sets the type of authentication of a route, and not of its children.

#### `http_route_set_authentication_handler ()`

``` c
void http_route_set_authentication_handler (
	HttpRoute *route,
	unsigned int (*authentication_handler)(
		const HttpReceive *http_receive,
		const HttpRequest *request
	)
);
```

Sets the function that authenticates the requests of a route with `HTTP_ROUTE_AUTH_TYPE_CUSTOM`.

#### `http_route_set_authentication_with_body ()`

``` c
void http_route_set_authentication_with_body (HttpRoute *route, const bool authentication_with_body);
```

Sets whether the requests of a route are authenticated after their body was received. The default is `false`.

#### `http_route_set_decode_data ()`

``` c
void http_route_set_decode_data (
	HttpRoute *route,
	void *(*decode_data)(void *),
	void (*delete_decoded_data)(void *)
);
```

Sets the function that creates the decoded data from the claims of a token, and the one that releases it. With a `NULL` second function it is not released.

#### `http_route_set_decode_data_into_json ()`

``` c
void http_route_set_decode_data_into_json (HttpRoute *route);
```

The decoded data of the requests of a route is a string with the json of the claims.

### The type

#### `http_route_auth_type_to_string ()`

``` c
const char *http_route_auth_type_to_string (const HttpRouteAuthType type);
```

Returns the name of a type: `"None"`, `"Bearer"` or `"Custom"`. A value that is not a type gives `"None"`.

#### `http_route_auth_type_description ()`

``` c
const char *http_route_auth_type_description (const HttpRouteAuthType type);
```

Returns a sentence that describes a type. A value that is not a type gives the one of none.

### The keys

#### `http_cerver_auth_set_jwt_algorithm ()`

``` c
u8 http_cerver_auth_set_jwt_algorithm (HttpCerver *http_cerver, const jwt_alg_t jwt_alg);
```

Sets the algorithm that signs and verifies the tokens. The default is `JWT_ALG_HS256`. Returns 0, or 1 for `JWT_ALG_NONE`, a value that is not an algorithm or a `NULL` cerver.

#### `http_cerver_auth_set_jwt_priv_key_filename ()`

``` c
void http_cerver_auth_set_jwt_priv_key_filename (HttpCerver *http_cerver, const char *filename);
```

Sets the file of the key that signs the tokens. The name is copied, and `NULL` removes it.

#### `http_cerver_auth_set_jwt_pub_key_filename ()`

``` c
void http_cerver_auth_set_jwt_pub_key_filename (HttpCerver *http_cerver, const char *filename);
```

Sets the file of the key that verifies the tokens. The name is copied, and `NULL` removes it.

#### `http_cerver_auth_load_key ()`

``` c
char *http_cerver_auth_load_key (const char *filename, size_t *keylen);
```

Reads a file into a new string, that is released with `free ()`, and sets its length. Returns `NULL` when it can not be read. The cerver does not need it: it reads its own files.

### What a token needs

#### `http_cerver_auth_set_jwt_require_expiration ()`

``` c
void http_cerver_auth_set_jwt_require_expiration (HttpCerver *http_cerver, const bool require);
```

Sets whether a token without `exp` is rejected. The default is `false`.

#### `http_cerver_auth_set_jwt_issuer ()`

``` c
void http_cerver_auth_set_jwt_issuer (HttpCerver *http_cerver, const char *issuer);
```

Sets the `iss` that every token must have. It is copied. The default, `NULL`, accepts any.

#### `http_cerver_auth_set_jwt_audience ()`

``` c
void http_cerver_auth_set_jwt_audience (HttpCerver *http_cerver, const char *audience);
```

Sets the `aud` that every token must have. It is copied. The default, `NULL`, accepts any.

#### `http_cerver_auth_set_jwt_leeway_seconds ()`

``` c
void http_cerver_auth_set_jwt_leeway_seconds (
	HttpCerver *http_cerver, const unsigned int leeway_seconds
);
```

Sets how many seconds the clock of who signed can be different, for `exp` and `nbf`. The default is 0.

#### `http_cerver_auth_set_jwt_max_size ()`

``` c
void http_cerver_auth_set_jwt_max_size (HttpCerver *http_cerver, const size_t max_size);
```

Sets the longest token that is accepted, in bytes. The default is 8192, and 0 has no limit.

#### `http_cerver_auth_validate_jwt ()`

``` c
bool http_cerver_auth_validate_jwt (
	HttpCerver *http_cerver, const char *bearer_token,
	void *(*decode_data)(void *), void **decoded_data
);
```

Validates a bearer, with its `Bearer `, like a route does. It is for a token that does not come in the header. Returns `true` when it is valid; then `decode_data`, if there is one, creates the `decoded_data`, that the caller releases.

### Creating tokens

#### `http_cerver_auth_jwt_new ()`

``` c
HttpJwt *http_cerver_auth_jwt_new (void);
```

Returns an empty `HttpJwt`, or `NULL` before the first web cerver starts.

#### `http_cerver_auth_jwt_delete ()`

``` c
void http_cerver_auth_jwt_delete (HttpJwt *http_jwt);
```

Gives back an `HttpJwt`, that can not be used after that. `NULL` is ignored.

#### `http_cerver_auth_jwt_add_value ()`

``` c
void http_cerver_auth_jwt_add_value (HttpJwt *http_jwt, const char *key, const char *value);
```

Adds a text. After 16 values, it is ignored.

#### `http_cerver_auth_jwt_add_value_bool ()`

``` c
void http_cerver_auth_jwt_add_value_bool (HttpJwt *http_jwt, const char *key, const bool value);
```

Adds a bool. After 16 values, it is ignored.

#### `http_cerver_auth_jwt_add_value_int ()`

``` c
void http_cerver_auth_jwt_add_value_int (HttpJwt *http_jwt, const char *key, const int64_t value);
```

Adds an integer of 64 bits. After 16 values, it is ignored.

#### `http_cerver_auth_generate_jwt ()`

``` c
char *http_cerver_auth_generate_jwt (const HttpCerver *http_cerver, HttpJwt *http_jwt);
```

Returns the signed token, without `Bearer `. It is released with `jwt_free_str ()`. Returns `NULL` on error, also without a private key.

#### `http_cerver_auth_generate_bearer_jwt ()`

``` c
u8 http_cerver_auth_generate_bearer_jwt (HttpCerver *http_cerver, HttpJwt *http_jwt);
```

Signs the token and keeps it in the `HttpJwt`, with `Bearer `. Returns 0, or 1 on error.

#### `http_cerver_auth_generate_bearer_jwt_json ()`

``` c
u8 http_cerver_auth_generate_bearer_jwt_json (HttpCerver *http_cerver, HttpJwt *http_jwt);
```

Like the previous one, and also creates the json `{"token": "Bearer ..."}`. Returns 0, or 1 on error.

#### `http_cerver_auth_generate_bearer_jwt_json_with_value ()`

``` c
u8 http_cerver_auth_generate_bearer_jwt_json_with_value (
	HttpCerver *http_cerver, HttpJwt *http_jwt,
	const char *key, const char *value
);
```

Like the previous one, with one more text in the json. The key and the value are escaped. Returns 0, or 1 on error.

#### `http_jwt_get_bearer ()`

``` c
const char *http_jwt_get_bearer (const HttpJwt *http_jwt);
```

Returns the bearer. It is empty before it is generated, and valid until the `HttpJwt` is given back.

#### `http_jwt_get_bearer_len ()`

``` c
size_t http_jwt_get_bearer_len (const HttpJwt *http_jwt);
```

Returns the length of the bearer.

#### `http_jwt_get_json ()`

``` c
const char *http_jwt_get_json (const HttpJwt *http_jwt);
```

Returns the json. It is empty before it is generated, and valid until the `HttpJwt` is given back.

#### `http_jwt_get_json_len ()`

``` c
size_t http_jwt_get_json_len (const HttpJwt *http_jwt);
```

Returns the length of the json.

## See also

- [[Routes]]: how the settings of a group reach its endpoints
- [[JWT]]: creating and verifying tokens without a cerver
- [[HttpSecurity]]: the origins, the headers and the proxies
- [[HttpAdmin]]: the authentication of the admin routes
