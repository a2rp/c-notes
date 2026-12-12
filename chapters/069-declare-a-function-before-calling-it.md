# 069 - Declare a Function Before Calling It

**Course section:** C functions

**Prerequisites:** Chapter 065 - Give a Task a Reusable Function

**Core idea:** A function declaration tells the compiler a function's name, return type, and parameter types before a call. A later definition supplies its body.

| [Previous: Keep Data in the Right Scope](068-keep-data-in-the-right-scope.md) | [All chapters](../README.md) | [Next: Solve Function Design Challenges](070-solve-function-design-challenges.md) |
| --- | :---: | --- |

## Define before calling

The simplest arrangement places a function definition above every function that calls it:

```c
int square(int number)
{
    return number * number;
}

int main(void)
{
    return square(5) == 25 ? 0 : 1;
}
```

The compiler sees the complete `square` definition before the call.

## Declare before calling

A prototype allows the definition to appear later. Its ending semicolon matters.

```c
int square(int number);

int main(void)
{
    int result = square(5);
    return result == 25 ? 0 : 1;
}

int square(int number)
{
    return number * number;
}
```

The compiler can check that the call uses the declared return and parameter types.

## Keep prototype and definition consistent

The function declaration and definition must agree on the function type, including return type and parameter types.

```c
double average(double first, double second);

double average(double first, double second)
{
    return (first + second) / 2.0;
}
```

Parameter names in a prototype are optional, but useful names document intent. A conflicting declaration can cause diagnostics or undefined behavior if calls do not match the actual function type.

## Use `(void)` for a function with no arguments

Write `void` inside the parameter list when there are no parameters:

```c
void print_banner(void);
```

In C, an empty list written as `print_banner()` in a declaration does not provide the same clear no-argument prototype. Use `(void)` for an interface that accepts no arguments.

## Put shared declarations in a header

When multiple source files call a function, place its prototype in a header and include that header in both the implementation and callers.

```c
/* geometry.h */
#ifndef GEOMETRY_H
#define GEOMETRY_H

double circle_area(double radius);

#endif
```

```c
/* geometry.c */
#include "geometry.h"

double circle_area(double radius)
{
    return 3.141592653589793 * radius * radius;
}
```

Include guards prevent the header declarations from being processed more than once in one translation unit. The build must compile and link both source files.

## Why compiler diagnostics matter

Without a visible prototype, the compiler cannot correctly check a call's arguments and result. Modern C does not permit relying on implicit function declarations. Treat a missing-prototype diagnostic as something to fix, not ignore.

## Solved review questions

1. **What is a function prototype?** A declaration of the function's type that lets the compiler check calls before seeing the definition.
2. **What punctuation ends a prototype?** A semicolon.
3. **May a prototype omit parameter names?** Yes, though descriptive names improve readability.
4. **How do you declare a no-argument function in C?** Use `(void)`, for example `void reset(void);`.
5. **Why use a header file for shared prototypes?** Callers and the implementation can include one common declaration and stay consistent.

## Solved exercises

1. **Write a prototype for a function returning a `long` from two `long` values.** `long add_values(long first, long second);`.
2. **Write a prototype for a no-argument function returning `double`.** `double read_temperature(void);`.
3. **Does `int total(int, int);` declare a function definition?** No. It declares the type; a definition needs a body in braces.
4. **Where should a program with two source files place a public prototype?** In a header included by both the source file that defines the function and the source file that calls it.

## Solved coding challenge

Arrange a program so `main` calls a later-defined `maximum` function using a prototype.

```c
#include <stdio.h>

int maximum(int first, int second);

int main(void)
{
    printf("Largest: %d\n", maximum(14, 9));
    return 0;
}

int maximum(int first, int second)
{
    return first > second ? first : second;
}
```

The program prints `Largest: 14`. The prototype lets the compiler validate the call before it reaches the definition.

| [Previous: Keep Data in the Right Scope](068-keep-data-in-the-right-scope.md) | [All chapters](../README.md) | [Next: Solve Function Design Challenges](070-solve-function-design-challenges.md) |
| --- | :---: | --- |

## References

- [Function declarations](https://en.cppreference.com/w/c/language/function_declaration)
