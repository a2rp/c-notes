# 125 - Find C Features in the Quick Reference

**Course section:** C examples and reference

**Prerequisites:** Complete the earlier chapters for explanations and practice. Use this chapter to locate common C syntax and library tools quickly.

**Core idea:** A quick reference is a map, not a replacement for learning each feature's rules. Check the function contract, type range, and failure behavior before using a feature in a real program.

| [Previous: Practice with Original C Examples](124-practice-with-original-c-examples.md) | [All chapters](../README.md) | [Next: Choose a C Standard and Write Portable Code](126-choose-a-c-standard-and-write-portable-code.md) |
| --- | :---: | --- |

## Program structure

```c
#include <stdio.h>

int main(void)
{
    puts("Hello, C");
    return 0;
}
```

- `#include` makes declarations from a header available.
- `int main(void)` is a standard hosted program entry point.
- Braces group a block, and most statements end with a semicolon.
- Returning zero from `main` conventionally reports success.

## Common scalar and derived types

| Type | Typical use |
| --- | --- |
| `char` | Character-sized object or byte representation |
| `int` | General integer arithmetic |
| `long` | Integer range at least as large as `int` |
| `float`, `double` | Floating-point values |
| `_Bool` or `bool` | Boolean values, with `bool` from `<stdbool.h>` in C17 |
| `size_t` | Object sizes and array counts |
| `int32_t`, `uint32_t` | Exact-width values when provided by `<stdint.h>` |
| `T *` | Pointer to an object of type `T` |
| `struct Name` | Grouped record fields |
| `enum Name` | Named integer choices |

Do not assume the exact byte width of `int`, `long`, or a pointer. Check limits or use fixed-width types when a protocol requires a specific width.

## Operators at a glance

| Purpose | Operators |
| --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` |
| Comparison | `==`, `!=`, `<`, `<=`, `>`, `>=` |
| Logical | `&&`, `||`, `!` |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=`, `%=` |
| Increment and decrement | `++`, `--` |
| Address and indirection | `&object`, `*pointer` |
| Structure member | `object.member`, `pointer->member` |
| Bitwise integer operations | `&`, `|`, `^`, `~`, `<<`, `>>` |

Integer division discards the fractional part. Use `&&` and `||` for logical tests, not bitwise `&` and `|` unless bit manipulation is intended.

## Control flow patterns

```c
if (condition) {
    /* one path */
} else {
    /* another path */
}

for (size_t i = 0; i < count; i++) {
    /* process one item */
}

while (condition) {
    /* update state so the loop can end */
}
```

`switch` selects among integer or enumeration values. `break` exits the nearest loop or `switch`; `continue` begins the next loop iteration.

## Common standard headers

| Header | Common facilities |
| --- | --- |
| `<stdio.h>` | `printf`, `fprintf`, `fgets`, `fopen`, `fclose`, `FILE` |
| `<stdlib.h>` | `malloc`, `calloc`, `realloc`, `free`, `strtol`, `qsort`, `rand` |
| `<string.h>` | `strlen`, `strcmp`, `memcpy`, `memset` |
| `<stddef.h>` | `size_t`, `NULL`, `offsetof` |
| `<stdint.h>` | Fixed-width integer types and limits when available |
| `<inttypes.h>` | Format macros for fixed-width integer types |
| `<ctype.h>` | Character classification and conversion functions |
| `<math.h>` | Common mathematical functions |
| `<time.h>` | `time_t`, `struct tm`, `time`, `strftime` |
| `<errno.h>` | `errno` and error codes such as `ERANGE` |
| `<assert.h>` | Development assertions |

Use a library function only with valid arguments and handle its documented failure result.

## Common safety checks

```c
if (pointer == NULL) { /* do not dereference */ }
if (index >= length) { /* reject before array access */ }
if (count > SIZE_MAX / sizeof *items) { /* avoid size overflow */ }
```

- Initialize objects before reading them.
- Keep each allocated object alive while borrowed pointers are in use.
- Call `free` exactly once for each owned allocation.
- Store `realloc` results temporarily and update the owner only after success.
- Check input conversions, file operations, and allocation results.
- Do not use `gets`; it cannot limit how many bytes are read.
- Do not use `rand` for security-sensitive values.

## Build with warnings

```sh
cc -std=c17 -Wall -Wextra -Wpedantic program.c -o program
```

For multiple source files, list each implementation file in the build command or compile and link their object files. The available compiler and command options depend on the platform.

## Solved review questions

1. **Which type is used for an array size?** `size_t`.
2. **Which header declares `malloc` and `free`?** `<stdlib.h>`.
3. **What is the difference between `object.member` and `pointer->member`?** The first uses a structure object; the second uses a pointer to a structure.
4. **What should happen before dereferencing a possibly null pointer?** Check it and handle the absence case.
5. **Does the reference table replace a function's documentation?** No. Check exact argument requirements, return values, and failure behavior.

## Solved exercises

1. **Choose a type for a collection length.** `size_t`.
2. **Choose a header for string comparison.** `<string.h>` declares `strcmp`.
3. **Choose the logical operator for both conditions to be true.** `&&`.
4. **Choose the header for calendar formatting.** `<time.h>`.
5. **Which standard function releases a block allocated by `malloc`?** `free`.

## Solved coding challenge

Write a checked integer-array allocation helper using the standard headers from this course.

```c
#include <stdint.h>
#include <stdlib.h>

int *allocate_ints(size_t count)
{
    if (count == 0 || count > SIZE_MAX / sizeof(int)) {
        return NULL;
    }
    return malloc(count * sizeof(int));
}
```

The caller checks the returned pointer, initializes elements before reading, and releases successful allocations with `free`. The size guard prevents multiplication overflow.

| [Previous: Practice with Original C Examples](124-practice-with-original-c-examples.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## References

- [C language and library reference](https://en.cppreference.com/w/c)
