# Logs

`#include <cerver/utils/log.h>`

The log of cerver: messages with a type, colors in a terminal, an optional date and time, and an optional file, written by a thread of its own. `cerver_init ()` starts it and `cerver_end ()` ends it.

## Concepts

- **Types:** every message has a first type, that gives its color and its stream (errors and warnings go to `stderr`), and an optional second type that says where it comes from, like `[ERROR][CERVER]`.
- **Output:** `LOG_OUTPUT_TYPE_STD` (the default), `LOG_OUTPUT_TYPE_FILE` or `LOG_OUTPUT_TYPE_BOTH`. The file is in `cerver_log_set_path ()` (`LOG_DEFAULT_PATH`, `/var/log/cerver`) and its thread syncs it to disk every `cerver_log_set_update_interval ()` seconds.
- **Quiet:** `cerver_log_set_quiet (true)` only prints success, warning and error messages.
- **Time:** none, time, date, or both, in local time or UTC.
- Every function takes a format like `printf ()`, checked by the compiler; a message longer than `LOG_MESSAGE_SIZE` is cut.

## Usage

``` c
cerver_log_set_time_config (LOG_TIME_TYPE_BOTH);
cerver_log_set_local_time (true);

cerver_log_success ("Cerver %s started", cerver->info->name);
cerver_log (LOG_TYPE_ERROR, LOG_TYPE_CLIENT, "Client %lu sent a bad packet", (unsigned long) client->id);
```

### In JSON

A program that reads the logs, like Loki or CloudWatch, needs each message as data. With `cerver_log_set_format ()` (since 2.0.4) each one is a JSON object in one line:

``` c
cerver_log_set_format (LOG_FORMAT_JSON);

// only for a web cerver: the ids of each request
http_cerver_set_request_id (http_cerver, true);
http_cerver_set_trace_context (http_cerver, true);
```

``` json
{"time":"2026-12-26T08:25:35.696Z","level":"info","message":"Order paid","request_id":"8ec7567b-97aa-4217-b869-ce9b550f9653","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736"}
```

| Key | What it is |
|---|---|
| `time` | The time, in UTC |
| `level` | `error`, `warning`, `debug` or `info` |
| `source` | The second type of the message, when it has one |
| `message` | The text |
| `request_id`, `trace_id` | The ones of the request that the thread is handling, see [[HTTP]] |
| `truncated` | `true` in a message that did not fit in the 16,000 bytes of its line |

So all the messages of one request are found by its id, also the ones of your handlers. A thread that you create does not have the ids. The colors and the time configuration are not used, and the functions that print stats or routes, `*_print ()`, still write text. **Do not log what is secret**: the text is written as it is.

## Reference

### Configuration

``` c
void cerver_log_set_format (const LogFormat format);
void cerver_log_set_output_type (const LogOutputType type);
LogOutputType cerver_log_get_output_type (void);
unsigned int cerver_log_set_path (const char *pathname);
void cerver_log_set_update_interval (const unsigned int interval);
void cerver_log_set_time_config (const LogTimeType type);
LogTimeType cerver_log_get_time_config (void);
void cerver_log_set_local_time (const bool value);
void cerver_log_set_quiet (const bool value);
const char *cerver_log_time_type_to_string (const LogTimeType type);
const char *cerver_log_time_type_description (const LogTimeType type);
```

Set the format, `LOG_FORMAT_TEXT` by default, before `cerver_start ()` (since 2.0.4). Set and get the output, the directory of the file (0 on success, 1 on error), the interval of its sync, the time of the messages, local time, quiet, and the names of the time types. Set them before `cerver_init ()` starts the file.

### Messages

``` c
void cerver_log (const LogType first_type, const LogType second_type, const char *format, ...);
void cerver_log_with_date (const LogType first_type, const LogType second_type, const char *format, ...);
void cerver_log_both (const LogType first_type, const LogType second_type, const char *format, ...);
```

A message with its types; with the date and time; and to the terminal and the file, ignoring quiet. `LOG_TYPE_NONE` as the second type prints only the first.

``` c
void cerver_log_msg (const char *msg, ...);
void cerver_log_error (const char *msg, ...);
void cerver_log_warning (const char *msg, ...);
void cerver_log_success (const char *msg, ...);
void cerver_log_debug (const char *msg, ...);
void cerver_log_raw (const char *msg, ...);
void cerver_log_line_break (void);
```

A message without a type, an error, a warning, a success, a debug message, a message without a format of cerver (like `printf ()`), and a line break.

## Types

| Type | What it is |
|---|---|
| `LogType` | `LOG_TYPE_NONE`, `ERROR`, `WARNING`, `SUCCESS`, `DEBUG`, `TEST`, `CERVER`, `CLIENT`, `CONNECTION`, `HANDLER`, `ADMIN`, `EVENT`, `PACKET`, `REQ`, `FILE`, `HTTP`, `GAME`, `PLAYER` |
| `LogFormat` | `LOG_FORMAT_TEXT`, `LOG_FORMAT_JSON` |
| `LogOutputType` | `LOG_OUTPUT_TYPE_NONE`, `STD`, `FILE`, `BOTH` |
| `LogTimeType` | `LOG_TIME_TYPE_NONE`, `TIME`, `DATE`, `BOTH` |

## Constants

| Constant | Value |
|---|---|
| `LOG_DEFAULT_PATH` | `"/var/log/cerver"` |
| `LOG_MESSAGE_SIZE` | 4096 |
| `LOG_FILENAME_SIZE` | 1024 |
| `LOG_DEFAULT_UPDATE_INTERVAL` | 1 |
| `LOG_COLOR_RED` … `LOG_COLOR_RESET` | The ANSI colors |
| `LOG_TYPE_MAP (XX)`, `LOG_TIME_TYPE_MAP (XX)` | The X-macros of the types |

## See also

- [[HTTP]]: the ids of the requests
- [[Building]]: the debug logs of a development build
