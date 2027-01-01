# Cerver Documentation

Ermiry's Cerver Framework official documentation, for the core of cerver and its HTTP server. The pages are the ones of the 2.0, and they are also right for the 2.1, the 2.2, the 2.3 and the 2.4 except for what [[Migration]] says. What the 2.1 adds, like the event loop, TLS, WebSocket and HTTP/2, is documented in its headers for now, and what the next ones add is in [[Release-2.2]], [[Release-2.3]] and [[Release-2.4]]. What a later release added has its version, like "since 2.0.2".

Cerver is a framework to build fast and reliable servers in C, also usable from C++. It is a single shared library, `libcerver.so`, that depends on pthreads and OpenSSL, with what a server needs out of the box: TCP and UDP sockets in IPv4 and IPv6, the packets of its own protocol, handlers and threads, authentication and sessions, admins, a load balancer, file transfers, game lobbies, an HTTP server with routes, JWT authentication, uploads and JSON, and the collections and utilities that all of them are built with.

## Start here

| Page | What it has |
|---|---|
| [[Quickstart]] | Build cerver and run a first cerver with its client |
| [[Building]] | Dependencies, the `make` options, Docker images and installing |
| [[Concepts]] | Cervers, clients, connections, packets, handlers and events, and the rules of memory and threads |
| [[Lifecycle]] | From `cerver_init ()` to `cerver_end ()`: create, configure, start, shutdown, drain and teardown |
| [[Configuration]] | Every setter of a cerver and a connection, with its default |
| [[Production]] | What to set before a web cerver of the 2.1 gets real clients: mode, times, limits, TLS, nginx, Docker and metrics |

## Reference

| Area | Pages |
|---|---|
| Cerver | [[Cerver]], [[Handlers]], [[Events]], [[Errors]], [[Auth]], [[Sessions]], [[Admin]], [[Balancer]], [[Files]] |
| HTTP | [[HTTP]], [[Routes]], [[Requests]], [[Responses]], [[Uploads]], [[Static]], [[JSON]], [[HttpAuth]], [[JWT]], [[HttpSecurity]], [[HttpLimits]], [[HttpAdmin]] |
| Clients | [[Clients]], [[Connections]] |
| Network | [[Packets]], [[Serializer]], [[Receive]], [[Network]], [[Sockets]], and the wire format in [[Protocol]] |
| Game | [[Game]], [[Lobby]], [[Players]], [[Gametypes]], [[Scores]] |
| Protocols | [[TCP]], [[UDP]] |
| Threads | [[Threads]], [[Threadpool]], [[Jobs]], [[Workers]], [[Managers]], [[Semaphores]] |
| Collections | [[Lists]], [[Trees]], [[Hashtables]], [[Queues]], [[Pools]], [[Arenas]], [[Freelists]] |
| Types and utilities | [[Types]], [[Strings]], [[Logs]], [[Histograms]], [[Base64]], [[SHA256]], [[Utilities]] |
| System | [[System]], [[Timers]], [[Input]], [[Version]] |

## More

| Page | What it has |
|---|---|
| [[Examples]] | The examples of the repository and what each one shows |
| [[Testing]] | The unit, integration and fuzz tests, and the sanitizers |
| [[Performance]] | Allocations, recycling, caches, buffer sizes and the limits of each handler type |
| [[Migration]] | The changes from cerver 1.7 to 1.8, 1.8.1, 1.8.2, 1.9, 1.9.5, 1.9.6, 1.9.10, 2.0 to 2.0.11, 2.0 to 2.1, 2.1 to 2.1.5, and 2.1 to 2.4 |
| [[Release-2.2]] | Deferred responses, live events and works after the response |
| [[Release-2.3]] | The stop in two steps, the time of the requests and the limits to the load |
| [[Release-2.4]] | The cache of responses, the 503 of a late handler and the relief of the pools |
| [[Troubleshooting]] | Common problems and how to solve them |

## Versions

| Line | Branch | What it is |
|---|---|---|
| **2.4** | `http` (development), `master` ([releases](https://github.com/ermiry/cerver/releases)) | The core of cerver and its HTTP server, with HTTP/2, WebSocket, TLS, an optional event loop, deferred responses and live events. The 2.x is one line: the 2.1, the 2.2 and the 2.3 have no more releases of their own, update from them to the last 2.x |
| **2.0** | `http-work` (development), `http-2.0` (releases) | The HTTP server before the 2.1. It only gets serious fixes and security fixes, as 2.0.N releases |
| **3.0** | `labs` (development), `labs-beta` | Experimental: cerver with its own code only, and an I/O over io_uring as its goal |
| **1.x** | `core` | The core without HTTP. The 1.9.10 is its last release, also for security fixes |

Every header of the core is in `include/cerver/` and every page names the headers of the functions that it describes, like `#include <cerver/cerver.h>`. The functions marked `CERVER_PRIVATE` in the headers are internal and are not part of this reference.
