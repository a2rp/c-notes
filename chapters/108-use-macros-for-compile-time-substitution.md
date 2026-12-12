# 108 - Use Macros for Compile-Time Substitution

**Course section:** C tools and language features

**Prerequisites:** Chapter 004 - Read and Write Basic C Syntax, Chapter 079 - Model Related Data with a Structure

**Core idea:** The preprocessor handles directives before compilation. Macros perform token substitution, so use them carefully with parentheses and prefer functions when normal type checking and single evaluation are important.

| [Previous: Generate Pseudo-Random Numbers](107-generate-pseudo-random-numbers.md) | [All chapters](../README.md) | [Next: Organize a C Program into Source Files](109-organize-a-c-program-into-source-files.md) |
| --- | :---: | --- |

## Define an object-like macro

An object-like macro replaces a token with replacement text before compilation.

```c
#define MAX_ITEMS 100
```

Use uppercase names by convention and avoid a trailing semicolon in the replacement. A macro is not a typed variable and has no storage of its own.

## Parenthesize function-like macros

Function-like macros can substitute arguments multiple times. Parentheses help preserve grouping, but they do not prevent repeated evaluation.

```c
#define SQUARE(x) ((x) * (x))
```

`SQUARE(a + 1)` expands with the intended grouping. But `SQUARE(i++)` increments `i` more than once and is unsafe. Pass side-effect-free expressions only, or use a function.

## Prefer a function for ordinary computation

A function evaluates each argument once and has a type-checked interface.

```c
static int square_int(int value)
{
    return value * value;
}
```

This function does not automatically solve integer overflow for large values; define a range or use a checked arithmetic strategy if necessary.

## Use conditional compilation

Conditional directives can include diagnostic code only in a development build.

```c
#ifdef DEBUG
    fprintf(stderr, "count=%zu\n", count);
#endif
```

Define or omit `DEBUG` in the build configuration. Keep the branches valid C and avoid relying on a macro being set accidentally.

## Prevent repeated header inclusion

Include guards protect declarations from being processed multiple times in one translation unit.

```c
#ifndef SCORE_UTILS_H
#define SCORE_UTILS_H

int score_total(const int values[], size_t count);

#endif
```

Include required type headers, such as `<stddef.h>` for `size_t`. Guard names should be unique within the project.

## Understand macro limits

The preprocessor does not understand C types, scopes, or function calls. A macro may capture unexpected tokens, evaluate arguments more than once, or produce confusing diagnostics. Inspect expanded output only when it helps diagnose a concrete issue.

## Solved review questions

1. **When does macro replacement happen?** During preprocessing, before the compiler parses the expanded C source.
2. **Why parenthesize a macro parameter?** To preserve the caller's expression grouping in the replacement.
3. **Why can `SQUARE(i++)` be unsafe?** The argument text appears twice and can be evaluated twice.
4. **What is one advantage of a function over a macro?** The function evaluates arguments once and receives normal type checking.
5. **What does an include guard prevent?** Reprocessing the same header declarations multiple times in one translation unit.

## Solved exercises

1. **What is wrong with `#define LIMIT 10;`?** The semicolon becomes part of replacement text and can create syntax errors when used inside expressions.
2. **Rewrite `#define DOUBLE(x) x + x` more safely.** `#define DOUBLE(x) ((x) + (x))`, while still avoiding arguments with side effects.
3. **Why use `#ifdef DEBUG`?** It allows optional diagnostic code based on a build-time macro.
4. **What should be unique in header guards?** Their macro identifiers, to avoid collisions with another header's guard.

## Solved coding challenge

Define a safe compile-time capacity and a function that reports whether an item count fits that capacity.

```c
#define BUFFER_CAPACITY 64

static int fits_buffer(size_t count)
{
    return count <= BUFFER_CAPACITY;
}
```

Include `<stddef.h>`. The constant macro is a simple token replacement. The function handles the comparison with normal C type checking and evaluates `count` once.

| [Previous: Generate Pseudo-Random Numbers](107-generate-pseudo-random-numbers.md) | [All chapters](../README.md) | [Next: Organize a C Program into Source Files](109-organize-a-c-program-into-source-files.md) |
| --- | :---: | --- |

## References

- [C preprocessor](https://en.cppreference.com/w/c/preprocessor)
