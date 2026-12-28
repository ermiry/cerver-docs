# Running cerver in production

What to set before a web cerver of the 2.1 gets real clients: the mode, the times, the limits, TLS, the proxy, Docker, the logs and the metrics. The values of the tables are the ones of the code of the 2.1. Its [checklist](#the-list) is at the end.

## A complete service

This one has all of it. The next sections say how to choose each value. Its responses have 60 seconds to be sent, but a stop only waits 16: a download that is longer than that is cut when the service stops, and its client has to ask for it again.

<!-- example: production full -->
``` c
#include <signal.h>

#include <cerver/http/http.h>

#define SERVICE_PORT				8080
#define INTERNAL_PORT				9090
#define HEALTH_PORT					9091

#define SERVICE_THREADS				16
#define SERVICE_QUEUE				64

#define SERVICE_DRAIN_SECONDS		16
#define SERVICE_SEND_MILLISECONDS	60000

#define SERVICE_MAX_BODY_SIZE		(1 << 20)
#define SERVICE_REQUEST_SECONDS		30

static Cerver *service = NULL;

// only this: it runs in the middle of any other function
static void service_end (int signal_number) {

	(void) signal_number;

	if (service) (void) cerver_shutdown (service);

}

// GET /api/address
static void address_handler (
	const HttpReceive *http_receive, const HttpRequest *request
) {

	(void) http_response_json_msg_send (
		http_receive, HTTP_STATUS_OK, http_request_get_client_ip (request)
	);

}

// returns 0 on success, 1 on error
static u8 service_configure (Cerver *cerver) {

	HttpCerver *http_cerver = http_cerver_get (cerver);

	// the mode, the threads and what happens when all of them are busy
	cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_THREADS);
	cerver_set_thpool_n_threads (cerver, SERVICE_THREADS);
	cerver_set_thpool_queue_size (cerver, SERVICE_QUEUE);
	cerver_set_overload_policy (cerver, CERVER_OVERLOAD_POLICY_REJECT);

	// a new process can take the port at once
	cerver_set_reusable_address_flags (cerver, true);

	// the times
	cerver_set_drain_timeout (cerver, SERVICE_DRAIN_SECONDS);
	http_cerver_set_request_timeout (http_cerver, SERVICE_REQUEST_SECONDS);
	http_cerver_set_send_timeout_milliseconds (http_cerver, SERVICE_SEND_MILLISECONDS);

	// the limits
	http_cerver_set_max_body_size (http_cerver, SERVICE_MAX_BODY_SIZE);

	// the proxy that can say who the client is
	http_cerver_set_trusted_proxies (http_cerver, HTTP_TRUSTED_PROXIES_LIST);
	if (http_cerver_add_trusted_proxy (http_cerver, "127.0.0.1")) return 1;

	// the logs
	http_cerver_set_request_id (http_cerver, true);

	// the first group is the one of the admin routes: only in the internal port
	u32 internal_id = 0;
	if (cerver_listener_add (cerver, "127.0.0.1", INTERNAL_PORT, &internal_id)) return 1;

	HttpGroup *internal = http_cerver_group_create (http_cerver, "internal");
	http_group_set_listener (internal, internal_id);
	http_cerver_enable_admin_routes (http_cerver, true);

	// GET /health and GET /ready, for the same host or container
	if (http_cerver_set_health_listener (http_cerver, NULL, HEALTH_PORT)) return 1;

	HttpGroup *api = http_cerver_group_create (http_cerver, "api");
	(void) http_group_get (api, "address", address_handler);

	return 0;

}

int main (void) {

	(void) signal (SIGINT, service_end);
	(void) signal (SIGTERM, service_end);

	cerver_init ();
	cerver_log_set_format (LOG_FORMAT_JSON);

	int retval = 1;

	service = cerver_create_web ("service", SERVICE_PORT, CERVER_DEFAULT_CONNECTION_QUEUE);
	if (service) {
		// it returns when the cerver is stopped
		if (!service_configure (service)) retval = cerver_start (service);

		// a second signal can not use a cerver that is being released
		(void) signal (SIGINT, SIG_IGN);
		(void) signal (SIGTERM, SIG_IGN);

		(void) cerver_teardown (service);
	}

	cerver_end ();

	return retval;

}
```

Build it with `gcc -D_GNU_SOURCE service.c -o service -lcerver -lpthread`, see [[Building]]. The exit code is 0 only when the service started and was stopped, so what runs it can tell a wrong configuration from a normal stop.

## Which mode

| | `CERVER_HANDLER_TYPE_THREADS` | `CERVER_HANDLER_TYPE_EVENTS` |
|---|---|---|
| A connection | Has a thread of the pool from its first byte to its end | Waits in an event loop, and only has a thread while its handler runs |
| After a response | It is closed | It is kept for the next request |
| When every thread is busy | It waits in the queue; when it is full, the policy says what happens | The same, but with the policy that waits it gets a 503 after 32 seconds |
| Connections at the same time | The threads, and the ones in the queue | 16384 |
| HTTP/2 and WebSockets | Each connection keeps a thread while it is open | They do not keep a thread |

- **`CERVER_HANDLER_TYPE_THREADS`** is the mode of the 2.0. It is the one to start with when you come from it, behind a proxy and with short requests. It logs a warning when the cerver starts, because it goes away in a later 2.x.
- **`CERVER_HANDLER_TYPE_EVENTS`** is for many connections that are open at the same time: browsers without a proxy, WebSockets, slow clients. **It has not run for days with real applications yet,** so try it first with a copy of your traffic. [[Migration]] says what changes with it.
- `CERVER_HANDLER_TYPE_POLL` is not for a web service: a single thread does everything.

**The threads.** A handler has its thread until it returns, also while it waits for a database. So the threads that you need are the requests per second times the seconds that each one takes: 200 requests per second of 50 milliseconds use 10. Set about twice that number. The default is 4, too few for a handler that waits for something.

**When all of them are busy,** `CERVER_OVERLOAD_POLICY_WAIT`, the default, makes the new clients wait. `CERVER_OVERLOAD_POLICY_REJECT` answers a 503 with `Retry-After` as soon as the queue is full, by default with two places for each thread. Behind a proxy with more than one replica reject: the proxy can try another one.

## The times

| What it limits | Default | Setter |
|---|---|---|
| To receive the headers | 16 seconds | `http_cerver_set_headers_timeout ()` |
| To receive the complete request | 300 seconds | `http_cerver_set_request_timeout ()` |
| Without receiving anything | 5 seconds | `http_cerver_set_idle_timeout_milliseconds ()` |
| To send the complete response | 32 seconds | `http_cerver_set_send_timeout_milliseconds ()` |
| A connection that is kept, until its next request | 128 seconds | `http_cerver_set_keep_alive_timeout ()` |
| The handshake of TLS | 8 seconds | `tls_settings_set_handshake_timeout_milliseconds ()` |
| To end what is in progress when the cerver stops | 32 seconds, and 4 more | `cerver_set_drain_timeout ()` |

The time of a handler is not limited: give a time to each call that it makes to another service.

**The send timeout is the one to look at first.** It is for all the response, with its files, and not for each part: a client that reads without stopping is also cut when it ends. Divide your biggest response by the speed of your slowest client: 20 MB at 500 KB per second are 40 seconds, so the default cuts it. The price of a longer one is that a client that stops reading keeps its thread for that time. For big files, prefer the proxy: it takes the response quickly and sends it to the client at its speed. In a stream, each piece has its own time.

**The request timeout** is the same with what you receive: the biggest body divided by the slowest upload. With the default, a client can keep a thread for 300 seconds. Lower it when your bodies are small.

**The idle timeout** is for a client that stops in the middle of a request. In HTTP/1.1, 5 seconds are enough for almost all of them.

- **With HTTP/2 and `CERVER_HANDLER_TYPE_THREADS` they are not:** a slow client can lose the end of a download, with an error. Set a longer one, like 60000 milliseconds; [[Migration]] says when it happens.
- Keep it shorter than the drain timeout: a client that sends nothing could use all the time of the stop. So with 60 seconds also raise `cerver_set_drain_timeout ()`, and the time that [Docker waits](#stopping-and-docker).

**The keep alive** has to be longer than the one of the proxy, see [below](#behind-nginx).

## The limits

| Limit | Default | Setter |
|---|---|---|
| The body of a request | 512 MB | `http_cerver_set_max_body_size ()` |
| Each file of a multipart | 512 MB | `http_cerver_set_max_file_size ()` |
| All the headers | 64 KB | `http_cerver_set_max_header_size ()` |
| The connections of the event loops | 16384 | `cerver_set_max_connections ()` |
| The WebSockets | 1024 | `http_cerver_set_web_socket_max_connections ()` |
| The requests of each client | None | `http_cerver_set_limiter ()` |

**Lower the one of the body.** A body is kept in memory until its handler ends, so the limit says how much memory the clients can make the cerver use:

- **With `CERVER_HANDLER_TYPE_THREADS`,** only a connection with a thread sends its body: the limit times the threads. With the default and 16 threads they are 8 GB.
- **With `CERVER_HANDLER_TYPE_EVENTS`,** a body arrives without a thread, so every connection can send one at the same time: the limit times the connections, and not the threads. With the limit of 1 MB of the service above and the default of 16384 connections they are 16 GB. Lower `cerver_set_max_connections ()` too.
- **With HTTP/2,** a connection can send several bodies at the same time. By default they take about 32 MB, and the oldest one can still go on to its end, so count up to twice that for each connection; with event loops, also times the connections. A body of more than 32 MB that is kept in memory gets a 413, whatever its limit is.

Set the one of your biggest normal request, and a bigger one only in the route that needs it, with `http_endpoint_set_max_body_size ()`.

The others, and how to limit the requests of each client, are in [[HttpLimits]]. Each connection also needs a file descriptor: check `ulimit -n` where the service runs.

## TLS

With a proxy that ends TLS, the cerver does not need it: only be sure that nobody else can reach its port, with `cerver_set_bind_address ()` or with the network of the containers.

Without a proxy, or when the network between them is not yours, the cerver has its own:

<!-- example: production-tls tls -->
``` c
// returns 0 on success, 1 on error
static u8 service_configure_tls (Cerver *cerver, HttpCerver *http_cerver) {

	TlsSettings *settings = tls_settings_create ();
	if (!settings) return 1;

	if (tls_settings_add_certificate (settings, "/etc/service/chain.pem", "/etc/service/key.pem")) {
		tls_settings_delete (settings);

		return 1;
	}

	// the settings are of the cerver from here, also when it fails
	if (cerver_set_tls (cerver, settings)) return 1;

	// a certificate that is renewed is used without a restart
	cerver_tls_set_reload_watch (cerver, true, 0);

	// the port without TLS only sends the clients to the other one
	u32 plain_id = 0;
	if (cerver_listener_add (cerver, "0.0.0.0", 8081, &plain_id)) return 1;
	if (cerver_listener_disable_tls (cerver, plain_id)) return 1;
	if (http_cerver_set_https_redirect (http_cerver, plain_id, "api.example.com", 0)) return 1;

	// a day: make it longer when everything works, the browsers remember it
	return http_cerver_set_hsts (http_cerver, 86400, false, false);

}
```

- `cerver_start ()` fails with a certificate that expired, a key that is not its own or a chain that is not in order. A reload that fails keeps the previous one, and logs why.
- **Every listener uses the TLS of its cerver,** also the internal one of the metrics. Use `cerver_listener_disable_tls ()` there if what reads them does not use TLS. The health listener never has it.

## Behind nginx

<!-- example: production-nginx nginx -->
``` nginx
upstream service {
	server 127.0.0.1:8080;

	keepalive 16;
	keepalive_timeout 60s;
}

server {
	listen 80;

	client_max_body_size 1m;

	proxy_http_version 1.1;
	proxy_set_header Connection "";
	proxy_set_header Host $host;
	proxy_set_header X-Real-IP $remote_addr;
	proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

	location / {
		proxy_pass http://service;
	}

	location /ws/ {
		proxy_pass http://service;

		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection "upgrade";

		# one header here removes all of the ones above
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

		proxy_read_timeout 64s;
	}
}
```

**The address of the client.** The cerver believes `X-Forwarded-For` only when the connection comes from a trusted proxy, and by default there is none. Add only the addresses or the networks of your proxies. With `HTTP_TRUSTED_PROXIES_ALL` a client that reaches the cerver can choose its own address. See [[HttpSecurity]].

**A `location` with its own `proxy_set_header` does not have the ones of its `server`.** Not one of them: with only `Upgrade` and `Connection`, the cerver does not get `X-Forwarded-For` nor the `Host` of the client. There is no error in any log, but all of the clients have the address of the proxy: they share a limit for each client, and your logs say the same address for everybody. Write them all again in that `location`.

**The keep alive.** When the cerver keeps its connections, it has to wait longer than the proxy: the proxy has to be the one that closes them. If not, it can send a request through a connection that the cerver is closing, and answer a 502. The 128 seconds of the cerver are more than the 60 of the `keepalive_timeout` of an `upstream`. The same with the requests of a connection: 1024 in the cerver by default, so use less in `keepalive_requests`. With `CERVER_HANDLER_TYPE_THREADS` each connection is closed after its response, and it does not matter.

**The other values of the two:** `client_max_body_size` like the biggest body of the cerver, or nginx answers the 413 by itself; `proxy_read_timeout`, 60 seconds by default, longer than your slowest handler; and for a WebSocket longer than its pings, that are every 32 seconds by default.

## Stopping, and Docker

`cerver_shutdown ()` stops accepting clients, and `cerver_teardown ()` waits for the requests in progress. So a stop takes as long as they do, and at most **the drain timeout and 4 seconds more**. With the default they are 36 seconds.

**Docker waits 10 seconds,** and then it kills the process with the requests that it had. Give it more than the cerver takes:

``` yaml
services:
  service:
    image: example/service
    command: ["/usr/local/bin/service"]
    restart: unless-stopped
    stop_grace_period: 30s
    healthcheck:
      test: ["CMD", "curl", "-fs", "http://127.0.0.1:9091/health"]
```

- **Choose the drain timeout first:** a little longer than your slowest normal request. Then `stop_grace_period` with at least 10 seconds more: 16 in the service above, and 30 here. In Kubernetes it is `terminationGracePeriodSeconds`, 30 by default.
- **The `healthcheck` runs inside of the container,** so its image needs `curl`, or another program that can ask for `/health`.
- **The process has to get the signal.** With `command: /usr/local/bin/service` in a script or in a shell, `SIGTERM` can go to the shell and never reach the service: use the form with brackets, and `exec` in a script.
- Without a handler for `SIGTERM` the process ends at once, or never when it is the first one of its container. The service above has it.
- A drain timeout of 0 waits forever. Do not use it with something that kills the process.
- After the drain timeout the requests in the queue are rejected, and in the last second the responses that a client is not reading are cancelled. A handler that does not return is not interrupted: the process ends without waiting for it anymore.

**Health and ready.** `GET /health` says that the process is alive, and `GET /ready` that it can take a request: it is a 503 when a pool is full or the cerver is stopping. Use the first one to restart a container, and the second one to choose where to send the traffic. If you restart what is not ready, a service that is only busy is restarted when it has more work. The health listener has its own thread, so it also answers when every thread of the pool is busy.

In a container, `127.0.0.1` is only the container. The internal port of the metrics has to listen in an address that Prometheus can reach, like `0.0.0.0`, and that port is not published.

## Logs and metrics

- **`cerver_log_set_format (LOG_FORMAT_JSON)`** writes one JSON for each line. Call it before the cerver is created.
- **`http_cerver_set_request_id ()`** gives an id to each request, or keeps the one of the proxy. `http_cerver_set_trace_context ()` reads the `traceparent` of your traces.
- Do not log bodies, tokens nor passwords.
- **The metrics** are in `GET /internal/cerver/metrics` of the service above, in the format of Prometheus. They say how your service works, so never in a public port without authentication. See [[HttpAdmin]].

What to look at first:

| Metric | What it tells |
|---|---|
| `cerver_thpool_queued`, `cerver_thpool_wait_seconds` | The connections that wait for a thread, and for how long: when they grow, there are not enough threads, or a handler is slow |
| `cerver_thpool_rejected_total` | The ones that did not have a place in the queue |
| `cerver_http_request_duration_seconds` | The time of the requests of each endpoint |
| `cerver_http_responses_total` | The responses by status: look at the 500 and the 503 |
| `cerver_http_requests_timeout_total` | The 408: a client that is slow, or a time that is too short |
| `cerver_http_failed_responses_total` | The responses that were not sent completely: a client that left, or a send timeout that is too short |

## The list

Before you open a service to its clients:

- [ ] The mode is chosen, and there are enough threads for the slowest hour.
- [ ] The biggest response arrives in the send timeout with a slow client.
- [ ] The biggest body is set, and it is not 512 MB.
- [ ] TLS is in the proxy or in the cerver, and nobody can reach the port behind the proxy.
- [ ] Two clients have two addresses in the logs, in every `location` of the proxy.
- [ ] The cerver keeps its connections longer than the proxy.
- [ ] `SIGTERM` reaches the process, and `docker stop` ends with the code 0, also with a request in progress.
- [ ] `stop_grace_period` is longer than the drain timeout and 4 seconds.
- [ ] The metrics and the other admin routes are not in the public port.
- [ ] `/health` restarts, and `/ready` chooses the traffic.
- [ ] The log has no warnings when the service starts, except the ones that you know.

## See also

- [[HttpLimits]], [[HttpSecurity]], [[HttpAdmin]] and [[HttpAuth]]
- [[Lifecycle]]: every step of the life of a cerver
- [[Migration]]: what changes from the 2.0 to the 2.1
