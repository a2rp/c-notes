# 096 - Recognize Common C Program Errors

**Course section:** Errors and problem solving

**Prerequisites:** Chapter 001 - Prepare to Write and Run C Programs, Chapter 095 - Avoid Common Memory Mistakes

**Core idea:** Different failures happen at different stages. Identify whether a problem is a compile error, link error, runtime fault, or logic error before choosing how to fix it.

| [Previous: Avoid Common Memory Mistakes](095-avoid-common-memory-mistakes.md) | [All chapters](../README.md) | [Next: Debug a C Program Step by Step](097-debug-a-c-program-step-by-step.md) |
| --- | :---: | --- |

## Compile-time errors

The compiler rejects code it cannot translate, such as a missing semicolon or undeclared identifier.

```c
int main(void)
{
    int total = 4
    return total;
}
```

The missing semicolon after `4` is a syntax error. Fix the first diagnostic and compile again because later messages may be consequences of that first error.

## Link errors

Compilation may succeed for each source file, while linking fails because a required function definition is missing or a needed object file or library was not included.

```c
int calculate(void); /* Declared, but a definition must be linked. */
```

If `calculate` is called but no linked source file defines it, the linker reports an unresolved symbol. Check function spelling, definitions, and the build command.

## Runtime errors

Runtime problems occur while the compiled program runs. Examples include invalid pointer access, division by zero for integer operands, or an unchecked failed file open.

```c
int *item = NULL;
/* printf("%d", *item); would dereference a null pointer. */
```

Use checks before operations that can fail, and use a debugger or sanitizing build to locate the failing statement.

## Logic errors

A logic error lets a program run but produce a wrong result. For example, using `<=` instead of `<` can process an extra array element.

```c
int total = 0;
for (int i = 1; i <= 3; i++) {
    total += i;
}
```

This loop sums 1, 2, and 3. If the intended range were indexes of a three-element array, it would be incorrect because index 3 is out of bounds. Always compare the code with the intended inputs and constraints.

## Warnings are useful evidence

Warnings identify suspicious code even when compilation succeeds. Enable warnings supported by your compiler, read each message, and fix real issues rather than hiding warnings.

```sh
gcc -std=c11 -Wall -Wextra -Wpedantic program.c -o program
```

Compiler flags vary by compiler. Warnings do not prove a program correct, and a warning-free build does not replace testing.

## A first-response checklist

1. Reproduce the failure with the smallest input that still shows it.
2. Read the first compiler or linker diagnostic carefully.
3. Record expected behavior and actual behavior.
4. Check boundary values, return values, and array indexes.
5. Make one focused change and rerun the failing case.

## Solved review questions

1. **What stage reports a missing semicolon?** Compilation.
2. **What stage reports a declared function whose definition was not linked?** Linking.
3. **A program runs but computes the wrong total. What class of error is likely?** A logic error.
4. **What should you do with the first compiler diagnostic?** Inspect and correct it before interpreting later cascading messages.
5. **Do compiler warnings prove that a program is incorrect?** Not always, but they deserve investigation because they can reveal real defects.

## Solved exercises

1. **Classify an undeclared variable diagnostic.** Compile-time error.
2. **Classify a crash caused by dereferencing `NULL`.** Runtime error and invalid program behavior.
3. **Classify a valid build that prints the wrong answer.** Logic error.
4. **A function is declared but its implementation file was omitted from the build.** Link error.

## Solved coding challenge

The code compiles but has a loop-bound logic bug for a three-element array. Correct it and explain the boundary.

```c
int sum_three(const int values[3])
{
    int sum = 0;
    for (size_t i = 0; i < 3; i++) {
        sum += values[i];
    }
    return sum;
}
```

Include `<stddef.h>`. Valid indexes are 0, 1, and 2, so `i < 3` visits each element exactly once.

| [Previous: Avoid Common Memory Mistakes](095-avoid-common-memory-mistakes.md) | [All chapters](../README.md) | [Next: Debug a C Program Step by Step](097-debug-a-c-program-step-by-step.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
