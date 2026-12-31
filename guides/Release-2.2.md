# Release 2.2

The 2.2 is about the requests that take time. A handler can answer later without keeping a thread, a page can get what happens when it happens, and a request can leave work for after its response. All of it is optional. An application that uses none of it has to be built again, and some answers and stops change: read [what changes](#what-changes-when-you-update) first.

## What it has

| | What it is for | Starts with |
|---|---|---|
| **Deferred responses** | A handler that waits for something else (a report, another service) returns, and any thread answers later | `http_receive_defer_with ()` |
| **Live events** | A page opens a stream (Server-Sent Events, an `EventSource` in the browser) and gets the events of its channels | `http_event_stream_open ()` |
| **Works after the response** | What the client does not have to wait for, like a notice or a counter | `http_receive_after ()` |

## How to enable it

There is nothing to enable in the library. The live events need the event loop, and the deferred responses only free their thread with it:

<!-- example: 22-enable statements -->
``` c
cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_EVENTS);
```

| | With `CERVER_HANDLER_TYPE_EVENTS` | With the other types |
|---|---|---|
| Deferred responses | The request waits without a thread | They work, but the thread of the handler waits until the request is completed |
| Live events | They work | `http_event_stream_open ()` returns `NULL` |
| Works after the response | They work | They work |

If you do not use the event loop yet, read what it changes in [[Migration]] first.

## A complete example

A service of orders with the three of them. `GET /report` is answered by another thread, `GET /events` tells each new order, and `POST /orders` leaves a notice for after its response.

<!-- example: 22-orders full -->
``` c
#include <pthread.h>
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#include <cerver/version.h>

#include <cerver/core/cerver.h>
#include <cerver/core/end.h>
#include <cerver/core/start.h>
#include <cerver/handler/handler.h>

#include <cerver/http/events.h>
#include <cerver/http/core/after.h>
#include <cerver/http/core/handler.h>
#include <cerver/http/core/http.h>
#include <cerver/http/core/limits.h>
#include <cerver/http/requests/request.h>
#include <cerver/http/responses/response.h>
#include <cerver/http/routes/tree.h>

#include <cerver/utils/log.h>

#define ORDERS_CHANNEL			"orders"
#define ORDER_TEXT_SIZE			64

static Cerver *cerver = NULL;

// it takes the place of a database
static unsigned long last_order = 0;
static pthread_mutex_t orders_mutex = PTHREAD_MUTEX_INITIALIZER;

static void end (int signal_number) {

	(void) signal_number;

	if (cerver) (void) cerver_shutdown (cerver);

}

typedef struct Report {

	const HttpReceive *http_receive;
	bool cancelled;
	int references;

} Report;

// the thread of the report and the request use it, the last one releases it
static void report_release (void *report_ptr) {

	Report *report = (Report *) report_ptr;

	if (!__atomic_sub_fetch (&report->references, 1, __ATOMIC_ACQ_REL)) free (report);

}

// nobody waits for the report anymore: only tell its thread, that still completes the request
static void report_abandoned (const HttpDeferredAbandon reason, void *report_ptr) {

	(void) reason;

	__atomic_store_n (&((Report *) report_ptr)->cancelled, true, __ATOMIC_RELEASE);

}

static void *report_make (void *report_ptr) {

	Report *report = (Report *) report_ptr;

	// what takes time
	(void) sleep (1);

	if (!__atomic_load_n (&report->cancelled, __ATOMIC_ACQUIRE)) {
		(void) http_response_json_msg_send (report->http_receive, HTTP_STATUS_OK, "The report is ready!");
	}

	// always, and only once: the receive is not valid after it
	(void) http_receive_complete (report->http_receive);

	report_release (report);

	return NULL;

}

// GET /report
static void report_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	Report *report = (Report *) calloc (1, sizeof (Report));
	if (report) {
		report->http_receive = http_receive;
		report->references = 2;
	}

	if (!report || http_receive_defer_with (http_receive, report_abandoned, report, report_release)) {
		// it was not deferred: it is answered here, and the report is still ours
		free (report);

		(void) http_response_json_error_send (http_receive, HTTP_STATUS_SERVICE_UNAVAILABLE, "Try again later!");
	}

	else {
		pthread_t thread;
		if (!pthread_create (&thread, NULL, report_make, report)) (void) pthread_detach (thread);

		else {
			(void) http_response_json_error_send (http_receive, HTTP_STATUS_SERVICE_UNAVAILABLE, "Try again later!");
			(void) http_receive_complete (http_receive);

			report_release (report);
		}
	}

}

static unsigned long order_last (void) {

	(void) pthread_mutex_lock (&orders_mutex);
	const unsigned long last = last_order;
	(void) pthread_mutex_unlock (&orders_mutex);

	return last;

}

// sends the orders after the last one that the client got; waits for it when its queue is full
static bool orders_send_missed (HttpEventStream *stream) {

	const char *last_id = http_event_stream_get_last_id (stream);

	const unsigned long last = order_last ();
	unsigned long order = last_id ? strtoul (last_id, NULL, 10) : last;

	HttpEventSend result = HTTP_EVENT_SEND_TAKEN;
	while ((result == HTTP_EVENT_SEND_TAKEN) && (order < last)) {
		order += 1;

		char id[ORDER_TEXT_SIZE] = { 0 };
		(void) snprintf (id, ORDER_TEXT_SIZE, "%lu", order);

		const HttpEvent event = { .name = "order", .id = id, .data = id, .length = strlen (id) };

		result = http_event_stream_send (stream, &event);
		while ((result == HTTP_EVENT_SEND_FULL) && !http_event_stream_wait (stream, 10000)) {
			result = http_event_stream_send (stream, &event);
		}
	}

	return result == HTTP_EVENT_SEND_TAKEN;

}

// GET /events
static void events_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	HttpEventStream *stream = http_event_stream_open (http_receive);
	if (stream) {
		// this order loses nothing: join the channel, send what the client missed, and then it is ready
		if (http_event_stream_join (stream, ORDERS_CHANNEL) || !orders_send_missed (stream)) {
			http_event_stream_close (stream);
		}

		else (void) http_event_stream_ready (stream);
	}

	else {
		(void) http_response_json_error_send (http_receive, HTTP_STATUS_SERVICE_UNAVAILABLE, "Try again later!");
	}

}

static void notice_send (void *order_ptr) {

	// what takes time, and nobody waits for
	(void) sleep (1);

	cerver_log_success ("The notice of the order %lu was sent!", *(unsigned long *) order_ptr);

}

// POST /orders
static void order_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	char id[ORDER_TEXT_SIZE] = { 0 };

	// first it is saved and then it is published, both inside of the mutex: the events have the order of their ids
	(void) pthread_mutex_lock (&orders_mutex);

	last_order += 1;
	const unsigned long order = last_order;
	(void) snprintf (id, ORDER_TEXT_SIZE, "%lu", order);

	const HttpEvent event = { .name = "order", .id = id, .data = id, .length = strlen (id) };
	(void) http_cerver_events_publish (http_receive->http_cerver, ORDERS_CHANNEL, &event, NULL);

	(void) pthread_mutex_unlock (&orders_mutex);

	// the work gets a copy of what it needs: its request does not exist when it runs
	unsigned long *notice = (unsigned long *) malloc (sizeof (unsigned long));
	if (notice) {
		*notice = order;

		// a work that was not taken leaves its data here
		if (http_receive_after (http_receive, notice_send, free, notice)) free (notice);
	}

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "The order was created!");

}

int main (void) {

	(void) signal (SIGINT, end);
	(void) signal (SIGTERM, end);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	cerver = cerver_create_web ("orders", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (cerver) {
		cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_EVENTS);
		cerver_set_thpool_n_threads (cerver, 2);
		cerver_set_reusable_address_flags (cerver, true);

		HttpCerver *http_cerver = (HttpCerver *) cerver->cerver_data;

		// a report that takes more than 5 seconds is answered with 503
		http_cerver_set_deferred_timeout (http_cerver, 5000);

		HttpGroup *root = http_cerver_group_create (http_cerver, "");
		(void) http_group_get (root, "report", report_handler);
		(void) http_group_get (root, "events", events_handler);
		(void) http_group_post (root, "orders", order_handler);

		if (cerver_start (cerver)) cerver_log_error ("Failed to start the cerver!");

		(void) cerver_teardown (cerver);
	}

	cerver_end ();

	return 0;

}
```

Try it with two terminals:

``` bash
curl -N http://localhost:8080/events          # stays open, and shows each order
curl -X POST http://localhost:8080/orders     # answers at once, its notice is sent a second later
curl http://localhost:8080/report             # answers after a second, without a thread that waits in the pool
```

In a page:

``` js
const events = new EventSource ("/events");
events.addEventListener ("order", (event) => console.log ("order", event.data));
```

The browser connects again by itself and says the last id that it got, so the handler sends what is missing.

## Defaults

| What | Default | Change it with |
|---|---|---|
| Time of a deferred request to be completed | 60 seconds | `http_cerver_set_deferred_timeout ()`, in milliseconds |
| Streams of live events at the same time | 1024 | `http_cerver_set_events_limits ()` |
| Bytes that wait for each client of a stream | 65536 | the same |
| Time without events before a comment keeps the stream alive | 15 seconds | the same |
| Life of a stream, before its client connects again | 1 hour, or up to a tenth less | the same |
| Time that a stream has to call `http_event_stream_ready ()` | 30 seconds | fixed |
| Channels of a stream | 16 at most | fixed |
| Threads of the works after the responses | 2, that start with the first work | `http_cerver_set_after_pool ()` |
| Works that can wait | 1024 | the same |
| Works of a request | 8 at most | fixed |

## What changes when you update

This is what changes from the 2.1.5. From an older 2.1, read also the changes of each 2.1.N in [`incompatibilities.md`](https://github.com/ermiry/cerver/blob/master/incompatibilities.md).

- **Build again** everything that includes the headers of cerver, with its shared libraries and its bindings: `HttpReceive`, `HttpCerver` and `Socket` have new fields. No function changed its signature.
- **A cerver that stops waits for more things:** its deferred requests and its works after the responses have the time of the drain (`cerver_set_drain_timeout ()`), and its streams are closed first. An application that uses none of them stops like before.
- **A response that cerver compresses keeps its connection in HTTP/1.1.** It was sent with `Connection: close` before. A client that reads until the connection ends has to use the `Content-Length`.
- **An authentication handler that sends a response ends the connection in HTTP/1.1,** also when it accepts the request, and the response says `Connection: close`.
- **A response never has a `Transfer-Encoding` and a `Content-Length` together.** When a handler sets both, only one is sent.
- **With `CERVER_HANDLER_TYPE_POLL`, a client that asks and does not read loses its connection after one second,** and not after the 32 seconds of the send timeout. With any handler type it also applies while a connection waits to authenticate. `cerver_set_poll_send_timeout_milliseconds ()` changes it, and 0 is the behavior of before.
- **A connection of HTTP/2 waits for a slow client to read the end of its responses** when it has 16 KB or more left, instead of 128 milliseconds: up to the send timeout with threads, and up to 256 seconds with the event loop.
- **There are new series in the metrics:** `cerver_http_deferred*`, `cerver_events_*` and `cerver_http_after*`.
- **A stream counts as a connection** of `cerver_set_max_connections ()` and uses a file descriptor. It is not in the statistics of its route.

### In 2.2.1, 2.2.2 and 2.2.3

Use the last 2.2.N. What each one changed:

- **2.2.1:** a response says `Connection: close` when its connection ends after it because the cerver is stopping, or because it is a stream for an HTTP/1.0 client. The connection was already closed, but nothing said it.
- **2.2.2:** an event loop that is very late does not close a new connection whose first data it has not read yet.
- **2.2.3:** with the event loop, the messages of a WebSocket with compression that wait for its methods have a limit for each connection, so the cerver uses less memory. Update if you use both.

The complete list is in [`incompatibilities.md`](https://github.com/ermiry/cerver/blob/master/incompatibilities.md).

## Common errors

- **A deferred request that is never completed.** Call `http_receive_complete ()` once for each one, also when its client left or its time ended. The 503 of the timeout answers the client, but the memory waits for that call, and a cerver that stops with one of them does not release its memory.
- **Using the request after `http_receive_complete ()`.** Neither the receive nor the request are valid after it.
- **Waiting in the notice of an abandoned request.** It runs in a thread that serves other clients: set a flag and return, like `report_abandoned ()`.
- **Naming a channel with a value of the request.** The channel is what separates the clients. Make its name with what the session says, like its organization, or a client can listen to the events of another one.
- **Sending what was missed before joining the channel.** An event that is published between both is lost. The order is join, send, ready. An event can arrive twice: its id tells.
- **Expecting cerver to keep the events.** It does not: the application saves them, and sends the ones after `http_event_stream_get_last_id ()`.
- **Publishing a long burst.** Who publishes does not wait for the clients, so a client whose queue gets full is closed and has to connect again. Pause between the events, or raise the bytes that can wait.
- **Many copies of the service.** A channel is of one process: each copy has to publish the event to its own clients.
- **Leaving in `http_receive_after ()` something that can not be lost.** The works live in memory and end with the process. Save it in a queue outside of the process before the response.

## See also

- [[Migration]]: how to update from each version
- [[Release-2.3]]: the next version
- [[Lifecycle]]: how a cerver stops
