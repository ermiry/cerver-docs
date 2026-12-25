# Version

`#include <cerver/version.h>`

The version of cerver that a program was built with, and the one of the library that it loaded.

## Usage

The macros are the ones of the headers that the program was built with. The library can be another one, because it is loaded when the program starts: `cerver_version_get ()` returns its version.

``` c
if (strcmp (cerver_version_get (), CERVER_VERSION)) {
	cerver_log_warning (
		"Built with cerver %s, but the library is the %s",
		CERVER_VERSION, cerver_version_get ()
	);
}
```

## Reference

| Macro | What it is |
|---|---|
| `CERVER_VERSION` | The version, like `"2.0"`; the same as `version.txt` |
| `CERVER_VERSION_NAME` | Its name, like `"Release 2.0"` or `"Beta 2.0b-3"` |
| `CERVER_VERSION_DATE` | The date of the version, `day/month/year` |
| `CERVER_VERSION_TIME` | Its time |
| `CERVER_VERSION_AUTHOR` | Its author |

``` c
void cerver_version_print_full (void);
void cerver_version_print_version_id (void);
void cerver_version_print_version_name (void);
```

Print every value with the log, the version, or its name.

``` c
const char *cerver_version_get (void);
```

Returns the version of the library that is loaded, like `"2.0"`. It is a static string: do not release it.

## See also

- [[Migration]]: the changes between versions
