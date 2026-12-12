# 128 - Share Interfaces with Headers and Linkage

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 109 - Organize a C Program into Source Files, 127 - Understand Compilation and Linking

**Core idea:** Headers publish declarations that multiple source files can use. Linkage determines whether a name refers to the same entity across files or only within one file.

| [Previous: Understand Compilation and Linking](127-understand-compilation-and-linking.md) | [All chapters](../README.md) | [Next: Use C Type Qualifiers Correctly](129-use-c-type-qualifiers-correctly.md) |
| --- | :---: | --- |

## Declarations and definitions

A declaration tells the compiler about a name and its type. A definition supplies the object or function itself. A function prototype is a declaration; a function body is a definition.

```c
/* meter.h */
#ifndef METER_H
#define METER_H
int meter_reading(void); /* declaration */
#endif
```

```c
/* meter.c */
#include "meter.h"
int meter_reading(void) /* definition */
{
    return 42;
}
```

Include guards prevent the same header contents from being processed more than once in one translation unit. A header should generally contain declarations, type definitions, and macros, while one `.c` file owns each external function definition.

## External and internal linkage

An ordinary file-scope function has external linkage unless declared `static`. A file-scope `static` function or object has internal linkage and is private to that source file.

```c
/* meter.c */
static int normalize(int raw)
{
    return raw < 0 ? 0 : raw;
}

int public_reading(int raw)
{
    return normalize(raw);
}
```

Other files can call `public_reading` if they see its declaration, but cannot call `normalize` by name. Use `static` for implementation helpers that should not form part of the module's interface.

Avoid defining a non-`static` global variable in a header. Including that header in multiple `.c` files can create multiple definitions at link time. Prefer passing data through function parameters. If a shared object is necessary, put an `extern` declaration in the header and exactly one definition in a `.c` file.

## Solved review questions

1. **Does a function prototype create executable code?** No. It declares a function type; a definition provides the body.
2. **What does file-scope `static` do to a function name?** It gives the name internal linkage, limiting its visibility to that translation unit.

## Solved exercises

1. **Make a helper private.** Add `static` before `int clamp(int value)` in its `.c` file and do not place its prototype in the public header.
2. **Fix a multiply-defined global.** Replace a header definition such as `int count = 0;` with `extern int count;`, then put `int count = 0;` in exactly one source file. Prefer a getter or an owning module when practical.

## Solved coding challenge: a small counter module

`counter.h` declares the public functions:

```c
#ifndef COUNTER_H
#define COUNTER_H
void counter_add(int amount);
int counter_value(void);
#endif
```

`counter.c` owns the private state and defines the interface:

```c
#include "counter.h"

static int value;

void counter_add(int amount)
{
    value += amount;
}

int counter_value(void)
{
    return value;
}
```

`main.c` uses only the header:

```c
#include <stdio.h>
#include "counter.h"

int main(void)
{
    counter_add(3);
    printf("%d\n", counter_value());
    return 0;
}
```

Build with `cc -std=c17 -Wall -Wextra -Wpedantic main.c counter.c -o counter`. The output is `3`; the mutable storage stays private, while callers use the declared interface.

## References

- [External and internal linkage](https://en.cppreference.com/w/c/language/storage_duration)
