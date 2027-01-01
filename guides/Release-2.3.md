# Release 2.3

The 2.3 is about the hard moments of a service: a restart, and more requests than it can handle. A cerver can tell that it is leaving before it closes its port, and it can answer 503 in time to what it can not run instead of answering everything late.

## What it has

| | What it is for | Starts with |
|---|---|---|
| **A stop in two steps** | A balancer takes the cerver out before its port closes | `cerver_set_stop_delay ()` |
| **The time of a request** | A handler knows how much time it has left | `http_endpoint_set_timeout ()`, `http_group_set_timeout ()` |
| **A limit to the wait** | A request that waited too long for a thread gets a 503, and its handler does not run | `http_cerver_set_queue_timeout ()`, `http_pool_set_queue_timeout ()`, `http_pool_set_max_parked ()` |
| **A thread for the admin routes** | The metrics answer when every other thread is busy | by itself, with the event loop |
| **The connections that wait in a stop** | The ones that already arrived are answered instead of reset | by itself |

## How to enable it

The stop delay also works with `CERVER_HANDLER_TYPE_THREADS`. The limits to the wait need the event loop, because the other types have no queue of requests:

<!-- example: 23-enable statements -->
``` c
cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_EVENTS);

// 2 seconds between the request to stop and the stop
cerver_set_stop_delay (cerver, 2000);

// a request that waits more than half a second for a thread gets a 503
http_cerver_set_queue_timeout (http_cerver, 500);
```

## A complete example

<!-- example: 23-reports full -->
``` c
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <unistd.h>

#include <cerver/version.h>

#include <cerver/core/cerver.h>
#include <cerver/core/end.h>
#include <cerver/core/start.h>
#include <cerver/handler/handler.h>

#include <cerver/http/core/admin.h>
#include <cerver/http/core/handler.h>
#include <cerver/http/core/http.h>
#include <cerver/http/core/pool.h>
#include <cerver/http/core/routes.h>
#include <cerver/http/requests/request.h>
#include <cerver/http/responses/response.h>
#include <cerver/http/routes/tree.h>

#include <cerver/utils/log.h>

#define MESSAGE_SIZE			128

static Cerver *cerver = NULL;

// the first signal starts the delay, a second one stops the cerver at once
static void end (int signal_number) {

	(void) signal_number;

	if (cerver) (void) cerver_shutdown (cerver);

}

// GET /
static void main_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, "It works!");

}

// GET /report
static void report_handler (const HttpReceive *http_receive, const HttpRequest *request) {

	(void) request;

	// what is left of the 3 seconds of the endpoint, without what the request waited for a thread
	const u64 left = http_receive_get_time_left (http_receive);

	if (left < 1000) {
		(void) http_response_json_error_send (http_receive, HTTP_STATUS_SERVICE_UNAVAILABLE, "No time for the report!");
	}

	else {
		// what takes time: give to a database or to another service only the time that is left
		(void) sleep (1);

		char message[MESSAGE_SIZE] = { 0 };
		(void) snprintf (message, MESSAGE_SIZE, "The report had %lu ms", (unsigned long) left);

		(void) http_response_json_msg_send (http_receive, HTTP_STATUS_OK, message);
	}

}

int main (void) {

	(void) signal (SIGINT, end);
	(void) signal (SIGTERM, end);
	(void) signal (SIGPIPE, SIG_IGN);

	cerver_init ();

	cerver = cerver_create_web ("reports", 8080, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (cerver) {
		cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_EVENTS);
		cerver_set_thpool_n_threads (cerver, 2);
		cerver_set_reusable_address_flags (cerver, true);

		cerver_set_stop_delay (cerver, 2000);

		HttpCerver *http_cerver = (HttpCerver *) cerver->cerver_data;

		// GET /ready answers 503 as soon as the cerver is asked to stop
		http_cerver_set_ready_route (http_cerver, "/ready");

		// GET /cerver/metrics, open to everyone here: in a real service use
		// http_cerver_enable_admin_routes_authentication (), or close /cerver in the proxy
		http_cerver_enable_admin_routes (http_cerver, true);

		http_cerver_set_queue_timeout (http_cerver, 500);

		HttpGroup *root = http_cerver_group_create (http_cerver, "");
		(void) http_group_get (root, "", main_handler);

		HttpEndpoint *report = http_group_get (root, "report", report_handler);
		http_endpoint_set_timeout (report, 3000);

		// it returns when the delay and the drain end
		if (cerver_start (cerver)) cerver_log_error ("Failed to start the cerver!");

		(void) cerver_teardown (cerver);
	}

	cerver_end ();

	return 0;

}
```

Ask for more than its two threads can do, and stop it:

``` bash
# two of them get their report, the others a 503 with a Retry-After
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8080/report & done; wait

kill -TERM <pid>
curl -i http://localhost:8080/ready     # 503: a balancer stops sending requests
curl -i http://localhost:8080/          # 200, with Connection: close
```

## Restart behind a balancer

With two copies of a service, restart them one at a time:

1. The copy gets the signal. Its ready route answers 503, each connection of HTTP/1.1 is closed after its next response, and each one of HTTP/2 gets its `GOAWAY`. **Its port is still open** and it still answers.
2. The delay ends, the port closes, and what is in progress ends in the time of the drain.
3. The new copy starts. Go on with the next one when its ready route answers 200.

- A balancer that asks the ready route needs a delay longer than its check interval.
- The open source nginx does not ask it. It needs a delay long enough for every connection that it keeps to get a request, or longer than the `keepalive_timeout` of its upstream.
- **Give the container enough time:** Docker kills it after 10 seconds. `stop_grace_period` has to be longer than the delay, the drain (32 seconds by default) and its 4 seconds of grace together.

The complete guide, with the configuration of nginx, is [`rolling-restart.md`](https://github.com/ermiry/cerver/blob/master/rolling-restart.md).

## Defaults

| What | Default | Change it with |
|---|---|---|
| Stop delay | 0, the cerver stops at once | `cerver_set_stop_delay ()`, in milliseconds |
| Time to accept the connections that already wait when the cerver stops | 250 milliseconds at most | `cerver_set_stop_accept_timeout ()`, 0 for none |
| Time of the requests of an endpoint | none | `http_endpoint_set_timeout ()`, `http_group_set_timeout ()`, in milliseconds |
| Time that a request can wait for a thread | none | `http_cerver_set_queue_timeout ()`, or `http_pool_set_queue_timeout ()` for one pool, in milliseconds |
| Requests that wait in the loops for a place in the queue of a pool | no limit | `http_pool_set_max_parked ()` |
| Threads of the pool `admin` | 1 | create a pool with the name `HTTP_POOL_ADMIN_NAME` |
| `Retry-After` of the 503 of a request that can not run | 1, 2 or 3 seconds, in turns | fixed |

## What changes when you update

- **Build again** everything that includes the headers of cerver, with its shared libraries and its bindings: `Cerver`, `HttpCerver`, `HttpReceive`, `HttpRouteSettings` and `HttpRouteStats` have new fields. No function changed its signature.
- **With the event loop and the admin routes there is one thread more,** the pool `admin`. An application that already has a pool with that name gives its own to them.
- **The `Retry-After` of the 503** was always 1 in HTTP/1.1 and HTTP/2 did not have it. With the event loop it is 1, 2 or 3 in both, so the clients do not come back together.
- **The port can stay open a moment after the request to stop,** up to 250 milliseconds, or 500 with threads when the connections do not stop coming. With `cerver_set_stop_accept_timeout (cerver, 0)` it closes at once, like before.
- **A client that connects at the exact moment of the close waits about a second.** For about a millisecond before the port closes, the kernel ignores the new connections instead of resetting them. The client tries again by itself, and finds the port closed or the next process.
- **Another `cerver_shutdown ()` ends that time.** To end a cerver, call `cerver_shutdown ()` from any thread, a handler or a signal handler. Wait until `cerver_start ()` returns, and then call `cerver_teardown ()`. When `cerver_start ()` runs in a thread of its own, join that thread before the teardown.
- **A client that sends a file to a cerver without files loses its connection,** after a `CERVER_ERROR_SEND_FILE`. This is the protocol of cerver, not HTTP.
- **There are new series in the metrics:** `cerver_http_pool_expired_total`, `cerver_http_pool_expired_gone_total` and `cerver_http_requests_unavailable_total`.

The complete list is in [`incompatibilities.md`](https://github.com/ermiry/cerver/blob/master/incompatibilities.md).

## Common errors

- **Expecting the port to be closed after `cerver_shutdown ()`.** With a stop delay the first call only starts it: wait for `cerver_start ()` to return. A second call, like a second `SIGTERM`, ends the delay.
- **A signal of the application that stops the cerver.** Any signal with a handler that interrupts `cerver_start ()` is a request to stop, like before, also a `SIGUSR1`. With a delay, it starts it.
- **Expecting the time of an endpoint to interrupt its handler.** It never does. It stops the requests that did not start, and the handler asks how much is left with `http_receive_get_time_left ()`.
- **Comparing the time left with 0 when the endpoint has no time.** It is `HTTP_NO_DEADLINE` then, not 0.
- **Expecting the 503 at the exact millisecond.** The wait is checked when a thread takes the request: while every thread is busy, nobody is answered.
- **Setting the limits without the event loop.** They do nothing with the other handler types.
- **A delay longer than what the container waits.** The process is killed in the middle of its drain.

## See also

- [[Migration]]: how to update from each version
- [[Release-2.2]]: the version before
- [[HttpLimits]]: the other limits of an HTTP cerver
- [[Lifecycle]]: how a cerver stops
