# Examples

The `examples` directory of the repository has a program for each feature. `make examples` builds them in `examples/bin`, after `make` (see [[Building]]). Most of them share a small library, `examples/app`, with the handlers, the events and the authentication of the examples; run them with both libraries in the path:

``` bash
LD_LIBRARY_PATH=bin:examples/bin/app ./examples/bin/welcome
```

## Cervers

| Example | What it shows |
|---|---|
| `start` | The echo cerver and client of the [[Quickstart]]: `start server` and `start client` |
| `welcome` | The smallest cerver: a welcome message, the poll handler type and the events |
| `test` | A cerver that answers the test requests of its clients |
| `handlers` | The app handlers, direct or with a queue (`-t q`) |
| `multi` | Multiple app handlers, chosen by the `handler_id` of each packet, each with its own data |
| `requests` | Handlers that answer requests, with the data of the handler |
| `threads` | `CERVER_HANDLER_TYPE_THREADS` with its thpool |
| `packets` | Sending and receiving the packets of the application |
| `advanced` | Several features of a cerver together |
| `auth` | A cerver that requires authentication |
| `sessions` | Authentication with sessions |
| `admin` | A cerver with admins |
| `files` | A files cerver: files to download and an uploads path |
| `logs` | The log: a file, the time and the types |
| `game` | A game cerver with a game type and its lobbies |
| `balancer`, `service` | A load balancer and the services behind it (`--type round_robin` or `handler_id`) |

## Clients

| Example | What it shows |
|---|---|
| `client/client` | A client that connects, sends requests and handles the answers |
| `client/auth` | A client that authenticates, with credentials and with a session |
| `client/files` | A client that downloads and uploads files |
| `client/game` | A client that creates, joins and starts lobbies |

## Web cervers

They are in `examples/web`, and `make examples` builds them in `examples/bin/web`. Run them from the root of the repository, because some of them read files from there.

| Example | What it shows | Page |
|---|---|---|
| `web/web` | The first web cerver: routes, files and json | [[HTTP]], [[Routes]] |
| `web/api` | An API of users that register, log in and get a token | [[HttpAuth]] |
| `web/auth` | Routes with a bearer token and with a function of the application | [[HttpAuth]] |
| `web/json` | Reading json from a body, and the responses with one value | [[JSON]], [[Responses]] |
| `web/upload`, `web/multiple` | One file and many files, with the names and the directories of the application | [[Uploads]] |
| `web/videos` | A video that the browser can play from any point; put yours in `data/videos/redis.webm` | [[Responses]] |
| `web/jobs` | A request that waits for the result of a job in another thread | [[Jobs]] |
| `web/worker` | A route that gives work to a worker, and its state in the admin routes, **without authentication** | [[Workers]], [[HttpAdmin]] |
| `web/admin` | The admin routes, **without authentication** | [[HttpAdmin]] |
| `web/download` | A download in pieces, that is aborted when it fails | [[Responses]] |
| `web/files` | A site with ranges, cache and compressed files | [[Static]] |
| `web/limits` | Limits for each client, and the health checks | [[HttpLimits]], [[HttpAdmin]] |
| `web/log` | The log in JSON, with the ids of the requests | [[Logs]] |
| `web/metrics` | The metrics of the application | [[HttpAdmin]] |

`web/api` and `web/auth` read their keys from files that are not in the repository. Create them before, in the same directory:

``` bash
mkdir -p keys
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out keys/key.key
openssl pkey -in keys/key.key -pubout -out keys/key.key.pub
```

`web/videos` listens in the port 5000 and the others in the 8080. They listen in every interface of the machine, so run them only in a network that you trust. The programs of the pages of this wiki listen only in `127.0.0.1`.

## As tests

`test/integration.sh` runs several of them as pairs of a cerver and a client: `examples/start`, `welcome`, `test`, `handlers`, `requests`, `threads` and `game` (see [[Testing]]). So all the examples are built on every change, and those ones are also run.

## See also

- [[Quickstart]]: the first example, step by step
- [[HTTP]]: a first web cerver, step by step
- [[Testing]]: how the examples are tested
