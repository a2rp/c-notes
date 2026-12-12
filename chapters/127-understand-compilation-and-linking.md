# 127 - Understand Compilation and Linking

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 003 - Set Up a C Compiler, 109 - Organize a C Program into Source Files

**Core idea:** A C program passes through preprocessing, compilation, assembly, and linking. Knowing these stages makes build errors easier to locate and helps you organize multi-file programs.

| [Previous: Choose a C Standard and Write Portable Code](126-choose-a-c-standard-and-write-portable-code.md) | [All chapters](../README.md) | [Next: Share Interfaces with Headers and Linkage](128-share-interfaces-with-headers-and-linkage.md) |
| --- | :---: | --- |

## The build stages

1. **Preprocessing** handles directives such as `#include` and macros.
2. **Compilation** checks C syntax and translates each source file into lower-level code.
3. **Assembly** produces object files containing machine code and symbol information.
4. **Linking** combines object files and libraries into an executable.

For a single file, one command often performs every stage:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic main.c -o app
```

For two source files:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -c main.c
cc -std=c17 -Wall -Wextra -Wpedantic -c price.c
cc main.o price.o -o app
```

The `-c` option stops before linking and creates object files. The final command links them. Object files are build outputs and normally should not be committed to source control.

## Recognize common error stages

- A missing semicolon is a compilation error.
- A call to a function with no matching definition often becomes an undefined-reference or unresolved-symbol link error.
- A program that builds but calculates the wrong total has a runtime logic bug.

Example split across files:

```c
/* price.h */
#ifndef PRICE_H
#define PRICE_H
int add_tax(int cents, int rate_percent);
#endif
```

```c
/* price.c */
#include "price.h"
int add_tax(int cents, int rate_percent)
{
    return cents + (cents * rate_percent) / 100;
}
```

```c
/* main.c */
#include <stdio.h>
#include "price.h"
int main(void)
{
    printf("%d cents\n", add_tax(1000, 8));
    return 0;
}
```

Compile both `.c` files together: `cc -std=c17 main.c price.c -o price_demo`. The header provides the declaration; `price.c` provides the definition.

## Solved review questions

1. **What does the linker do?** It connects references to functions and objects with their definitions and required libraries.
2. **Why can each source file include a shared header?** The header supplies declarations needed to compile calls consistently; it should not usually contain ordinary external function definitions.

## Solved exercises

1. **Build the three-file example.** Use `cc -std=c17 -Wall -Wextra -Wpedantic main.c price.c -o price_demo`. It prints `1080 cents`.
2. **Diagnose a link error for `add_tax`.** Ensure `price.c` is part of the build command and that its function name and signature match the declaration.

## Solved coding challenge: separate a greeting function

Create `greeting.h` declaring `void print_greeting(void);`, `greeting.c` defining it with `puts("Hello from a module");`, and `main.c` including the header and calling it. Build with `cc -std=c17 -Wall -Wextra -Wpedantic main.c greeting.c -o greeting`. The program prints one greeting line. The declaration is visible while compiling `main.c`, and the definition is supplied to the linker.

## References

- [GCC compilation options](https://gcc.gnu.org/onlinedocs/gcc/Overall-Options.html)
