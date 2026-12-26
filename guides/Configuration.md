# Configuration

Every setter of cerver with its default, in one place. Each one is described in the page of its module; all of them are called before the cerver or the connection starts, unless the page says otherwise.

## A cerver

| Setter | Default | Page |
|---|---|---|
| `cerver_set_handler_type ()` | `CERVER_HANDLER_TYPE_NONE`, required for TCP | [[Cerver]] |
| `cerver_set_bind_address ()` | Every address of the family | [[Cerver]] |
| `cerver_listener_add ()` | Only the address and port of the cerver | [[Cerver]] |
| `cerver_set_ipv6_only ()` | `false` (dual stack) | [[Cerver]] |
| `cerver_set_connection_queue ()` | `SOMAXCONN` | [[Cerver]] |
| `cerver_set_reusable_address_flags ()` | `false` | [[Cerver]] |
| `cerver_set_reusable_port ()` | `false` | [[Cerver]] |
| `cerver_set_ignore_sigpipe ()` | `true` | [[Cerver]] |
| `cerver_set_receive_buffer_size ()` | 4096 bytes | [[Cerver]] |
| `cerver_set_max_received_packet_size ()` | 65507 bytes | [[Cerver]] |
| `cerver_set_send_timeout ()` | 32 seconds | [[Cerver]] |
| `cerver_set_thpool_n_threads ()` | 4 | [[Cerver]] |
| `cerver_set_thpool_queue_size ()` | threads × 2 | [[Cerver]] |
| `cerver_set_overload_policy ()` | `CERVER_OVERLOAD_POLICY_WAIT` | [[Cerver]] |
| `cerver_set_handle_detachable_threads ()` | `false` | [[Cerver]] |
| `cerver_set_poll_time_out ()` | 2000 ms | [[Cerver]] |
| `cerver_set_poll_fds ()` | 128, without a max | [[Cerver]] |
| `cerver_set_drain_policy ()` | `CERVER_DRAIN_POLICY_RUN` | [[Cerver]] |
| `cerver_set_drain_timeout ()` | 32 seconds | [[Cerver]] |
| `cerver_set_check_packets ()` | `false` | [[Cerver]] |
| `cerver_set_max_bad_packets ()` | 16 | [[Cerver]] |
| `cerver_set_receive_resync ()` | `false`, a corrupted stream closes its connection | [[Receive]] |
| `cerver_set_inactive_clients ()` | Off; 60 seconds, checked every 30 | [[Cerver]] |
| `cerver_set_update ()`, `cerver_set_update_interval ()` | Off | [[Cerver]] |
| `cerver_set_alias ()` | `"my-cerver"` | [[Cerver]] |
| `cerver_set_welcome_msg ()` | None | [[Cerver]] |
| `cerver_stats_set_threshold_time ()` | 0, never reset | [[Cerver]] |
| `cerver_set_stats_requests ()` | `false`, the requests are ignored | [[Cerver]] |
| `cerver_set_app_handlers ()`, `cerver_set_custom_handler ()` | None | [[Handlers]] |
| `cerver_set_app_handler_delete ()` and the others | `true` | [[Handlers]] |
| `cerver_set_multiple_handlers ()` | Off | [[Handlers]] |
| `cerver_set_request_handler ()` | None | [[Handlers]] |
| `cerver_set_handle_recieved_buffer ()` | The packets of cerver | [[Receive]] |

## Authentication and sessions

| Setter | Default | Page |
|---|---|---|
| `cerver_set_auth ()` | Off; 2 tries | [[Auth]] |
| `cerver_set_auth_schema ()` | Credentials as bytes | [[Auth]] |
| `cerver_set_on_hold_timeout ()` | 16 seconds | [[Auth]] |
| `cerver_set_on_hold_poll_timeout ()` | 2000 ms | [[Auth]] |
| `cerver_set_on_hold_poll_fds ()` | 64 | [[Auth]] |
| `cerver_set_on_hold_max_bad_packets ()` | 4 | [[Auth]] |
| `cerver_set_on_hold_check_packets ()` | `false` | [[Auth]] |
| `cerver_set_on_hold_receive_buffer_size ()` | 4096 bytes | [[Auth]] |
| `cerver_set_sessions ()` | Off; the default generator with `NULL` | [[Sessions]] |

## UDP

| Setter | Default | Page |
|---|---|---|
| `cerver_set_udp_peer_timeout ()` | 16 seconds | [[UDP]] |
| `cerver_set_udp_max_peers ()` | 1024 | [[UDP]] |

## Admins

| Setter | Default | Page |
|---|---|---|
| `cerver_set_admin_enable ()` | Off | [[Admin]] |
| `admin_cerver_set_max_admins ()` | 1; 0 is no limit | [[Admin]] |
| `admin_cerver_set_max_admin_connections ()` | 2; 0 is no limit | [[Admin]] |
| `admin_cerver_set_bad_packets_limit ()` | 4 | [[Admin]] |
| `admin_cerver_set_receive_buffer_size ()` | 4096 bytes | [[Admin]] |
| `admin_cerver_set_max_fds ()` | 4 | [[Admin]] |
| `admin_cerver_set_poll_timeout ()` | 2000 ms | [[Admin]] |
| `admin_cerver_set_check_packets ()` | `false`, independent of `cerver_set_check_packets ()` | [[Admin]] |

## A client and its connections

| Setter | Default | Page |
|---|---|---|
| `client_set_max_received_packet_size ()` | 65507 bytes | [[Clients]] |
| `client_set_check_packets ()` | `false` | [[Clients]] |
| `client_set_max_bad_packets ()` | 16 | [[Clients]] |
| `client_set_receive_resync ()` | `false`, a corrupted stream closes its connection | [[Receive]] |
| `connection_set_max_sleep ()` | 60 seconds | [[Connections]] |
| `connection_set_connect_timeout ()` | 4096 ms | [[Connections]] |
| `connection_set_receive ()` | `true` | [[Connections]] |
| `connection_set_receive_buffer_size ()` | 4096 bytes | [[Connections]] |
| `connection_set_update_timeout ()` | 2 seconds | [[Connections]] |
| `connection_set_send_timeout ()` | 32 seconds | [[Connections]] |
| `connection_set_send_queue ()` | Off | [[Connections]] |
| `connection_set_attempt_reconnect ()` | Off | [[Connections]] |

## A web cerver

The setters of the `HttpCerver`, that `http_cerver_get ()` returns. The settings of a group or of one route are in [[Routes]].

| Setter | Default | Page |
|---|---|---|
| `http_cerver_set_not_found_handler ()` | Off, a request without a route gets a 200 of the catch all handler | [[Routes]] |
| `http_cerver_set_catch_all_route ()` | The one of cerver | [[Routes]] |
| `http_cerver_set_not_found_route ()` | A 404 | [[Routes]] |
| `http_cerver_set_method_not_allowed ()` | `false`, answered like a path without a route | [[Routes]] |
| `http_cerver_set_method_not_allowed_handler ()` | A 405 | [[Routes]] |
| `http_cerver_set_trailing_slash ()` | `HTTP_TRAILING_SLASH_TOLERANT` | [[Routes]] |
| `http_cerver_add_before ()`, `http_cerver_add_after ()` | None | [[Routes]] |
| `http_cerver_set_max_route_params ()` | 16 | [[Routes]] |
| `http_cerver_set_main_route ()` | The first `HttpRoute` | [[Routes]] |
| `http_cerver_set_max_body_size ()` | 512 MB | [[HttpLimits]] |
| `http_cerver_set_max_file_size ()` | 512 MB | [[HttpLimits]] |
| `http_cerver_set_max_multipart_parts ()` | 1024 | [[HttpLimits]] |
| `http_cerver_set_max_url_size ()` | 8192 bytes | [[HttpLimits]] |
| `http_cerver_set_max_header_size ()` | 65536 bytes | [[HttpLimits]] |
| `http_cerver_set_max_headers ()` | 128 | [[HttpLimits]] |
| `http_cerver_set_max_custom_header_size ()` | 8192 bytes | [[HttpLimits]] |
| `http_cerver_set_max_response_headers_size ()` | 16384 bytes | [[HttpLimits]] |
| `http_cerver_set_headers_timeout ()`, `http_cerver_set_headers_timeout_milliseconds ()` | 16 seconds | [[HttpLimits]] |
| `http_cerver_set_request_timeout ()`, `http_cerver_set_request_timeout_milliseconds ()` | 300 seconds | [[HttpLimits]] |
| `http_cerver_set_idle_timeout_milliseconds ()` | 5000 ms | [[HttpLimits]] |
| `http_cerver_set_send_timeout_milliseconds ()` | 0, the one of `cerver_set_send_timeout ()` | [[HttpLimits]] |
| `http_cerver_set_half_close_is_gone ()` | `true` | [[HttpLimits]] |
| `http_cerver_set_limiter ()` | None | [[HttpLimits]] |
| `http_cerver_set_uploads_path ()` | None | [[Uploads]] |
| `http_cerver_set_uploads_file_mode ()` | 0644 | [[Uploads]] |
| `http_cerver_set_uploads_dir_mode ()` | 0755 | [[Uploads]] |
| `http_cerver_set_uploads_delete_when_done ()` | `false` | [[Uploads]] |
| `http_cerver_set_uploads_filename_generator ()`, `http_cerver_set_default_uploads_filename_generator ()` | The clean name that the client sent | [[Uploads]] |
| `http_cerver_set_uploads_dirname_generator ()`, `http_cerver_set_default_uploads_dirname_generator ()` | None | [[Uploads]] |
| `http_cerver_static_path_add ()` | None | [[Static]] |
| `http_static_path_set_hidden_files ()`, `http_static_path_set_precompressed ()` | `false` | [[Static]] |
| `http_static_path_set_cache_control ()` | None | [[Static]] |
| `http_cerver_auth_set_jwt_algorithm ()` | `JWT_ALG_HS256` | [[HttpAuth]] |
| `http_cerver_auth_set_jwt_priv_key_filename ()`, `http_cerver_auth_set_jwt_pub_key_filename ()` | None | [[HttpAuth]] |
| `http_cerver_auth_set_jwt_require_expiration ()` | `false` | [[HttpAuth]] |
| `http_cerver_auth_set_jwt_issuer ()`, `http_cerver_auth_set_jwt_audience ()` | None, any | [[HttpAuth]] |
| `http_cerver_auth_set_jwt_leeway_seconds ()` | 0 | [[HttpAuth]] |
| `http_cerver_auth_set_jwt_max_size ()` | 8192 bytes | [[HttpAuth]] |
| `http_cerver_set_trusted_proxies ()`, `http_cerver_add_trusted_proxy ()` | `HTTP_TRUSTED_PROXIES_NONE` | [[HttpSecurity]] |
| `http_cerver_add_origin_to_whitelist ()` | Empty | [[HttpSecurity]] |
| `http_cerver_set_compression_min_size ()` | 1024 bytes, in the routes with compression | [[Responses]] |
| `http_cerver_set_compression_level ()` | 6 | [[Responses]] |
| `http_cerver_set_video_chunk_size ()` | 2 MB | [[Responses]] |
| `http_cerver_set_date_header ()` | `true` | [[HTTP]] |
| `http_cerver_set_request_id ()` | `false` | [[HTTP]] |
| `http_cerver_set_trace_context ()` | `false` | [[HTTP]] |
| `http_cerver_set_health_listener ()` | None | [[HttpAdmin]] |
| `http_cerver_add_responses_header ()` | None | [[HTTP]] |
| `http_cerver_set_custom_data ()`, `http_cerver_set_delete_custom_data ()`, `http_cerver_set_default_delete_custom_data ()` | `NULL` | [[HTTP]] |
| `http_cerver_enable_admin_routes ()` | `false` | [[HttpAdmin]] |
| `http_cerver_enable_admin_info_route ()` | `true`, with the admin routes | [[HttpAdmin]] |
| `http_cerver_enable_admin_head_handlers ()`, `http_cerver_enable_admin_options_handlers ()` | `false` | [[HttpAdmin]] |
| `http_cerver_enable_admin_routes_authentication ()` | **None** | [[HttpAdmin]] |
| `http_cerver_admin_routes_set_authentication_handler ()` | None | [[HttpAdmin]] |
| `http_cerver_admin_routes_auth_set_decode_data ()`, `http_cerver_admin_routes_auth_decode_to_json ()` | None | [[HttpAdmin]] |
| `http_cerver_enable_admin_cors_headers ()`, `http_cerver_admin_set_origin ()` | `false` | [[HttpAdmin]] |
| `http_cerver_register_admin_file_system ()`, `http_cerver_register_admin_worker ()` | None | [[HttpAdmin]] |
| `http_cerver_admin_routes_set_custom_data ()`, `http_cerver_admin_routes_set_delete_custom_data ()` | `NULL` | [[HttpAdmin]] |

## Games

| Setter | Default | Page |
|---|---|---|
| `game_type_add_lobby_config ()` | The lobby poll, 4 players | [[Gametypes]] |
| `game_type_set_player_timeout ()` | 0, never | [[Gametypes]] |
| `game_type_set_fps ()` | 20 | [[Gametypes]] |
| `lobby_set_poll_time_out ()` | 2000 ms | [[Lobby]] |

## The log

| Setter | Default | Page |
|---|---|---|
| `cerver_log_set_output_type ()` | `LOG_OUTPUT_TYPE_STD` | [[Logs]] |
| `cerver_log_set_path ()` | `/var/log/cerver` | [[Logs]] |
| `cerver_log_set_time_config ()` | `LOG_TIME_TYPE_NONE` | [[Logs]] |
| `cerver_log_set_update_interval ()` | 1 second | [[Logs]] |
| `cerver_log_set_quiet ()` | `false` | [[Logs]] |

## `config.h`

`#include <cerver/config.h>`, that every header includes, defines `_GNU_SOURCE` and `_XOPEN_SOURCE 700` when they are not defined. They only work before the first system header, and most headers of cerver include theirs before `config.h`, so a program is built with `-D _GNU_SOURCE`; without it `config.h` stops the build with an `#error`. It also defines these macros:

| Macro | What it is |
|---|---|
| `CERVER_EXPORT` | A function of the API for the applications |
| `CERVER_PUBLIC` | A function that cerver uses and an application can also use |
| `CERVER_PRIVATE` | An internal function, not part of this reference |
| `CERVER_HIDDEN` | An internal function that `libcerver.so` does not export, so it never mixes with a function of the same name of another library in the process |
| `CERVER_INLINE` | `inline` in C, nothing in C++ |
| `CERVER_ZERO_INITIALIZER` | `{ 0 }` in C and `{ }` in C++: a struct set to zero without warnings in both |
| `CERVER_PRINTF_FORMAT (format, first)` | Makes the compiler check the arguments against a `printf` format |
| `CERVER_ATTRS (x)` | `__attribute__ (x)` with gcc and clang |
| `DEPRECATED (func)` | Marks a function as deprecated, so the compiler warns when it is used; the deprecated functions go away in the 3.0 |
| `MIN (a, b)`, `MAX (a, b)` | |
| `ARRAY_SIZE (a)`, `ARRAY_ELEM_AT (a, i, v)` | The elements of an array, and the element `i` or `v` when it is out of range |

It also includes `<stdarg.h>`, so `va_copy` is always the one of the compiler.

## See also

- [[Cerver]], [[Clients]], [[Connections]], [[HTTP]]: the details of each setter
