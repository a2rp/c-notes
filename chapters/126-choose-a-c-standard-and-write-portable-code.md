# 126 - Choose a C Standard and Write Portable Code

**Course section:** C standards and portability

**Prerequisites:** Chapters 003 - Set Up a C Compiler, 109 - Organize a C Program into Source Files

**Core idea:** C is defined by published language standards. Selecting a standard deliberately and avoiding assumptions about a particular machine makes programs easier to build with different compilers and platforms.

| [Previous: Find C Features in the Quick Reference](125-find-c-features-in-the-quick-reference.md) | [All chapters](../README.md) | [Next: Understand Compilation and Linking](127-understand-compilation-and-linking.md) |
| --- | :---: | --- |

## Why C has standards

A C standard defines the language rules and standard library facilities that a conforming implementation provides. Compilers can add extensions, but code that depends on an extension may not build elsewhere.

Common standard editions include C90, C99, C11, C17, and C23. C17 mostly clarified and corrected C11. Later standards add or refine features. A project should choose the edition it intends to support instead of relying on whichever default a compiler happens to use.

For example, `//` comments and declarations inside a `for` initializer are standard in C99 and later, while an older C90-only compiler does not accept them.

```c
#include <stdio.h>

int main(void)
{
    for (int count = 1; count <= 3; count++) {
        printf("%d\n", count);
    }
    return 0;
}
```

Build with a chosen standard and useful warnings:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic program.c -o program
```

The exact command name and supported editions depend on the compiler. If a compiler rejects `-std=c17`, check its documentation and installed version.

## Standard C and compiler extensions

An extension is a feature a compiler accepts beyond the selected standard. Extensions can be useful in platform-specific programs, but they reduce portability.

```c
// Variable-length arrays are optional in some later C implementations.
// Prefer a fixed array or checked dynamic allocation when portability matters.
size_t count = 10;
int values[10];
```

Avoid relying on undocumented behavior. Keep platform-specific operations behind small functions, and provide a standard implementation when practical.

## Portable assumptions

Portable code does not assume every machine has the same integer sizes, byte order, file layout, or path syntax.

```c
#include <limits.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    printf("int has at least %d bits of value range\n", INT_MAX);

    uint32_t packet_value = UINT32_C(250);
    printf("fixed-width value: %" PRIu32 "\n", packet_value);
    return 0;
}
```

The example needs `<inttypes.h>` for `PRIu32`:

```c
#include <inttypes.h>
```

Exact-width types such as `uint32_t` are optional if the implementation has no type with exactly that width. For ordinary counts, prefer `size_t`; for limits, use the macros from `<limits.h>`; for a file format that requires 32 bits, check whether the required exact-width type exists.

Other good habits:

- Use standard headers for declarations instead of guessing function signatures.
- Check library calls that can fail.
- Use `sizeof` and documented limits instead of hard-coded byte counts.
- Avoid assuming that plain `char` is signed or unsigned.
- Keep text files and binary data handling distinct.
- Compile with warnings on each supported toolchain.

## Feature test and compiler modes

A compiler's default mode can accept extensions silently. Passing `-std=c17` requests a language edition; `-Wpedantic` helps identify some non-standard constructs. Warnings are useful evidence, but they cannot prove a program is portable or correct.

If code targets several platforms, build it on each platform or use continuous integration to run those builds. Keep tests for behavior that depends on integer boundaries, file paths, or text encoding.

## Solved review questions

1. **Why specify a C standard on the command line?**

   It makes the intended language edition explicit and avoids depending on compiler defaults.

2. **Does compiling without warnings prove a program is portable?**

   No. It only says that this compiler accepted the program under its current settings. Other compilers and systems may expose different assumptions.

3. **Should ordinary array lengths use `uint32_t`?**

   Usually no. Use `size_t` for object sizes and array indexing. Use an exact-width type when a protocol or file format requires a specific width.

## Solved exercises

1. **Build this program in C17 mode and explain the loop declaration.**

   ```c
   #include <stdio.h>

   int main(void)
   {
       for (int step = 0; step < 2; step++) {
           puts("portable C starts with explicit choices");
       }
       return 0;
   }
   ```

   **Solution:** Compile with `cc -std=c17 -Wall -Wextra -Wpedantic exercise.c -o exercise`. The `int step` declaration in the `for` initializer is supported by C99 and later. The loop prints the message twice.

2. **Replace a hard-coded integer limit with a standard macro.**

   ```c
   #include <limits.h>

   int maximum_score(void)
   {
       return INT_MAX;
   }
   ```

   **Solution:** `<limits.h>` defines `INT_MAX` for the implementation's `int` range, so the function does not assume every system uses the same maximum.

## Solved coding challenge: portable capacity check

Write a function that checks whether an element count can be multiplied by an element size without overflowing `size_t`.

```c
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

bool allocation_size_is_valid(size_t count, size_t element_size)
{
    if (element_size == 0) {
        return true;
    }
    return count <= SIZE_MAX / element_size;
}
```

`SIZE_MAX` comes from `<stdint.h>` when the implementation provides the corresponding `size_t` limit macro. The division check happens before multiplication. For example, if `element_size` is 4, a count larger than `SIZE_MAX / 4` is rejected.


## References

- [C standards and versions](https://en.cppreference.com/w/c/23)
