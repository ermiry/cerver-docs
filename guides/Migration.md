# Migration

What changes for an application that moves from cerver 1.7 to 1.8, from 1.8 to 1.8.1, from 1.8.1 to 1.8.2, from 1.8.2 to 1.9, from 1.9 to 1.9.5, from 1.9.5 to 1.9.6, from 1.9.6 to 1.9.10, from 1.9 to 2.0, between the releases of the 2.0, from 2.0 to 2.1, from 2.1 to 2.1.5, from 2.1 to 2.2, from 2.2 to 2.3, and from 2.3 to 2.4. The complete list of every beta, with the details of each change, is [`incompatibilities.md`](https://github.com/ermiry/cerver/blob/master/incompatibilities.md) in the repository.

## From 1.7 to 1.8

### The protocol

**A 1.8 does not talk with a 1.7**: clients, cervers, services and balancers are updated together.

- The header is 32 bytes in network byte order, written field by field (`PACKET_HEADER_SIZE`); `sizeof (PacketHeader)` is not its size on the wire anymore. It carries the protocol id and version of the sender, a `format`, `flags` and a `route_id` (see [[Protocol]]).
- The objects of cerver are CBOR objects of the [[Serializer]]: the info of a cerver is a `CerverSummary`, the session token a `SessionToken`, the errors an `ErrorMessage`, the file headers a `FileHeader`, and the game requests and answers the lobby objects. `SCerver`, `SToken`, `SError`, `SLobby`, `SGameSettings` and the `SString*` types were removed.
- The session token has its own auth request types, `AUTH_PACKET_TYPE_CLIENT_TOKEN` and `ADMIN_TOKEN`, set with `connection_set_auth_token ()`.
- A service behind a balancer answers with the `route_id` of the request (`packet_set_route_id ()`).

### Memory

- **Connections, sockets, clients, receives and packets are recycled**: a pointer to one of them is never valid after it was deleted, even when it still points to readable memory. Their stats, locks and conditions live inside them and must not be freed nor replaced.
- A `Packet` and its data are released with `packet_delete ()`; `packet_delete ()` calls the `release` of the packet first, so a packet filled by hand has it as `NULL`.

### Threads

- The handler threads are joinable and the teardowns join them: a handler that never returns blocks the teardown.
- The teardowns wait for the events that run in their own threads and drain the work in progress, with a timeout and a grace (see [[Lifecycle]]).
- Only `CERVER_HANDLER_TYPE_THREADS` creates the thpool; `thpool_add_work ()` fails with a full queue, and the overload policy decides what a full cerver does.
- `Pool`, `JobQueue`, `Worker` and the managers were rewritten: priorities, waits with timeouts, joinable workers, and `WorkerManager` (see [[Jobs]], [[Workers]], [[Managers]]).
- Every thread of cerver blocks `SIGINT` and `SIGTERM`; a signal that interrupts a receive (`EINTR`) does not end its connection.

### Network

- IPv4 and IPv6: `cerver_set_bind_address ()`, dual stack by default (`cerver_set_ipv6_only ()`), zones, and clients that try every address of a host (see [[Network]] and [[Connections]]).
- Every send uses `MSG_NOSIGNAL` and has a deadline: a full socket waits up to the send timeout instead of failing at once.
- UDP works, with peers, authentication with a token in each datagram, sessions and protection against amplification (see [[UDP]]).
- `MAX_UDP_PACKET_SIZE` is 65507, the default biggest packet of TCP too.

### API

- New: handlers by request type, request stats, `cerver_set_poll_fds ()`, the `BALANCER_TYPE_CUSTOM` balancer, `system.h`, `histogram.h`, `serializer.h`, `freelist.h`, `arena.h`.
- Removed or renamed: `cerver_sockets_pool_push`, `_pop` and `receive_handle_reset ()`; `ELEM_AT` is `ARRAY_ELEM_AT`; `isRunning` is `running`; `sock_set_reusable ()` no longer sets `SO_REUSEPORT`; `CERVER_DEFAULT_SOCKET_RECV_TIMEOUT` is `CERVER_DEFAULT_SOCKET_RECEIVE_TIMEOUT`.
- The functions with a format (`cerver_log* ()`, `str_create ()`, `c_string_create ()`, `thread_set_name ()`) are checked by the compiler: a `%ld` with a `u64` does not build with `WERROR=1`.
- Game: the lobbies have references and a recursive lock, `lobby_poll`, the update every frame, and only the owner inits, starts and destroys a game (see [[Game]]).

## From 1.8 to 1.8.1

The protocol does not change: a 1.8.1 talks with a 1.8.

- **The default session ids** are 64 hex characters of random bytes of the kernel; they were the hash of the time, and could be guessed.
- **A cerver that failed to start** is released with `cerver_teardown ()`; the examples no longer call the private `cerver_delete ()`.
- **The data of an authentication** (`AuthData.data`) becomes the data of the new client, or is released with its `delete_data`; an authenticate method that released it by itself must stop doing it.
- **The data of a handler** (`handler_set_data_delete ()`) is also released when the handler never had a thread, like a direct handler.
- **Events and errors with `drop_after_trigger`**: their arguments are released by the `*_data_delete ()` of their only trigger, not by the unregister. `CerverEventData` and `ClientEventData` have a new `owns_action_args`, and `CerverErrorEventData` and `ClientErrorData` a new `delete_action_args` and `owns_action_args` (ABI).
- **New events:** `CLIENT_EVENT_CERVER_INFO`, `CLIENT_EVENT_CERVER_TEARDOWN` and `CERVER_EVENT_ON_HOLD_DISCONNECTED` are triggered; a cerver that ends tells its clients before it shuts their connections down, and a client that gets it no longer stops all of its connections.
- **Stricter setters:** `cerver_set_multiple_handlers ()` with 0 or twice, `cerver_handlers_add ()` with an id out of range or repeated, `cerver_set_welcome_msg ()` with `NULL`, and the registers of events and errors with a type out of range are errors; the receive buffer sizes, the biggest packet and the poll of the admins ignore 0; `cerver_set_sessions ()` with `NULL` uses the default generator.
- **`connection_send_packet ()`** deletes a packet that it can not queue.
- **`file_read ()`** gives the bytes that it read, and takes a `NULL` size.
- **`c_string_concat_safe ()`** takes a `char *` destination (it was `const char *`).

## From 1.8.1 to 1.8.2

The protocol and the ABI do not change: a 1.8.2 talks with a 1.8.1, and a program built with the 1.8.1 runs with it.

- **The base64 macros** take their argument in parentheses: `base64_decode_len (size + 1)` is now the length of `size + 1` characters.
- **`va_copy`** always comes from `<stdarg.h>`, that `config.h` includes.
- **`cerver_udp_peers_count ()`**: a peer that it does not count anymore is already out of the stats of the cerver.
- **New:** the canonical base64url of [[Base64]] and `CERVER_HIDDEN` (see [[Configuration]]).

## From 1.8.2 to 1.9

The protocol does not change: a 1.9 talks with a 1.8.2. Every include and some structs do, so a program is built again.

### Building

- **Every header changes its path:** the headers are in folders by module (`core/`, `admin/`, `auth/`, `client/`, `connection/`, `files/`, `handler/`, `load/`, `network/`, `packets/`, `system/`), e.g. `cerver/client.h` is `cerver/client/client.h` and `cerver/socket.h` is `cerver/network/socket.h`; `cerver/config.h` and `cerver/version.h` stay on top. A big header is split in parts that its main header does not include (`cerver_start ()` is in `cerver/core/start.h`), and `<cerver/cerver.h>` is the umbrella that includes them all.
- **A program is built with `-D _GNU_SOURCE`:** `config.h` stops the build with an `#error` without it (gcc and clang do not define it, g++ does). See [[Building]].
- **The functions with `_by_` are named with `_with_`:** `client_get_with_sock_fd ()`, `lobby_search_with_id ()`, `dlist_remove_with_condition ()`, `files_image_get_type_with_extension ()` and the others.
- The license is Apache-2.0.

### Behaviour

- **A send that times out ends its connection:** a peer that does not read in all the send timeout gets a part of a packet, so its socket is shut down; the next sends fail at once with `EPIPE` (see [[Sockets]]).
- **A cerver accepts 1 admin by default:** a second one is rejected unless `admin_cerver_set_max_admins ()` raises the limit (0 is no limit); the admins have their own `admin_cerver_set_check_packets ()` (see [[Admin]]).
- **The setters free what they replace:** `cerver_set_app_handlers ()`, `cerver_set_custom_handler ()`, the ones of the admin and of the client, and `connection_set_received_data ()` delete the handler or the data that they replace when it is a different one; a program that deleted the old one deletes it twice.
- **An upload without an uploads path is rejected:** the client gets a `CERVER_ERROR_SEND_FILE` and its connection is ended (see [[Files]]). A file whose receive fails is removed.
- **The arguments of events and errors are shared** with the data of each trigger: an action that is replaced or unregistered while a trigger still runs keeps its arguments until that trigger deletes its data (see [[Events]]).
- **`cerver_shutdown ()`** stops with a pipe (`Cerver::stop_pipe`), async-signal-safe without `CERVER_DEBUG`, and since 1.9.4 also with it (see [[Lifecycle]]).
- `str_set ()` grows a string of `str_new ()`, and `str_split ()` of a string without the delimiter gives the whole string; `files_create_dir ()` of a directory that exists returns 0; `file_n_read ()` sets `n_read`; a BMP is found by its bytes; `job_queue_request ()` takes several threads at the same time.

### API

- **New:** `cerver/crypto/random.h`, `c_string_copy_bounded ()`, `dlist_get_apply ()`, `htab_get_apply ()`, `avl_get_node_data_apply ()`, `lobby_get_reference ()`, `lobby_search_with_id_reference ()`, `timer_get_gmt_time_r ()`, `timer_get_local_time_r ()` and `thpool_has_queued ()`.
- **Deprecated** (with `DEPRECATED ()`, they go away in the 3.0): `cerver_set_sockets_pool_init ()`, `game_set_player_comparator ()`, `lobby_stats_set_threshold_time ()`, `lobby_get ()` and `lobby_search_with_id ()` (they return a lobby without a reference), `timer_get_gmt_time ()` and `timer_get_local_time ()`.
- **The structs change:** `Cerver` has `stop_pipe` and no `auth_packet`, `JobQueue` has `requests`, `Thpool` has `queue_awaited` and its waiter, and the events, the errors and their data have `shared_args`.

## From 1.9 to 1.9.5

The releases 1.9.1 to 1.9.5 are fixes and additions of the core: the wire does not change, a 1.9.5 talks with a 1.9, and nothing has to be enabled for an application to keep working. What can change its behaviour:

### 1.9.1 and 1.9.2

- **The direct reads of a client keep their connection:** `client_connect_to_cerver ()` returns 1 when the info of the cerver can not be read, and `client_request_to_cerver ()` and its async one only close the connection when the response can not be read; the application connects it again or ends it with `client_connection_end ()` (they freed it before).
- **The functions that create return `NULL` when an allocation of theirs fails** (`cerver_create ()`, `client_create ()`, `connection_create_empty ()`, `str_new ()` and others), instead of an object without that part.
- **The drain waits its timeout once** for every connection, and the waits of a `ThreadGroup` use the monotonic clock (see [[Lifecycle]]).

### 1.9.3

Three additions, off by default; the `Cerver` and the `Client` grow at their end:

- **The stats for the clients:** `cerver_set_stats_requests ()` and `client_request_cerver_stats ()`, with `CLIENT_EVENT_CERVER_STATS` (see [[Cerver]] and [[Clients]]).
- **The resync of a corrupted stream:** `cerver_set_receive_resync ()` and `client_set_receive_resync ()` (see [[Receive]]).
- **SHA-256 with the instructions of ARMv8**, used when the processor has them (see [[SHA256]]).

### 1.9.4

- **The setters of the data release what they replace:** `cerver_set_cerver_data ()`, `player_set_data ()`, `lobby_set_game_settings ()` and `lobby_set_game_data ()`; a program that released the old value after it set a new one releases it twice now.
- **The stats are updated with atomics in every thread**, and **a stats request can ask for some fields** with `client_request_cerver_stats_with_fields ()`.
- `xtoi ()` takes the value without sign, `c_string_trim ()` takes `NULL`, and `job_queue_start ()` creates its thread once when many threads start the queue.

### 1.9.5

- **A received file never overwrites another one:** the files cervers and the clients save it as `<time>-<random>-<name>` with `O_EXCL`, and try another number while the name exists (see [[Files]]). The files of a client were `<time>-<name>` before: an application takes the path from the `saved_filename` of its upload callback. `file_receive_actual ()` does not open a path that exists.
- **`files_sanitize_filename ()` is documented:** it removes the spaces, the bytes that are not ASCII and most of the punctuation, so different names can end up the same.

## From 1.9.5 to 1.9.6

The wire does not change, a 1.9.6 talks with a 1.9.5, and nothing has to be enabled.

- **`Cerver` and `Connection` are bigger:** their new fields are at their end, so a binary that allocates or embeds them, and a binding with their layouts, has to be built again.
- **A TCP cerver can listen in more than one address and port** with `cerver_listener_add ()`, and `connection_get_listener ()` tells where a connection came from (see [[Cerver]]).
- **A cerver with the port 0** logs the port that the kernel gave it; read it with `cerver_listener_get_port (cerver, CERVER_LISTENER_MAIN)`.
- **`thpool_drain_until ()`** drains a thpool with a deadline of `CLOCK_MONOTONIC` (see [[Threadpool]]).
- **`files_sanitize_filename ()` takes a linear time,** with the same results.

## From 1.9.6 to 1.9.10

The wire and the ABI do not change from the 1.9.7 to the 1.9.10, and nothing has to be enabled.

### 1.9.7

- **The next bytes of a received file have a deadline:** 4 times the receive timeout of its socket, or 20 seconds when the socket has none. It starts again with every byte that is received.
- **A received file that fails with bytes still to come ends its connection,** in a cerver and in a client. A path that `file_receive_actual ()` can not open leaves the connection as it was, so its caller can try another one.
- **A received file whose last bytes can not be written is an error,** and the file is removed.

### 1.9.8

- **The failed auth events have no connection when it was dropped:** `CERVER_EVENT_CLIENT_FAILED_AUTH` and `CERVER_EVENT_ADMIN_FAILED_AUTH` have a `NULL` `connection` after the last try of `max_auth_tries`, so an action checks it before it uses it.

### 1.9.9

- **A `CERVER_TYPE_CUSTOM` handles the requests for files only with a `FileCerver`,** set as its data with `cerver_set_cerver_data ()` and `file_cerver_delete ()`. With any other data, or without it, the request is answered with `CERVER_ERROR_GET_FILE`.
- **An event with `drop_after_trigger` is unregistered before its action runs,** also the error events. The action runs once with any number of threads, and it can register another one for the same type.
- **All the connections of a player are of its lobby,** also the ones that its client adds after it joined. The player leaves the lobby when any of them ends.
- **The players of a lobby are released when `lobby_teardown ()` ends.** The end of the game type and `CERVER_EVENT_LOBBY_DESTROY` read them with `game_cerver_lock ()`.

### 1.9.10

- **A client that is ending does not get a player:** `lobby_join ()` returns 1 and `lobby_create ()` returns `NULL`. The action of `CERVER_EVENT_LOBBY_LEAVE` can still join a client that is not ending to another lobby.
- **A client with a connection in a lobby does not create another one:** `lobby_create ()` returns `NULL`.
- **`drop_client` of a `Client` is only set by the cerver,** when the client is ending.

## From 1.9 to 2.0

**The 1.9.10 is the last release of the 1.9.** That line does not get more releases or fixes, security fixes included: the next ones are only in the 2.0.

The 2.0 is the core of the 1.9 plus an HTTP server. The core keeps its headers, its functions and its protocol. It adds `include/cerver/http/`, `cerver_create_web ()` and `cerver_version_get ()`.

### To install

- **OpenSSL is required** to build cerver and to run a program that uses it: `libssl-dev` to build. zlib is optional (see [[Building]]).
- **The library keeps its name, `libcerver.so`,** and installing the 2.0 replaces the 1.9 of the same prefix. Build the applications again against the new headers and update both together.

### In the code

- **No function, macro or structure of the core was removed.** `Connection` has three new fields, `received`, `delete_deferred` and `leaving`, that do not change its size nor where its other fields are.
- **An application of the core keeps its includes.** `cerver/cerver.h` does not include HTTP: a web application adds `cerver/http/http.h`, or only the headers that it uses.
- **`CERVER_TYPE_WEB` has an implementation:** `cerver_create ()` with that type creates an `HttpCerver`, and a web cerver does not talk the protocol of the packets. In the 1.9 it was a cerver without data of its own; an application that used it for its own packets changes to `CERVER_TYPE_CUSTOM`.
- **The library exports the names of its JSON and HTTP modules,** like `json_*` and `http_*`. An application with its own functions of the same names, or that also links Jansson, can get the ones of the other library: rename them or keep them out of the dynamic symbols.

### When connections and lobbies end

- **In a cerver, the thread that receives from a connection is the one that closes it.** Out of the handler of its packet or request, `connection_end ()` asks for its end and does not wait. One that was taken out of its client is closed at once.
- **`client_drop ()` and `client_connection_drop ()` can return before the client or the connection is deleted.** The `delete_data` of its data can run later and in another thread, so do not release what it uses after the call.
- **A client that asks to disconnect triggers `CERVER_EVENT_CLIENT_DISCONNECTED` once,** and it is deleted with its last connection.
- **The actions of `CERVER_EVENT_CLIENT_SUCCESS_AUTH`, `CERVER_EVENT_CLIENT_CONNECTED` and `CERVER_EVENT_CLIENT_NEW_CONNECTION` can end their connection, or take it out of its client.** A client without more connections is deleted when they return, so do not use it after them.
- **A connection that you take out of its client is yours,** with `client_connection_unregister ()` or `client_connection_remove ()`: delete it with `connection_delete ()`. They return 1 for one that a thread of the cerver already receives from, like in the handler of its packet, and it stays in its client: end that one with `client_connection_drop ()`.
- **`lobby_teardown ()` waits for the threads of the lobby, but not when it is called with the lock of the game cerver,** like in the actions of a game type. Then it can return 0 before the lobby ended: do not release what the end of the game type and `CERVER_EVENT_LOBBY_DESTROY` use when it returns.
- **`cerver_teardown ()` returns 1 without a teardown in a thread of the lobbies of a game cerver, or with its lock.** The cerver is still valid: another thread has to tear it down. It waits for the lobbies without a timeout.
- **Only `lobby_new ()` and `lobby_create ()` create a `Lobby`:** the library keeps data next to it, so do not allocate nor embed one.
- **The packets sent right after an authentication are handled in order.** A connection that has not authenticated does not resync.

### On the wire

- The packets of the cerver protocol do not change: a client of the 1.9.10 talks with a cerver of the 2.0, and the other way around.

## From 2.0 to 2.0.1

An application builds without changes.

- **An upload to a files cerver has a minimum rate,** 1024 bytes per second. Check it with slow clients, see [[Files]].
- **A form with only its last boundary is an empty form,** and its handler runs. It was a 400: check that the parts that you need are there.
- **A saved file is moved only once.** The next call returns 1.
- **`cerver_start ()` returns 1 again after a start that failed.** Create another cerver to try again.
- **`client_drop ()` in an UDP cerver does not wait,** and the `delete_data` of the client runs later in another thread. It also takes a player without connections out of its lobby.
- **The data of a game is released after its packet handlers return,** so `lobby_teardown ()` can return before it.
- **A lobby whose poll fails ends,** and its players go back to the cerver.

## From 2.0.1 to 2.0.2

- **The static paths do not serve hidden files,** like `/.env`. The volumes of a ConfigMap or a Secret of Kubernetes need `http_static_path_set_hidden_files ()`, see [[Static]].
- **`HttpCerver`, `HttpReceive`, `HttpRoute`, `HttpRouteSettings` and `HttpStaticPath` have new fields.** Build again an application that reads them.
- **A request without memory for its route gets a 500,** and not the answer of a path without a route.
- **The files of a request that its authentication handler rejects are removed,** also when the handler sends its own response.

## From 2.0.2 to 2.0.3

An application does not need to be built again.

- **`client_disconnect ()` works with a client that the cerver accepted,** and does not wait. Do not use the client after it.
- **`client_broadcast_to_all_avl ()` only sends to a node of the tree of the cerver.** Use `cerver_broadcast_to_all_clients ()` to send to all.
- **In an UDP cerver, the thread that receives the datagrams ends the connections:** `client_connection_drop ()` returns before the connection is deleted, and `client_connection_remove ()` and `client_connection_unregister ()` return 1. The player of a client leaves its lobby with its last connection.

## From 2.0.3 to 2.0.4

- **The entity tag of every file changes,** so each client downloads each file again once. With many replicas, the same file has another one in each.
- **A file answers a `Range` with a 206 or a 416.** It was a 200 with the whole file, see [[Responses]].
- **`HttpCerver`, `HttpRequest` and `HttpStaticPath` have new fields at their end.** Build again an application that declares one by value, copies it whole or uses its `sizeof`.
- **An HTTP cerver that was created without memory for its routes does not start.** Before, it started without them.
- **`libcerver.so` has a `SONAME`.** An application that is linked with the path of the file needs the library in the paths of the loader when it is built again.

## From 2.0.4 to 2.0.5

Build again only an application that uses the `sizeof` of a `Connection`, or that has a `Connection` or a `Client` by value.

- **A handler with its own thread can use the client and the connection of its packet until the packet is deleted,** also when they ended before. Nothing is sent to a connection that ended.
- **The `delete_data` of a client can run in the thread of a handler,** after the event of its end.
- **The packets that wait for a handler are deleted when it stops,** without being handled.
- **In an UDP cerver, `cerver_set_check_packets ()` and `cerver_set_on_hold_check_packets ()` check the version of each datagram.** Both are off by default. A datagram without the token of an authenticated client is dropped, and does not count as one of its bad packets.

## From 2.0.5 to 2.0.11

An application does not need to be built again: no function of the API changes, and the new fields are in places that were empty. The 2.1 has all of these changes too.

- **A strong `ETag` of the application is sent as a weak one, `W/"abc"`, when cerver compresses the body** (2.0.11). `If-None-Match` works with both. `If-Match` and `If-Range` do not match a weak one: do not compress the endpoints that need them.
- **A response with its own `Vary` can get a second `Vary` line** (2.0.11), with `Accept-Encoding` when its endpoint compresses and `Origin` when it has CORS. Read all of its lines.
- **`cerver_teardown ()` in a handler of the packets or of the admins does not release the memory of the cerver** (2.0.11). Call `cerver_shutdown ()` there, and `cerver_teardown ()` in another thread.
- **`cerver_teardown ()` gives its clients one second, for all of them, to take the packet that tells them about it** (2.0.11). One that does not read can end without it.
- **`client_connection_stop ()` and `client_connection_close ()` do not close at once the socket of a connection with an update thread** (2.0.11): that thread closes it. `client_connect ()` waits up to 5 seconds for it, and returns 1 when a handler still runs there.
- **A files cerver behind a load balancer answers the requests of files with an error** (2.0.11), `CERVER_ERROR_GET_FILE` or `CERVER_ERROR_SEND_FILE`.
- **The handlers of a client keep their thread until its teardown** (2.0.10), also while it has no connections. `client_delete ()` waits for them.
- **A web cerver that stops does not wait forever for a slow client** (2.0.8 and 2.0.9). In the last second of its grace, 3 seconds after the drain timeout, it cancels the responses that are not being read, `http_response_stream_write ()` returns 1 also with a client that reads, and a request that is not complete gets a 408. Return from the handler when a piece fails. With a drain timeout of 0 nothing is cancelled.
- **A response with a status 1xx, 204 or 304 is sent without its body** (2.0.8), with a warning in the log. Use another status to send a body.
- **`client_teardown ()` returns 1 in the event of the end of a connection that the same thread ends** (2.0.7). Use `client_teardown_async ()` there.
- **A client that asks to send a file with a bad header loses its connection** (2.0.6), after its `CERVER_ERROR_SEND_FILE`.

## From 2.0 to 2.1

The protocol of cerver does not change. The structs do, and some names too, so **every program is built again**, with its shared libraries and its bindings. `libcerver.so` keeps its name: a program that was built with the 2.0 starts with the library of the 2.1 without an error, and then fails. Change the headers and the library together.

**The library of the images of cerver needs libcurl.** An image that copies `libcerver.so` from one of them has to install it, like `libcurl4` in Debian, or the program does not start. A library that is built without `CURL=1` does not need it.

**The 2.1 has every fix of the 2.0.11.**

**An application in Python needs pycerver 1.2b-37 or a newer one.** pycerver 1.1 is only for the 2.0.

**A slow download can be cut.** Check the error of each download in the client: one that ended with an error is not complete.

- **All the sends of a response share the send timeout,** 32 seconds by default, like in the 2.0. A download that takes longer is cut with an error even if its client is still reading, like 60 MB at 1 MB/s, and with HTTP/2 a smaller one is enough, like 8 MB at 200 KB/s. Set a time that is longer than the complete download of your slowest client, like `http_cerver_set_send_timeout_milliseconds (http_cerver, 300000)`. A client that stops reading keeps its place for that same time. A response that is sent as a stream has that time for each piece.
- **With HTTP/2 and `CERVER_HANDLER_TYPE_THREADS`, a connection is closed after 5 seconds without a frame of its client,** even if it still reads a response that was already sent: a slow client can lose the end of 4 MB, with an error. Set a longer time, like `http_cerver_set_idle_timeout_milliseconds (http_cerver, 60000)`: an idle connection keeps its thread for that same time. With event loops it is the one of `http_cerver_set_keep_alive_timeout ()`, 128 seconds by default: with a short one, like 5 seconds, the same downloads can be cut. It can also happen when the cerver stops, when the client sends a GOAWAY or, with event loops, by the limit of connections. A longer send timeout does not change it. HTTP/2 is off by default. A fix is planned for the next version.

The event loop, TLS, HTTP/2, the WebSockets and the named pools are optional: without them, a cerver works like in the 2.0 except for what this guide says.

### What changes even if nothing fails to build

- **The params of a query and the values of a form are read with their getters.** The fields `query_params` and `body_values` of a `HttpRequest` are `NULL` until a getter creates them. This still compiles, with a warning of the compiler, but finds nothing:

  ``` c
  // 2.0
  const String *name = http_query_pairs_get_value (request->body_values, "name");

  // 2.0 and 2.1
  const String *name = http_request_body_get_value (request, "name");
  const String *page = http_request_query_params_get_value (request, "page");
  ```

  The warning is `-Wdeprecated-declarations`, and with `-Werror` it stops the build. A binding that is not compiled does not get it: look for the fields with `grep -rnE -- '->(body_values|query_params)'`.
  The lists of `http_request_get_body_values ()` and `http_request_get_query_params ()` are `NULL` when there are no pairs. They were empty: check them before `dlist_start ()`.
- **A status or a header that changes after a response was compiled is sent.** It was ignored, also in the responses of `http_response_json_* ()`. Do not keep `HttpResponse::header` or `res` after a change.
- **The parser is stricter.** A line that ends without its CR, a header that continues in the next line or a chunk with spaces after its size are answered with a 400. `http_cerver_set_parser_lenient ()` accepts them again, but each of its flags can open the cerver to request smuggling: fix the client if you can. A version that is not HTTP/1.x gets a 505 or a 400.
- **A limit of 0 is the default limit** in `http_cerver_set_max_url_size ()` and `http_cerver_set_max_header_size ()`. In the 2.0 it removed the limit, and only the 80 KB of the parser were left.
- **`Connection: close` is added when a response is sent:** it is not in the header of a response that was compiled before. A response with its own `Connection` header only has that one.
- **An endpoint of the routes tree with `HTTP_ROUTE_MODIFIER_WEB_SOCKET` needs its handlers and the GET method,** or the cerver does not start. In the 2.0 it answered 501, and a route of `http_route_create ()` still does.
- **New warnings when a web cerver starts:** one with routes of `http_route_create ()`, and one with `CERVER_HANDLER_TYPE_THREADS`. Both still work, and they go away in a later 2.x.
- **More methods are known, and `REQUEST_METHOD_UNDEFINED` is 255:** it was 34. The methods of the 2.0 keep their numbers, and a value like 8 is now `COPY`. Compare with the names. A binding of another language takes the values from the headers of the 2.1.
- **`CURL` in the makefile is 0 or 1.** It was the flags of the linker: use `make CURL=1`.
- **`http_cerver_is_ready ()` also checks the pools of the cerver,** with the requests that wait for a place. It is in `cerver/http/core/pool.h`.
- **A value that is not in its table is `"Undefined"`** in the functions of the table below. Some returned `"NONE"`, `"None"` or their first value.
- **In a game cerver with `CERVER_HANDLER_TYPE_POLL`, an action that waits for the next packets of a connection, in the event in which it joins a lobby, does not get them:** the lobby gets them when the actions of that event return.

### What has another name

The compiler finds all of these:

| 2.0 | 2.1 |
|---|---|
| `RequestMethod` | `HttpRequestMethod` |
| `http_method_str ()`, `http_request_method_str ()` | `http_request_method_to_string ()` |
| `HTTP_METHOD_GET`, ... | `REQUEST_METHOD_GET`, ... |
| `http_status_string ()`, `http_header_string ()`, `http_stage_string ()` | `http_status_to_string ()`, `http_header_to_string ()`, `http_stage_to_string ()` |
| `http_abort_reason_string ()`, `http_client_state_string ()` | `http_abort_reason_to_string ()`, `http_client_state_to_string ()` |
| `http_range_type_string ()`, `http_trusted_proxies_string ()` | `http_range_type_to_string ()`, `http_trusted_proxies_to_string ()` |
| `http_receive_status_str ()` | `http_receive_status_to_string ()` |

`http_parser.h` and its functions are not there anymore: the parser is private, and an absolute url is read with `http_url_parse ()`.

These are not there anymore either: `http_receive_create_arena ()`, `HTTP_METHOD_MAP`, `HTTP_METHOD_NONE`, `HTTP_RESPONSE_EXTRA_HEADERS_SIZE`, `HTTP_RESPONSE_SEND_FILE_HEADER_SIZE`, `HTTP_RESPONSE_RENDER_TEXT_HEADER_SIZE` and `HTTP_RESPONSE_RENDER_JSON_HEADER_SIZE`.

### What only changes with the event loop

**The event loop is optional and off by default.** It passed every test of the project, but it has not run for days with real applications yet. Try it first with a copy of your traffic:

``` c
cerver_set_handler_type (cerver, CERVER_HANDLER_TYPE_EVENTS);
```

- It is only for a cerver of type `CERVER_TYPE_WEB`.
- **The connections are kept after a response.** A client that reads until the connection ends has to use the `Content-Length` or to send `Connection: close`. `http_cerver_set_keep_alive (http_cerver, false)` closes them like before.
- **Behind a proxy that keeps its connections,** the cerver has to wait longer than the proxy: `http_cerver_set_keep_alive_timeout ()`, 128 seconds by default.
- **Some methods of the application run in the thread of the loop, and must not wait:** the `decode_data` of a route with a Bearer token and the generators of the names of the uploads. The handlers and the custom authentication still run in the pool.
- A request without a free thread waits up to 32 seconds and gets a 503 (`cerver_set_overload_wait_timeout ()`), and a cerver with 16384 connections closes the one that has been idle for longer to accept another, or stops accepting when none is idle (`cerver_set_max_connections ()`).

### To go back

- **From the event loop:** set `CERVER_HANDLER_TYPE_THREADS` again. Nothing else changes.
- **From the 2.1:** build again with the headers and the library of the last 2.0, from its image or from the branch `http-2.0`. Code that uses the getters works in both; the names of the table are the ones of each version.

## From 2.1 to 2.1.5

No function changed its parameters. Only an application that has a `ThpoolJob` or a `Thpool` of its own, or that walks `Thpool::jobs`, has to be built again (2.1.4).

- **A request with more than 4096 pairs in its query or in its form is answered with 400** (2.1.1). `http_pairs_set_max ()` sets another number, and 0 is no limit, like before.
- **A part of a `multipart/form-data` request can have up to 16 params in its header,** and so can the `Content-Type` of the request (2.1.3). A request that goes over it is answered with 400.
- **The rest of a rejected request is read for up to 30 seconds, or 5 without data** (2.1.2). It was 1 second and 64 KB. With threads, up to 288 of those connections can wait at once, out of the limits of the cerver: leave room for them in the limit of open files.
- **`cerver_teardown ()` can take longer:** one second more than the drain timeout for those clients (2.1.2), up to 4 more for a `cerver_shutdown ()` that already started in another thread (2.1.3), and what the broadcasts to the admins that already started need (2.1.5).
- **With TLS 1.3, a request in the early data that is not idempotent, has a body or asks for another protocol is answered with 425** (2.1.2).
- **With threads and a full queue, an idle connection that is kept goes back to the queue when others wait** (2.1.4). `thpool_get_queued ()` counts it too: to know if a job has a place use `thpool_is_full ()`.
- **A response with its own `Connection` header gets a `Connection: close` when its connection ends after it** (2.1.4).
- **The uploaded files of a request that a before middleware stops are removed,** also in a cerver that keeps the uploads (2.1.5). `http_request_multi_part_keep_files ()` keeps them.
- **With `loop_callbacks`, the methods of the messages of a WebSocket that arrived together run in turns of about a millisecond** (2.1.5).

## From 2.1 to 2.2

The protocol of cerver does not change. The structs do, so **every program is built again**, with its shared libraries and its bindings. No function changed its signature.

- **The 2.2 adds** deferred responses, live events and works after the response. All of them are optional.
- **A cerver that stops** also waits for its deferred requests and for its works after the responses, in the time of its drain.

What changes without enabling anything:

- **A response that cerver compresses keeps its connection in HTTP/1.1.** It was closed after it before.
- **An authentication handler that sends a response ends the connection in HTTP/1.1,** also when it accepts the request.
- **A response is never sent with a `Transfer-Encoding` and a `Content-Length` together.**
- **A client that asks and does not read is cut after one second in two cases:** with `CERVER_HANDLER_TYPE_POLL`, and with any handler type while a connection waits to authenticate. `cerver_set_poll_send_timeout_milliseconds (cerver, 0)` is the behavior of before.

What it has, how to enable it, an example and the changes of the 2.2.N: [[Release-2.2]].

## From 2.2 to 2.3

The protocol of cerver does not change, and **every program is built again**. What changes without enabling anything:

- **With the event loop and the admin routes there is one thread more,** the pool `admin`.
- **The port of a web cerver can stay open up to 250 milliseconds after the request to stop,** or 500 with threads, to answer the connections that already wait. `cerver_set_stop_accept_timeout (cerver, 0)` closes it at once, like before.
- **The `Retry-After` of the 503** of a request that the cerver can not run is 1, 2 or 3 seconds with the event loop. It was always 1 in HTTP/1.1, and HTTP/2 did not have it.
- **A client that sends a file to a cerver without files** gets a `CERVER_ERROR_SEND_FILE` and loses its connection.

The stop delay and the limits to the load are off by default: [[Release-2.3]].

## From 2.3 to 2.4

The protocol of cerver does not change, and **every program is built again**. No function changed its signature. What changes without enabling anything:

- **In a load balancer,** the route id of a connection that ended is not used again for one hour.
- **The metrics of each endpoint have two new series,** `cerver_http_requests_timed_out_total` and `cerver_http_requests_timed_out_running`.

The cache of responses, the 503 of a handler that takes too long and the relief of the pools are off by default: [[Release-2.4]]. **Read it before you keep the answers of an endpoint:** a kept answer skips its handler, and the permissions that it checks.

## See also

- [[Protocol]]: the 1.8 protocol on the wire
- [[Version]]: the version that a program was built with
