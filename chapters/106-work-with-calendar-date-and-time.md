# 106 - Work with Calendar Date and Time

**Course section:** C tools and language features

**Prerequisites:** Chapter 065 - Create Reusable C Functions, Chapter 105 - Build a Small C Console Project

**Core idea:** The standard `<time.h>` library provides `time_t` for calendar time, `struct tm` for broken-down calendar fields, and formatting functions for readable output.

| [Previous: Build a Small C Console Project](105-build-a-small-c-console-project.md) | [All chapters](../README.md) | [Next: Generate Pseudo-Random Numbers](107-generate-pseudo-random-numbers.md) |
| --- | :---: | --- |

## Get the current calendar time

`time(NULL)` requests the current calendar time as a `time_t`. The representation and epoch details are implementation-defined, so use the library functions rather than assuming a numeric layout.

```c
#include <time.h>

time_t now = time(NULL);
if (now == (time_t)-1) {
    /* The current time could not be obtained. */
}
```

## Convert to local calendar fields

`localtime` converts a `time_t` value into local calendar fields in a `struct tm`. It may return `NULL` when conversion fails.

```c
struct tm *local = localtime(&now);
if (local == NULL) {
    /* Handle conversion failure. */
}
```

The returned pointer may refer to shared internal storage that a later time conversion overwrites. Copy the structure if it must be retained across later calls.

## Format a readable date

`strftime` writes a formatted representation into a bounded character array and returns the number of characters written, excluding the terminator. A return of zero indicates the output did not fit or no characters were produced.

```c
char text[80];
if (strftime(text, sizeof text, "%Y-%m-%d %H:%M", local) == 0) {
    /* Handle output that did not fit. */
} else {
    puts(text);
}
```

Common format codes include `%Y` for year, `%m` for month, `%d` for day, `%H` for hour, and `%M` for minute. Include `<stdio.h>` for `puts`.

## Read individual fields

`struct tm` stores fields such as `tm_year` and `tm_mon` in adjusted forms. `tm_year` counts years since 1900; `tm_mon` uses a zero-based month from 0 through 11. Prefer `strftime` for display instead of assembling these fields incorrectly.

```c
int calendar_year = local->tm_year + 1900;
int calendar_month = local->tm_mon + 1;
```

This local calendar time depends on the machine's time-zone configuration. Portable C does not provide a universal time-zone database interface.

## Measure elapsed time

`difftime(later, earlier)` gives the difference between two calendar times in seconds as a `double`.

```c
double elapsed_seconds = difftime(finish, start);
```

For precise performance benchmarking, a monotonic clock from a platform or newer standard library may be more appropriate than calendar time, which can be adjusted.

## Solved review questions

1. **Which header declares `time_t` and `struct tm`?** `<time.h>`.
2. **What does `localtime` return?** A pointer to broken-down local calendar fields, or `NULL` if conversion fails.
3. **Why should the `localtime` result not be assumed permanent?** A later time conversion may overwrite shared internal storage.
4. **What does `%Y-%m-%d` format?** A year, month, and day representation such as `2026-12-06`.
5. **What is `tm_year` relative to?** It counts years since 1900.

## Solved exercises

1. **How do you detect a failed `time(NULL)` call?** Compare the result with `(time_t)-1`.
2. **How can month number 1 through 12 be displayed from `tm_mon`?** Add one because `tm_mon` is zero-based.
3. **What should happen when `strftime` returns zero?** Handle that the formatted output was not produced in the supplied buffer.
4. **Is calendar time ideal for precise elapsed benchmarking?** Not necessarily; it can change due to clock adjustments.

## Solved coding challenge

Write a function that formats the current local date into `YYYY-MM-DD` and reports whether it succeeded.

```c
int current_date(char *output, size_t capacity)
{
    if (output == NULL || capacity == 0) return 0;
    time_t now = time(NULL);
    if (now == (time_t)-1) return 0;
    struct tm *local = localtime(&now);
    if (local == NULL) return 0;
    return strftime(output, capacity, "%Y-%m-%d", local) != 0;
}
```

Include `<stddef.h>` and `<time.h>`. The caller supplies a writable buffer and can choose a capacity of at least 11 bytes for the ten visible characters plus terminator.

| [Previous: Build a Small C Console Project](105-build-a-small-c-console-project.md) | [All chapters](../README.md) | [Next: Generate Pseudo-Random Numbers](107-generate-pseudo-random-numbers.md) |
| --- | :---: | --- |

## References

- [Date and time library](https://en.cppreference.com/w/c/chrono)
