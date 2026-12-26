# HttpLimits

`#include <cerver/http/http.h>`. This page describes `cerver/http/core/limits.h`.

How big a request can be, and how long it can take. Every limit has a default, so a cerver never waits for a client without an end; the ones of the size are wide, and most applications need less.

## Usage

An API of small requests:

``` c
#include <signal.h>

#include <cerver/http/http.h>

#define MAX_BODY_SIZE			(64 * 1024)
#define MAX_URL_SIZE			1024
#define MAX_HEADER_SIZE			(8 * 1024)
#define HEADERS_TIMEOUT			5
#define REQUEST_TIMEOUT			10
#define SEND_TIMEOUT			10000

static Cerver *web_cerver = NULL;

static void stop (int signal_number) {

	(void) signal_number;

	if (web_cerver) (void) cerver_shutdown (web_cerver);

}

// POST /notes
static void notes_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "saved");

}

static void configure (HttpCerver *http_cerver) {

	http_cerver_set_max_body_size (http_cerver, MAX_BODY_SIZE);
	http_cerver_set_max_url_size (http_cerver, MAX_URL_SIZE);
	http_cerver_set_max_header_size (http_cerver, MAX_HEADER_SIZE);

	http_cerver_set_headers_timeout (http_cerver, HEADERS_TIMEOUT);
	http_cerver_set_request_timeout (http_cerver, REQUEST_TIMEOUT);
	http_cerver_set_send_timeout_milliseconds (http_cerver, SEND_TIMEOUT);

	HttpGroup *root = http_cerver_group_create (http_cerver, "/");
	(void) http_group_post (root, "notes", notes_handler);

}

int main (void) {

	int retval = 1;

	(void) signal (SIGINT, stop);
	(void) signal (SIGTERM, stop);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	web_cerver = cerver_create_web ("limits", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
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

``` bash
$ curl -d "a note" http://127.0.0.1:8080/notes
{"msg": "saved"}
$ head -c 100000 /dev/zero | curl -s -o /dev/null -w "%{http_code}" --data-binary @- http://127.0.0.1:8080/notes
413
```

## Concepts

### Sizes

| Setter | Default | Answer |
|---|---|---|
| `http_cerver_set_max_body_size ()` | 512 MB | 413 |
| `http_cerver_set_max_file_size ()`, each file | 512 MB | 413 |
| `http_cerver_set_max_multipart_parts ()` | 1024 | 413 |
| `http_cerver_set_max_url_size ()`, with the query | 8192 bytes | 414 |
| `http_cerver_set_max_header_size ()`, all of them | 65536 bytes | 431 |
| `http_cerver_set_max_headers ()` | 128 | 431 |
| `http_cerver_set_max_custom_header_size ()`, each one that cerver does not know | 8192 bytes | 431 |

In all of these **0 is no limit**, and not nothing. But the first line of a request and its headers never have more than 80 KB together: the parser answers a 400, also with a bigger limit or with 0. The cerver answers as soon as a request passes a limit, and closes the connection without processing the rest.

A body is **kept in memory** until its handler ends, and so are the values of a multipart: only its files go to the disk. So the limit times the threads is what the cerver can use: with 4 threads and the default, 2 GB. Set the one of your biggest normal request, and a bigger one only in the route that needs it, with `http_endpoint_set_max_body_size ()` (see [[Routes]]). The one of the route replaces the one of the cerver, also when it is bigger. The limits of an upload are in [[Uploads]].

### Which ones to lower first

1. **The body.** It is what one client can make the cerver keep in memory.
2. **The time of a request.** With the defaults, a client can hold a thread for 300 seconds. Choose what your slowest normal client needs.
3. **The parts and the size of a file**, if there are uploads.
4. The url and the headers. Their defaults are already small, so lower them only when you know what your clients send.

### Times

| Setter | Default | What it limits |
|---|---|---|
| `http_cerver_set_headers_timeout ()` | 16 seconds | To receive all the headers |
| `http_cerver_set_request_timeout ()` | 300 seconds | To receive the complete request |
| `http_cerver_set_idle_timeout_milliseconds ()` | 5000 | Without receiving anything |
| `http_cerver_set_send_timeout_milliseconds ()` | 0, the one of the cerver: 32 seconds | To send a complete response |

A request that is late gets a 408 and its connection is closed. A connection that did not send anything is only closed.

A client that sends one byte from time to time never reaches the idle timeout: the other two are the ones that stop it. **Do not disable them.** For big files from slow connections, make the one of the request longer: 300 seconds are enough for 512 MB at 1.7 MB per second.

The time of a handler is not limited. It takes a thread while it runs, so a long work goes to [[Jobs]] or to [[Workers]].

### The headers of a response

They have a limit too, 16384 bytes. A header that does not fit is not added, and the function that adds it returns 1. See [[Responses]].

### Requests at the same time

Each request takes a thread of the pool, and the others wait in its queue. The threads, the queue and what happens when it is full are settings of the cerver: `cerver_set_thpool_n_threads ()`, `cerver_set_thpool_queue_size ()` and `cerver_set_overload_policy ()`, see [[Cerver]].

### Limits for each client

A **limiter** (since 2.0.2) says how many requests each client can do, and how many can be handled at the same time. It is for the whole cerver, for a group or for a route:

<!-- check: top -->
``` c
static void limiters_add (HttpCerver *http_cerver, HttpGroup *images) {

	// each client has 5 requests per second, and up to 10 at once
	HttpLimiter *clients = http_cerver_limiter_create (http_cerver, "clients");
	http_limiter_set_rate (clients, 5, 1000, 10);
	http_cerver_set_limiter (http_cerver, clients);

	// only 2 images at the same time, from all the clients
	HttpLimiter *heavy = http_cerver_limiter_create (http_cerver, "images");
	http_limiter_set_max_concurrent (heavy, 2);
	http_group_set_limiter (images, heavy);

}
```

| Limit | Answer | When it is checked |
|---|---|---|
| The rate of a client | 429 with `Retry-After` | Before the authentication |
| The requests at the same time | 503 with `Retry-After` | After the authentication, and before the body |

- The limiter of the cerver is checked first, then the one of the route. A route takes the one of its group, unless it has its own.
- The routes that share a limiter share its counters.
- A client is its address, and in IPv6 its network, the first 64 bits. **Behind a proxy set the trusted proxies** (see [[HttpSecurity]]): without them every client has the address of the proxy, and one of them can use the limit of all.
- With `http_limiter_set_key ()` a client is what your function says, like the key of an API. It runs before the authentication, so what it reads is not verified yet.
- The one of the cerver also counts the static files and the paths without a route. The admin routes and `OPTIONS` have no limits.
- Each process has its own: with two replicas, a client gets twice the requests.
- A slow upload keeps its place while its body arrives: use a short request timeout with a max of requests at the same time.

A limiter does not replace the times of above nor a pool with enough threads.

The [[metrics|HttpAdmin]] count the requests that passed a limit and the ones that were late.

## Reference

Call them before `cerver_start ()`. A `NULL` cerver is ignored. A size that is not a power of 2 is used, with a warning in the log.

### Sizes of a request

#### `http_cerver_set_max_body_size ()`

``` c
void http_cerver_set_max_body_size (HttpCerver *http_cerver, const size_t max_body_size);
```

Sets the largest body, in bytes. The default is 536870912. 0 has no limit.

#### `http_cerver_set_max_url_size ()`

``` c
void http_cerver_set_max_url_size (HttpCerver *http_cerver, const size_t max_url_size);
```

Sets the longest url, with its query, in bytes. The default is 8192. With 0 the parser still has its own.

#### `http_cerver_set_max_header_size ()`

``` c
void http_cerver_set_max_header_size (HttpCerver *http_cerver, const size_t max_header_size);
```

Sets the most bytes of all the headers together. The default is 65536. It is also the limit of the headers of each part of a multipart. With 0 the parser still has its own.

#### `http_cerver_set_max_headers ()`

``` c
void http_cerver_set_max_headers (HttpCerver *http_cerver, const unsigned int max_headers);
```

Sets the most headers. The default is 128. 0 has no limit.

#### `http_cerver_set_max_custom_header_size ()`

``` c
void http_cerver_set_max_custom_header_size (
	HttpCerver *http_cerver, const size_t max_custom_header_size
);
```

Sets the longest value of a header that cerver does not know, with its repetitions together: it has to be shorter than this. The default is 8192. 0 has no limit.

#### `http_cerver_set_max_multipart_parts ()`

``` c
void http_cerver_set_max_multipart_parts (
	HttpCerver *http_cerver, const unsigned int max_multipart_parts
);
```

Sets the most parts of a multipart. The default is 1024. 0 has no limit.

#### `http_cerver_set_max_file_size ()`

``` c
void http_cerver_set_max_file_size (HttpCerver *http_cerver, const size_t max_file_size);
```

Sets the largest file of a multipart, in bytes. The default is 536870912. 0 has no limit.

### Times

#### `http_cerver_set_headers_timeout ()`

``` c
void http_cerver_set_headers_timeout (HttpCerver *http_cerver, const unsigned int headers_timeout);
```

Sets the seconds to receive the headers. The default is 16. 0 disables it.

#### `http_cerver_set_headers_timeout_milliseconds ()`

``` c
void http_cerver_set_headers_timeout_milliseconds (
	HttpCerver *http_cerver, const unsigned int headers_timeout
);
```

Sets the same time in milliseconds.

#### `http_cerver_set_request_timeout ()`

``` c
void http_cerver_set_request_timeout (HttpCerver *http_cerver, const unsigned int request_timeout);
```

Sets the seconds to receive the complete request. The default is 300. 0 disables it.

#### `http_cerver_set_request_timeout_milliseconds ()`

``` c
void http_cerver_set_request_timeout_milliseconds (
	HttpCerver *http_cerver, const unsigned int request_timeout
);
```

Sets the same time in milliseconds.

#### `http_cerver_set_idle_timeout_milliseconds ()`

``` c
void http_cerver_set_idle_timeout_milliseconds (
	HttpCerver *http_cerver, const unsigned int idle_timeout
);
```

Sets the most milliseconds without receiving anything. The default is 5000. Here 0 sets the default.

#### `http_cerver_set_send_timeout_milliseconds ()`

``` c
void http_cerver_set_send_timeout_milliseconds (
	HttpCerver *http_cerver, const unsigned int send_timeout
);
```

Sets the most milliseconds that a response takes to be sent, with its files. Each piece of a stream has its own. The default is 0, that uses the one of `cerver_set_send_timeout ()`.

### Limiters

Since 2.0.2. The setters ignore a `NULL`.

#### `http_cerver_limiter_create ()`

``` c
HttpLimiter *http_cerver_limiter_create (HttpCerver *http_cerver, const char *name);
```

Creates a limiter without limits. The name is for the log and the metrics. The cerver releases it. Returns `NULL` for a `NULL` argument, an empty or a repeated name, or without memory.

#### `http_limiter_set_rate ()`

``` c
void http_limiter_set_rate (
	HttpLimiter *limiter,
	const unsigned int requests, const unsigned int milliseconds, const unsigned int burst
);
```

Sets how many requests each client can do in a time, and how many of them at once. They come back one by one: with 20 in 1000 milliseconds, one every 50. A 0 in the first two removes the limit, and a burst of 0 is 1.

#### `http_limiter_set_max_concurrent ()`

``` c
void http_limiter_set_max_concurrent (HttpLimiter *limiter, const unsigned int max_concurrent);
```

Sets how many requests are handled at the same time, of all the clients. The default is 0, without a limit.

#### `http_limiter_set_max_clients ()`

``` c
void http_limiter_set_max_clients (HttpLimiter *limiter, const unsigned int max_clients);
```

Sets how many clients are remembered, with around 21 bytes for each one. The default is 65536, and 0 sets it. With more clients, the ones that would be free the soonest are forgotten and start again.

#### `http_limiter_set_key ()`

``` c
void http_limiter_set_key (HttpLimiter *limiter, const HttpLimiterKey key);
```

Sets the function that writes the key of a client, `size_t key (const HttpReceive *, const HttpRequest *, char *key)`, in a buffer of `HTTP_LIMITER_KEY_SIZE` (128) bytes. It returns its length, or 0 to not limit the rate of that request. It runs in many threads at the same time. `NULL` uses the address.

#### `http_cerver_set_limiter ()`, `http_group_set_limiter ()`, `http_endpoint_set_limiter ()`

``` c
void http_cerver_set_limiter (HttpCerver *http_cerver, HttpLimiter *limiter);
void http_group_set_limiter (HttpGroup *group, HttpLimiter *limiter);
void http_endpoint_set_limiter (HttpEndpoint *endpoint, HttpLimiter *limiter);
```

Set the limiter of every request, of a group with its subgroups, or of one endpoint, that replaces the one of its group. It is a limiter of the same cerver, and `NULL` is none.

### Responses and clients

#### `http_cerver_set_max_response_headers_size ()`

``` c
void http_cerver_set_max_response_headers_size (
	HttpCerver *http_cerver, const size_t max_response_headers_size
);
```

Sets the most bytes of the headers of a response. The default is 16384, and 0 sets it. A value out of the range is changed to the nearest one. With more than one web cerver in a process, all of them use the one of the first that started.

#### `http_cerver_set_half_close_is_gone ()`

``` c
void http_cerver_set_half_close_is_gone (HttpCerver *http_cerver, const bool half_close_is_gone);
```

Sets whether `http_receive_is_client_gone ()` takes a client that closed its side of the connection as gone. The default is `true`. See [[HTTP]].

## See also

- [[Uploads]]: the limits of the files
- [[Routes]]: a limit for one route
- [[HTTP]]: how a request is handled
- [[Configuration]]: every setter and its default
