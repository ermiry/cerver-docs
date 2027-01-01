# Release 2.4

The 2.4 has a cache of responses. An endpoint can keep its answers in the memory of its cerver, and the next requests that can ask for the same thing get them without running its handler. It can also answer the client of a handler that takes too long, and free the threads that wait for clients that do not read.

**The three are off by default.**

> **Read this first: a kept answer skips the handler of its endpoint, and every permission that the handler checks.** What keeps the answer of a person away from another one is the **scope** of the endpoint. Read [how to never give the answer of a person to another one](#how-to-never-give-the-answer-of-a-person-to-another-one) before you keep anything that is not public.

## What it has

- **A cache with a limit of memory** for one or many endpoints. When it is full, the answers that were used last stay.
- **A scope for each endpoint,** that is mandatory: it says who shares an answer.
- **Tags** to remove the answers that depend on something when it changes.
- **Metrics** for each cache: hits, misses, stored, evictions, bytes and entries.
- **[A 503 for the client of a handler that takes too long](#answer-the-client-of-a-handler-that-takes-too-long).**
- **[A relief for the pools](#when-clients-do-not-read-their-responses)** whose threads wait for clients that do not read. Read its limits before you turn it on.

With the cache, each request still gets its own `Date`, `X-Request-Id`, `Connection` and headers of CORS, and its own 304 or compressed body.

## How to enable the cache

Nothing is kept by default. Create a cache before the cerver starts, and give it to an endpoint with its seconds and its scope:

<!-- example: 24-enable statements -->
``` c
// 64 MB, and each answer for 30 seconds
HttpCache *cache = http_cerver_create_cache (http_cerver, "boards", 64 * 1024 * 1024);

if (http_endpoint_set_cache (boards, cache, 30, boards_scope)) cerver_log_error ("The boards are not kept!");
```

It needs the event loop (`CERVER_HANDLER_TYPE_EVENTS`) and the routes tree (`HttpEndpoint`). With another handler type the cerver starts, says it in its log, and every request runs its handler.

## A complete example

Each client has a key, that a middleware checks. The board is the one of the organization of the client, and only its admins see the costs, so the organization and the role are in the scope.

<!-- example: 24-boards full -->
``` c
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <string.h>

#include <cerver/version.h>

#include <cerver/core/cerver.h>
#include <cerver/core/end.h>
#include <cerver/core/start.h>
#include <cerver/handler/handler.h>

#include <cerver/http/cache/cache.h>
#include <cerver/http/core/handler.h>
#include <cerver/http/core/http.h>
#include <cerver/http/requests/request.h>
#include <cerver/http/responses/response.h>
#include <cerver/http/routes/middleware.h>
#include <cerver/http/routes/tree.h>

#include <cerver/utils/log.h>

#define MESSAGE_SIZE			128

typedef struct Partner {

	const char *key;
	const char *organization;
	const char *role;

} Partner;

// it takes the place of a database
static const Partner clients[] = {
	{ "key-1", "north", "admin" },
	{ "key-2", "north", "reader" },
	{ "key-3", "south", "admin" }
};

static Cerver *cerver = NULL;
static HttpCache *cache = NULL;

static unsigned int version = 1;

static void end (int signal_number) {

	(void) signal_number;

	if (cerver) (void) cerver_shutdown (cerver);

}

// the client of a request, NULL for a key that nobody has
static const Partner *client_get (const HttpRequest *request) {

	const Partner *client = NULL;

	const char *key = http_request_get_custom_header (request, "X-API-Key");

	const size_t count = sizeof (clients) / sizeof (clients[0]);
	for (size_t idx = 0; key && !client && (idx < count); idx++) {
		if (!strcmp (clients[idx].key, key)) client = &clients[idx];
	}

	return client;

}

// it runs for every request, also for the ones that get a kept answer: the permission is checked here
static HttpMiddlewareResult client_check (const HttpReceive *http_receive, const HttpRequest *request) {

	HttpMiddlewareResult result = HTTP_MIDDLEWARE_RESULT_CONTINUE;

	if (!client_get (request)) {
		(void) http_response_json_error_send (http_receive, HTTP_STATUS_UNAUTHORIZED, "A key is needed!");

		result = HTTP_MIDDLEWARE_RESULT_STOP;
	}

	return result;

}

// everything of the client that the handler reads: its organization and its role
static bool boards_scope (const HttpReceive *http_receive, const HttpRequest *request, HttpCacheKey *key) {

	(void) http_receive;

	const Partner *client = client_get (request);

	return client
		&& !http_cache_key_add_string (key, client->organization)
		&& !http_cache_key_add_string (key, client->role);

}

// GET /boards
static void boards_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	const Partner *client = client_get (request);

	// the answer leaves the cache when the boards change
	http_receive_add_cache_tag (http_receive, "boards");

	char message[MESSAGE_SIZE] = { 0 };
	(void) snprintf (
		message, MESSAGE_SIZE, "Board of %s, version %u%s",
		client->organization, __atomic_load_n (&version, __ATOMIC_RELAXED),
		strcmp (client->role, "admin") ? "" : ", with its costs"
	);

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, message);

}

// POST /boards
static void boards_update_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	// first the change is saved, and then its answers are removed
	(void) __atomic_add_fetch (&version, 1, __ATOMIC_RELAXED);

	http_cache_invalidate (cache, "boards");

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "The boards changed!");

}

// GET /status
static void status_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "It works!");

}

int main (void) {

	(void) signal (SIGINT, end);
	(void) signal (SIGTERM, end);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	cerver = cerver_create_web ("boards", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (cerver) {
		cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_EVENTS);
		cerver_set_thpool_n_threads (cerver, 4);
		cerver_set_reusable_address_flags (cerver, true);

		HttpCerver *http_cerver = (HttpCerver *) cerver->cerver_data;

		cache = http_cerver_create_cache (http_cerver, "boards", 64 * 1024 * 1024);

		// to see how it works: the responses say X-Cache and Age
		http_cache_set_header (cache, true);

		HttpGroup *root = http_cerver_group_create (http_cerver, "");

		HttpEndpoint *boards = http_group_get (root, "boards", boards_handler);
		(void) http_endpoint_add_before (boards, client_check);
		(void) http_endpoint_set_cache (boards, cache, 30, boards_scope);

		HttpEndpoint *update = http_group_post (root, "boards", boards_update_handler);
		(void) http_endpoint_add_before (update, client_check);

		// the same answer for everyone
		HttpEndpoint *status = http_group_get (root, "status", status_handler);
		(void) http_endpoint_set_cache (status, cache, 30, http_cache_scope_public);

		if (cerver_start (cerver)) cerver_log_error ("Failed to start the cerver!");

		(void) cerver_teardown (cerver);
	}

	cerver_end ();

	return 0;

}
```

``` bash
curl -i -H 'X-API-Key: key-1' http://localhost:8080/boards    # X-Cache: miss
curl -i -H 'X-API-Key: key-1' http://localhost:8080/boards    # X-Cache: hit
curl -i -H 'X-API-Key: key-2' http://localhost:8080/boards    # miss: another role, without the costs
curl -i -H 'X-API-Key: key-3' http://localhost:8080/boards    # miss: another organization
curl -i http://localhost:8080/boards                          # 401, also with kept answers

curl -X POST -H 'X-API-Key: key-1' http://localhost:8080/boards
curl -i -H 'X-API-Key: key-1' http://localhost:8080/boards    # miss: the new version
```

## How to never give the answer of a person to another one

**The rule: everything that the handler reads to answer, or to allow the answer, is a part of the scope.** The key of an answer already has its endpoint, scheme, host, path and query. The scope adds the rest: the organization, the user, the role, a language, a header.

This scope is **wrong** for the example. The handler reads the organization and the role, and the scope only has the role, so the admin of the south gets the board of the north:

<!-- example: 24-wrong scope -->
``` c
static bool boards_scope (const HttpReceive *http_receive, const HttpRequest *request, HttpCacheKey *key) {

	(void) http_receive;

	const Partner *client = client_get (request);

	// WRONG: the organization is missing
	return client && !http_cache_key_add_string (key, client->role);

}
```

### Which scope to use

| The answer | Scope |
|---|---|
| Is the same for everyone, without any permission | `http_cache_scope_public ()` |
| Is of who has a token or a session, in the `Authorization` or the `Cookie` | `http_cache_scope_credentials ()`: a session only gets what was computed for itself |
| Is shared by an organization or a role | Your own, with both |
| Depends on a key in another header, on the address of the client or on its certificate | Your own, with it |

- **`http_cache_scope_public ()` only knows the credentials that cerver knows:** the `Authorization`, the `Cookie` and the certificate. A request with one of them never uses the cache of a public endpoint. A key in a header like `X-API-Key` is not one of them: with this scope, every client that the middleware accepts would share one answer.
- **`http_cache_scope_credentials ()` does not see anything else that the handler reads,** and the requests without those two headers share their answers.
- **A scope that returns `false`** makes the handler run, and its answer is not kept. Do it when you do not know who asks.
- **A scope of your own that returns `true` and adds nothing** is taken as `false`. Only `http_cache_scope_public ()` says that an answer is for everyone.
- **A scope only reads the request and adds to its key.** It can run in any thread, more than once for a request, and it must not answer it.

With the certificates of the clients, use the fingerprint:

<!-- example: 24-certificate certificate -->
``` c
static bool certificate_scope (const HttpReceive *http_receive, const HttpRequest *request, HttpCacheKey *key) {

	(void) http_receive;

	const TlsCertificate *certificate = http_request_get_client_certificate (request);

	return certificate && !http_cache_key_add_string (key, certificate->fingerprint);

}
```

### Where to check a permission

The authentication of the endpoint, its before middlewares and its scope run for **every** request. Its handler only runs when there is no kept answer.

So a client that is blocked in the handler still gets the kept answers until they end. Check it in the authentication or in a before middleware, like `client_check ()`.

### What cerver checks for you

A cerver does not start, and says which route it is, when an endpoint has:

- `http_cache_scope_public ()` with an authentication, or with a required certificate;
- `http_cache_scope_credentials ()` with a custom authentication, or with an authentication by certificate or a required one: those clients are not known by the two headers;
- a cache and a WebSocket, a body that is read by pieces, or the cache of another cerver.

It can not check a scope of your own. **Test it:** ask for the same path with two clients that must not share, and compare their answers.

## What is never kept, and why

| What | Why |
|---|---|
| Anything that is not a `GET`. A `HEAD` gets the answer of its `GET` | The other methods change something |
| A status that is not 200 | An error can be of a moment or of one client |
| A request with a body | The body is not in the key |
| A response with `Set-Cookie` | It is the session of a person |
| A response with `Vary` | It depends on headers that are not in the key: put them in the scope instead |
| `Cache-Control` with `no-store`, `private` or `no-cache`, or `Pragma: no-cache` | The response asks for it |
| `max-age=0`, `s-maxage=0`, or an `Expires` that passed or is not a date | It is already old |
| A header that is of one request: `Date`, `Connection`, `X-Request-Id`, `Age`, `X-Cache`, `WWW-Authenticate`, `Authentication-Info`, `Access-Control-Allow-Origin`, `Content-Encoding`, `Content-Range`, `Transfer-Encoding` | It would be wrong for another request. Let cerver add the ones of CORS and of the compression |
| A file, a stream, live events, or a deferred request that was abandoned | There is not a whole answer to keep |
| The answer of a handler that responds twice | Which one is right is not known |
| A response whose whole header was set with `http_response_set_header ()` | Cerver can not check what it says |
| An answer that takes more than a sixteenth of the cache. Its body counts twice, and again for its gzip when the cerver compresses it: a body of more than about a thirty-second of the cache is never kept | It would remove too many others |
| A request whose key takes more than 1024 bytes | A key is never cut, or two requests could have the same one |
| An answer with a tag that is empty or has 64 bytes or more, or with more than 8 tags | It could not be removed by that tag |

These rules also look at the headers that the cerver adds to all of its responses: a `Cache-Control: no-store` there keeps every answer out.

An answer is never kept longer than what it says: `max-age`, `s-maxage` and `Expires` shorten the seconds of its endpoint, and never make them longer.

## Remove the answers that changed

- `http_receive_add_cache_tag ()`, in the handler, names what the answer depends on.
- `http_cache_invalidate (cache, tag)` removes the answers with that tag. **Call it after the change was saved.** When it returns, no request gets an answer that started to be computed before the call.
- `http_cache_invalidate_all ()` removes all of them.

**Each process has its own cache.** With two copies of a service, what one removes is still in the other until its seconds end: choose seconds that you can accept.

## Answer the client of a handler that takes too long

`http_endpoint_set_timeout ()`, of the 2.3, only answers the requests that did not start in their time: a handler that runs still answers late. With `http_endpoint_set_timeout_answer ()` the client gets a 503 when the time ends, also while the handler runs:

<!-- example: 24-late statements -->
``` c
// without a response in 2 seconds, the client gets a 503
http_endpoint_set_timeout (boards, 2000);
http_endpoint_set_timeout_answer (boards, true);
```

`http_group_set_timeout_answer ()` does it for the endpoints of a group.

- **It answers the client, it does not free the thread.** The handler is not interrupted. When all the threads have handlers that do not return, the next requests wait like before.
- **A handler can know that nobody waits for it:** `http_receive_get_time_left ()` returns 0 and `http_receive_is_client_gone ()` returns `true`. What it sends is discarded, and its sends return an error. A change that it saves is saved, although its client got a 503.
- **A response that already started is not cut.**
- **A connection of HTTP/1.1 is closed after that 503.** One of HTTP/2 goes on, but its stream keeps its place in the connection until the handler returns.
- **A handler that defers its response in time** (`http_receive_defer ()`) leaves this time: the one of the deferred requests starts then.
- **It needs the event loop** and a time, and it does nothing for a WebSocket or a body that is read by pieces. A handler can not open live events in an endpoint with it.
- **Each request costs more CPU,** also the ones that end in time. Use it for the routes that can take long, not for the ones that answer at once.

The 503 can leave around a quarter of a second after the time.

## When clients do not read their responses

A thread that sends a response waits for its client until the send timeout, 32 seconds by default. With as many clients that do not read as a pool has threads, its other requests wait. **This is how the 2.3 works, and the 2.4 does not change it by default.**

Start with what does not end the response of anyone:

- **A pool of its own for the large responses:** `http_cerver_pool_create ()` with `http_endpoint_set_pool ()` or `http_group_set_pool ()`. It needs the event loop (`CERVER_HANDLER_TYPE_EVENTS`): with threads it does not help.
- **More threads:** `cerver_set_thpool_n_threads ()`.
- **Fewer of those responses at a time:** `http_limiter_set_max_concurrent ()`.

A proxy that keeps the whole responses for its clients, like nginx by default, also avoids it.

The 2.4 adds a relief, **off by default**:

<!-- example: 24-relief statements -->
``` c
http_cerver_set_send_pressure_relief (http_cerver, true);
```

With it, while a request waits for a thread and all the threads of its pool but one wait for their clients, cerver ends the response whose client takes the least, if it takes less than 8 KiB per second. It ends one at a time. In HTTP/1.x that client sees its connection reset, and it also loses what it did not read of the responses before it in that connection. In HTTP/2 only its stream ends, except without the event loop when its thread was writing in the socket that the streams share: then the connection ends.

> **It can also end the response of a client that does read.** That is why it is off. While the pool has no threads left, it can be one that:
>
> - reads slowly or in bursts, or slowed down after a fast start;
> - stops for some seconds, in HTTP/1.x;
> - only tells what it read every few megabytes, in HTTP/2, also at some hundreds of KiB per second;
> - reads less than around 50 KiB per second from a buffer of its own that is full;
> - is very far away, with a round trip of more than around 1.1 seconds;
> - reads near the minimum, in a machine without CPU left.

- **It bounds the cost of those clients, it does not remove it.** Each one still keeps a thread for around two seconds and a half, or more when it is far away or took some of its response before it stopped.
- **The responses that another thread sends** after `http_receive_defer ()` are not counted and do not end by it.
- **There are pools where it never acts,** because it does not find all the threads but one waiting for their clients: one with two handlers in `http_event_stream_wait ()`, and, without the event loop, one with two deferred responses that are not completed yet.
- **In a pool with a single thread,** a response whose client takes less than the minimum for more than a second ends when another request keeps waiting.
- `http_cerver_set_send_pressure_min_rate ()` changes the 8 KiB per second. It does not turn the relief on.
- `http_cerver_get_send_pressure_cuts ()` returns how many responses ended by it: look at it after you turn it on.

## Defaults

| What | Default | Change it with |
|---|---|---|
| Endpoints with a cache | none | `http_endpoint_set_cache ()` |
| Memory of a cache | you choose it | `http_cerver_create_cache ()` |
| Seconds of an answer | you choose them, from 1 to 3600 | `http_endpoint_set_cache ()` |
| Scope | mandatory | `http_endpoint_set_cache ()` |
| `X-Cache` and `Age` in the responses | off: they tell a client that another one of its scope asked before | `http_cache_set_header ()` |
| Name of a cache | 31 bytes at most | fixed |
| Tags of an answer | 8 at most, of 63 bytes at most | fixed |
| Bytes of a key | 1024 at most | fixed |
| 503 while the handler runs | off | `http_endpoint_set_timeout_answer ()` |
| Relief of the pools | off | `http_cerver_set_send_pressure_relief ()` |
| Minimum of the relief | 8 KiB per second | `http_cerver_set_send_pressure_min_rate ()` |

## What changes when you update

- **Build again** everything that includes the headers of cerver, with its shared libraries and its bindings: `HttpReceive`, `HttpCerver`, `HttpRouteSettings`, `HttpRouteStats`, `Balancer` and `BalancerRoute` have new fields. No function changed its signature.
- **In a load balancer,** the route id of a connection that ended is not used again for one hour.
- **The metrics of each endpoint have two new series:** `cerver_http_requests_timed_out_total` and `cerver_http_requests_timed_out_running`.
- **Nothing else changes** until you enable one of the three.
- **With a cache there are new series in the metrics,** with its name: `cerver_http_cache_hits_total`, `cerver_http_cache_misses_total`, `cerver_http_cache_stored_total`, `cerver_http_cache_evictions_total`, `cerver_http_cache_bytes` and `cerver_http_cache_entries`.

The complete list is in [`incompatibilities.md`](https://github.com/ermiry/cerver/blob/master/incompatibilities.md).

## Common errors

- **Losing what the handler does besides its answer.** With a kept answer nothing of the handler runs: a counter, a record of who asked, a work of `http_receive_after ()` or an event are not done, and nothing tells it. Do them in a before or after middleware, that run for every request, or do not keep the answers of that endpoint.
- **Seconds that are shorter than the handler.** They count from the moment that the handler starts, not from its answer: one that takes longer than its seconds is never served from the cache.
- **An endpoint that never says `hit`.** Look for one of the rows of [what is never kept](#what-is-never-kept-and-why), for a scope that returns `false`, or for a handler type without the event loop. `http_cache_set_header ()` helps to see it.
- **The same parameters in another order are another answer:** `?a=1&b=2` and `?b=2&a=1` are computed twice.
- **A page that many ask for at once.** With nothing kept, each request that arrives runs its handler: they do not wait for the first one.
- **Invalidating before saving the change.** A request between both keeps the old data again.
- **A parameter that is always different,** like a date in milliseconds: every request is a new answer, that takes the place of the useful ones.
- **Ignoring what `http_endpoint_set_cache ()` returns.** It is 1 when nothing will be kept: an endpoint that is not a `GET`, no seconds or more than 3600, or a `NULL`.

## See also

- [[Migration]]: how to update from each version
- [[Release-2.3]]: the version before, with the time of the requests
- [[HttpAuth]]: the authentication of the endpoints
- [[Responses]]: how to answer a request
