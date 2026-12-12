# 006 - Print Program Output

**Course section:** C foundations

**Prerequisites:** Chapter 004 - Read and Write Basic C Syntax, Chapter 005 - Organize Instructions as C Statements

**Core idea:** C writes output with standard library functions. `printf` can combine text with formatted values, while `puts` and `putchar` are convenient for simpler output.

| [Previous: Organize Instructions as C Statements](005-organize-instructions-as-c-statements.md) | [All chapters](../README.md) | [Next: Place Output on New Lines](007-place-output-on-new-lines.md) |
| --- | :---: | ---: |

## Include the standard output declarations

Programs that use `printf`, `puts`, or `putchar` include `<stdio.h>`:

```c
#include <stdio.h>

int main(void)
{
    puts("Ready to print.");
    return 0;
}
```

The header provides declarations so the compiler can check calls to those library functions.

## Use `printf` for formatted output

`printf` reads a format string. Ordinary characters are printed as written. Conversion specifiers such as `%d` are replaced with values supplied after the format string:

```c
#include <stdio.h>

int main(void)
{
    int chapters = 6;
    printf("Chapters completed: %d", chapters);
    return 0;
}
```

The number and types of values must match the conversion specifiers. A mismatch can cause undefined behavior. Compiler warnings can catch many format mistakes.

## Match common format specifiers

```c
#include <stdio.h>

int main(void)
{
    char initial = 'M';
    int pages = 128;
    double rating = 4.75;
    const char title[] = "C Field Notes";

    printf("Initial: %c\n", initial);
    printf("Pages: %d\n", pages);
    printf("Rating: %.2f\n", rating);
    printf("Title: %s\n", title);
    return 0;
}
```

Common examples here are `%c` for a character, `%d` for an `int`, `%f` for a floating-point value passed to `printf`, and `%s` for a null-terminated string. `%.2f` prints two digits after the decimal point. Later chapters cover the underlying types in detail.

## Use `puts` for a whole string

`puts` writes a string and then adds a newline:

```c
puts("First message");
puts("Second message");
```

It does not format integer or floating-point arguments. For a single character, use `putchar`:

```c
putchar('A');
putchar('B');
```

These calls write `AB` without automatically adding a newline. The next chapter focuses on line breaks.

## Keep format strings under your control

Use a fixed format string and pass variable text as a value:

```c
const char message[] = "Practice safely";
printf("%s", message);
```

Do not pass untrusted text as the format string itself. If text contains `%` characters, a formatting function may treat them as conversion instructions. A fixed format string keeps those characters as ordinary data.

## Solved review questions

1. **Which header declares `printf`?** `<stdio.h>`.
2. **What does `%d` format in these examples?** An `int` value.
3. **Which function writes a string and adds a newline?** `puts`.
4. **What does `%.2f` request from `printf`?** A floating-point value printed with two digits after the decimal point.
5. **Why must format specifiers match argument types?** A mismatch can make the call undefined and produce incorrect output.

## Solved exercises

1. **Print an integer variable `count` with a label.** Use `printf("Count: %d", count);`.
2. **Print a character variable `grade`.** Use `printf("Grade: %c", grade);`.
3. **Print a `double` with one digit after the decimal point.** Use `printf("%.1f", value);`.
4. **Print a string with no formatting.** Use `puts(text);` if an added newline is acceptable, or `printf("%s", text);` otherwise.
5. **A string from an unknown source is used as `printf(user_text);`. What should change?** Use a fixed format string such as `printf("%s", user_text);`.

## Solved coding challenge: print a compact book card

```c
#include <stdio.h>

int main(void)
{
    const char title[] = "River of Stars";
    char category = 'F';
    int pages = 240;
    double progress = 62.5;

    printf("Title: %s\n", title);
    printf("Category code: %c\n", category);
    printf("Pages: %d\n", pages);
    printf("Progress: %.1f%%\n", progress);
    return 0;
}
```

Expected output:

```text
Title: River of Stars
Category code: F
Pages: 240
Progress: 62.5%
```

In a `printf` format string, `%%` prints a literal percent sign. The other specifiers match the types of their values.

| [Previous: Organize Instructions as C Statements](005-organize-instructions-as-c-statements.md) | [All chapters](../README.md) | [Next: Place Output on New Lines](007-place-output-on-new-lines.md) |
| --- | :---: | ---: |

## References

- [printf](https://en.cppreference.com/w/c/io/fprintf)
