# 113 - Read Command-Line Arguments

**Course section:** C tools and language features

**Prerequisites:** Chapter 058 - Read User Input, Chapter 100 - Validate User Input Safely

**Core idea:** A hosted C program can receive command-line text through `argc` and `argv`. Validate the argument count, parse text carefully, and treat every argument as input that can be malformed.

| [Previous: Choose Fixed-Width Integer Types](112-choose-fixed-width-integer-types.md) | [All chapters](../README.md) | [Next: Understand Data Structures and Algorithms](114-understand-data-structures-and-algorithms.md) |
| --- | :---: | --- |

## Understand `argc` and `argv`

The standard hosted `main` form receives an argument count and an array of pointers to strings.

```c
int main(int argc, char *argv[])
{
    printf("Argument count: %d\n", argc);
}
```

`argv[0]` conventionally contains the program name. User-supplied arguments begin at `argv[1]`. `argv[argc]` is a null pointer. The exact text in `argv[0]` is implementation-defined.

## Check the number of arguments

Before using `argv[1]`, verify the count is large enough.

```c
if (argc < 2) {
    fprintf(stderr, "Usage: app <name>\n");
    return 1;
}
printf("Hello, %s\n", argv[1]);
```

Arguments are strings, even when they look like numbers. They may contain spaces only when the invoking shell groups them as one argument with quoting.

## Parse numeric arguments

Use a conversion function that reports where parsing stopped and whether the value overflowed.

```c
errno = 0;
char *end = NULL;
long amount = strtol(argv[1], &end, 10);
if (end == argv[1] || *end != '\0' || errno == ERANGE) {
    fprintf(stderr, "Expected a whole number\n");
    return 1;
}
```

Include `<errno.h>`, `<stdlib.h>`, and `<stdio.h>`. Add application-specific range checks before using the value.

## Handle multiple arguments

Loop from index one to `argc - 1`; use `i < argc` so the loop never accesses the terminator at `argv[argc]` as a string.

```c
for (int i = 1; i < argc; i++) {
    printf("argument %d: %s\n", i, argv[i]);
}
```

The program may receive no user arguments, in which case this loop runs zero times.

## Example invocation

If the executable is named `app`, a shell invocation such as `app 42 report.txt` supplies three user-visible strings: `"42"` and `"report.txt"`, plus the implementation's program-name string in `argv[0]`.

## Solved review questions

1. **What does `argc` count?** The number of strings available through `argv`, including the program-name entry in the hosted environment.
2. **At what index do user arguments usually begin?** `argv[1]`.
3. **What is `argv[argc]`?** A null pointer that marks the end of the argument array.
4. **Are numeric command-line arguments already integers?** No. They are strings and need parsing and validation.
5. **Why check `argc` before reading `argv[1]`?** The user may not have supplied that argument.

## Solved exercises

1. **How many user-supplied arguments are present when `argc` is 4?** Three, at indexes 1, 2, and 3.
2. **How can a program print a usage hint when a required argument is missing?** Check `argc` first, write the expected command form to `stderr`, and return a failure status.
3. **Why check `*end == '\0'` after `strtol`?** To reject trailing characters such as `"12abc"`.
4. **How does a shell pass a filename containing spaces as one argument?** Quote it according to the shell's syntax, for example `"my report.txt"`.

## Solved coding challenge

Write a program that accepts one integer argument and prints its double, rejecting missing, malformed, or out-of-range input.

```c
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "Usage: app <integer>\n");
        return 1;
    }

    errno = 0;
    char *end = NULL;
    long value = strtol(argv[1], &end, 10);
    if (end == argv[1] || *end != '\0' || errno == ERANGE ||
        value < INT_MIN / 2L || value > INT_MAX / 2L) {
        fprintf(stderr, "Invalid or out-of-range integer\n");
        return 1;
    }

    printf("%ld\n", value * 2);
    return 0;
}
```

The range check ensures the doubled result fits in `int` range, while the parsed value and multiplication use `long`. On implementations where `long` cannot represent every `int` value, adjust parsing and checks to the platform's ranges.

| [Previous: Choose Fixed-Width Integer Types](112-choose-fixed-width-integer-types.md) | [All chapters](../README.md) | [Next: Understand Data Structures and Algorithms](114-understand-data-structures-and-algorithms.md) |
| --- | :---: | --- |

## References

- [main function parameters](https://en.cppreference.com/w/c/language/main_function)
