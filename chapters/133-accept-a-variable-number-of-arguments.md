# 133 - Accept a Variable Number of Arguments

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 065 - Give a Task a Reusable Function, 074 - Pass Functions with Function Pointers

**Core idea:** Variadic functions accept a fixed set of parameters followed by a variable number of arguments. The function must have another reliable way to know how many arguments exist and what types to read.

| [Previous: Inspect Bit-fields and Object Alignment](132-inspect-bit-fields-and-object-alignment.md) | [All chapters](../README.md) | [Next: Initialize Objects with Designators and Compound Literals](134-initialize-objects-with-designators-and-compound-literals.md) |
| --- | :---: | --- |

## Read arguments with `stdarg.h`

Include `<stdarg.h>`. Declare at least one named parameter before `...`, then use `va_list`, `va_start`, `va_arg`, and `va_end`.

```c
#include <stdarg.h>
#include <stddef.h>

int sum_ints(size_t count, ...)
{
    va_list args;
    va_start(args, count);
    int total = 0;
    for (size_t i = 0; i < count; i++) {
        total += va_arg(args, int);
    }
    va_end(args);
    return total;
}
```

Call it with the count matching the number of `int` arguments: `sum_ints(3, 4, 6, 8)`. The result is 18. If the count is wrong or the requested type does not match the actual promoted argument type, behavior is undefined.

## Default argument promotions

Arguments after `...` undergo default argument promotions. `float` becomes `double`; narrow integer types usually become `int` or `unsigned int`. Retrieve the promoted type with `va_arg`.

```c
double sum_measurements(size_t count, ...)
{
    va_list args;
    va_start(args, count);
    double total = 0.0;
    for (size_t i = 0; i < count; i++) {
        total += va_arg(args, double);
    }
    va_end(args);
    return total;
}
```

`sum_measurements(2, 1.25f, 2.5)` retrieves both as `double`. A variadic function has no automatic type checking for these values.

## Design a safe calling convention

Common ways to describe the arguments include:

- A count parameter, as in `sum_ints`.
- A sentinel value, only when the sentinel cannot be confused with valid data.
- A format string with a carefully specified format contract.
- A pointer to an array plus its length, which is often easier to validate.

Prefer an ordinary array parameter when it gives a clearer interface. Standard library functions such as `printf` are variadic but rely on format strings that must match argument types.

## Solved review questions

1. **How does `sum_ints` know when to stop?** The named `count` argument tells it how many values to retrieve.
2. **What type should `va_arg` request for a `float` passed after `...`?** `double`, because default argument promotions convert `float` to `double`.

## Solved exercises

1. **Sum two or more integers.** Call `sum_ints(4, 2, 3, 5, 7)`. It reads exactly four `int` values and returns 17.
2. **Why is `va_arg(args, short)` wrong for a passed `short`?** The `short` argument is promoted, usually to `int`; retrieve it as `int`, then convert if needed.

## Solved coding challenge: print a list of integer labels

Write a function that prints a label and a known count of integers.

```c
#include <stdarg.h>
#include <stddef.h>
#include <stdio.h>

void print_numbers(const char *label, size_t count, ...)
{
    va_list args;
    va_start(args, count);
    printf("%s", label);
    for (size_t i = 0; i < count; i++) {
        printf(" %d", va_arg(args, int));
    }
    putchar('\n');
    va_end(args);
}
```

`print_numbers("scores:", 3, 7, 8, 10)` prints `scores: 7 8 10`. The caller must supply exactly three arguments of type `int` after the count. For public APIs, validate the label and prefer a checked array interface if the variable argument form is not essential.

## References

- [Variadic functions](https://en.cppreference.com/w/c/variadic)
