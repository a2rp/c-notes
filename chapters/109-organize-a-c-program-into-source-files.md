# 109 - Organize a C Program into Source Files

**Course section:** C tools and language features

**Prerequisites:** Chapter 065 - Create Reusable C Functions, Chapter 108 - Use Macros for Compile-Time Substitution

**Core idea:** A C project can split public declarations into headers and function definitions into source files. Each `.c` file compiles as a translation unit, then the linker combines the resulting object code.

| [Previous: Use Macros for Compile-Time Substitution](108-use-macros-for-compile-time-substitution.md) | [All chapters](../README.md) | [Next: Understand C Storage Classes](110-understand-c-storage-classes.md) |
| --- | :---: | --- |

## Separate interface and implementation

A header can declare a function that another source file uses. Its implementation belongs in a `.c` file.

```c
/* math_tools.h */
#ifndef MATH_TOOLS_H
#define MATH_TOOLS_H

int add_values(int left, int right);

#endif
```

The include guard prevents the header from repeating its declarations within one translation unit.

```c
/* math_tools.c */
#include "math_tools.h"

int add_values(int left, int right)
{
    return left + right;
}
```

Include the corresponding header in the implementation so the compiler can check that its definition matches the declaration.

## Use the interface from `main`

```c
/* main.c */
#include <stdio.h>
#include "math_tools.h"

int main(void)
{
    printf("%d\n", add_values(3, 4));
    return 0;
}
```

The quotes conventionally indicate a project header; angle brackets conventionally indicate a standard or installed header.

## Compile and link all source files

The build command must include both source files, or compile them separately and link the object files.

```sh
cc -std=c17 -Wall -Wextra -Wpedantic main.c math_tools.c -o app
```

If `math_tools.c` is omitted, the compiler may compile `main.c`, but the linker cannot find the `add_values` definition. If the header is missing or inconsistent, compilation may fail earlier.

## Internal helpers and `static`

Use `static` at file scope for a helper that should be visible only within its source file.

```c
static int is_even(int value)
{
    return value % 2 == 0;
}
```

Keeping implementation details private reduces accidental coupling. Public functions should be declared in the header when other files need to call them.

## Keep headers self-contained

A header should include the standard headers required by its declarations. Do not place ordinary non-`static` function definitions or initialized global variables in a header, because including it from multiple source files can create duplicate definitions.

## Solved review questions

1. **What belongs in a public header?** Declarations and types that other source files need to use the module.
2. **What belongs in the `.c` implementation?** Function definitions and private helpers for that module.
3. **What does the linker combine?** Compiled object code and required libraries into a program.
4. **What does file-scope `static` do for a function?** Gives it internal linkage so it is visible only within that translation unit.
5. **Why include a module's own header in its source file?** It lets the compiler check the definition against its declared interface.

## Solved exercises

1. **Why does a link fail when a declaration exists but its `.c` file is absent from the command?** The linker cannot find the function definition.
2. **Where should an implementation-only helper be declared?** In its `.c` file, often with `static` linkage.
3. **What does an include guard prevent?** Duplicate processing of a header in one translation unit.
4. **Should a shared header define a non-static function body?** Usually no; multiple translation units could produce duplicate external definitions.

## Solved coding challenge

Split a `maximum` utility into a header, implementation, and caller.

```c
/* max_value.h */
#ifndef MAX_VALUE_H
#define MAX_VALUE_H
int maximum(int left, int right);
#endif
```

```c
/* max_value.c */
#include "max_value.h"
int maximum(int left, int right)
{
    return left > right ? left : right;
}
```

```c
/* main.c */
#include <stdio.h>
#include "max_value.h"
int main(void)
{
    printf("%d\n", maximum(8, 5));
    return 0;
}
```

Build with `cc -std=c17 -Wall -Wextra -Wpedantic main.c max_value.c -o app`. The program prints 8.

| [Previous: Use Macros for Compile-Time Substitution](108-use-macros-for-compile-time-substitution.md) | [All chapters](../README.md) | [Next: Understand C Storage Classes](110-understand-c-storage-classes.md) |
| --- | :---: | --- |

## References

- [C translation units](https://en.cppreference.com/w/c/language/translation_phases)
