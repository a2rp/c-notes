# 100 - Validate User Input Safely

**Course section:** Errors and debugging

**Prerequisites:** Chapter 058 - Read User Input, Chapter 099 - Report and Handle C Errors

**Core idea:** Input is untrusted text until the program has read it, parsed it, and checked its format and allowed range. Use bounded input functions and verify every conversion result.

| [Previous: Report and Handle C Errors](099-report-and-handle-c-errors.md) | [All chapters](../README.md) | [Next: Solve Problems with a Clear Process](101-solve-problems-with-a-clear-process.md) |
| --- | :---: | --- |

## Why `scanf` needs checking

`scanf` returns the number of successful assignments. If input does not match the requested format, later code must not assume the destination was updated.

```c
int age;
if (scanf("%d", &age) != 1) {
    puts("Enter a whole number.");
    return 1;
}
```

This is better than ignoring the return value, but line-based input with `fgets` and explicit parsing provides more control over trailing characters and long lines.

## Read a bounded line

`fgets` reads at most `capacity - 1` characters and adds a terminating null character on success.

```c
char line[100];
if (fgets(line, sizeof line, stdin) == NULL) {
    /* End of input or read error. */
    return 1;
}
```

If a line fills the buffer without a newline, the input may have been truncated. Decide whether to reject the extra text or read and discard the remainder before the next prompt.

## Parse an integer with `strtol`

`strtol` provides an end pointer and range reporting. A robust parser checks that at least one digit was consumed, that no unexpected trailing text remains, and that the result fits the application's range.

```c
#include <ctype.h>
#include <errno.h>
#include <limits.h>
#include <stdlib.h>

int parse_age(const char *text, int *age)
{
    if (text == NULL || age == NULL) return 0;

    errno = 0;
    char *end = NULL;
    long value = strtol(text, &end, 10);
    if (end == text || errno == ERANGE || value < 0 || value > 130) return 0;
    while (isspace((unsigned char)*end)) end++;
    if (*end != '\0') return 0;

    *age = (int)value;
    return 1;
}
```

The parser accepts surrounding trailing whitespace, but not extra non-whitespace characters. The cast to `unsigned char` before `isspace` avoids undefined behavior for negative `char` values.

## Validate in layers

Separate input checks into steps:

1. **Read:** Did a line arrive without an I/O error?
2. **Parse:** Does it contain the expected kind of value?
3. **Range-check:** Is the value allowed by this program?
4. **Use:** Only then pass it into calculations or array indexes.

For a menu choice in the range 1 through 4, parsing `9` succeeds as an integer but fails the program's range rule. Syntax validity and application validity are different checks.

## Validate strings and lengths

Before copying user text into a fixed-size array, check its length and ensure a terminator fits. Prefer bounded input and copy functions; do not assume a string fits because it usually does.

```c
if (strlen(name) >= sizeof destination) {
    /* Reject a name that cannot fit with its terminator. */
}
```

`strlen` requires a valid null-terminated string. If input was not safely terminated, do not call it blindly.

## Solved review questions

1. **What does successful integer parsing prove?** Only that an integer token was read; the value may still be outside the application's allowed range.
2. **Why check `scanf`'s return value?** To know whether the requested conversion actually assigned a value.
3. **What does `strtol`'s end pointer indicate?** Where parsing stopped, which helps reject empty or trailing-invalid input.
4. **Why cast a `char` to `unsigned char` before `isspace`?** The character classification functions accept `EOF` or values representable as `unsigned char`.
5. **What if `fgets` does not read a newline into the buffer?** The line may be longer than the buffer or end at EOF; the program should handle truncation deliberately.

## Solved exercises

1. **A menu input parses to 8 but allowed choices are 1-4. Is it valid?** The syntax is valid, but the value fails the application's range validation.
2. **What should a program do when `scanf("%d", &n)` returns 0?** Do not use `n` as newly read data; report or recover from invalid input.
3. **How can `strtol` reject `"42abc"`?** After optional whitespace, check that `*end == '\0'`.
4. **Why use a width or bounded function for text input?** To prevent writing beyond the destination buffer.

## Solved coding challenge

Implement a parser for a menu option from 1 through 5, allowing surrounding whitespace but rejecting other characters.

```c
int parse_menu_choice(const char *text, int *choice)
{
    if (text == NULL || choice == NULL) return 0;

    errno = 0;
    char *end = NULL;
    long value = strtol(text, &end, 10);
    if (end == text || errno == ERANGE || value < 1 || value > 5) return 0;
    while (isspace((unsigned char)*end)) end++;
    if (*end != '\0') return 0;

    *choice = (int)value;
    return 1;
}
```

Include `<ctype.h>`, `<errno.h>`, and `<stdlib.h>`. The function writes to `*choice` only after all checks pass, so a failed parse leaves the caller's previous value untouched.

| [Previous: Report and Handle C Errors](099-report-and-handle-c-errors.md) | [All chapters](../README.md) | [Next: Solve Problems with a Clear Process](101-solve-problems-with-a-clear-process.md) |
| --- | :---: | --- |

## References

- [CERT C input validation](https://wiki.sei.cmu.edu/confluence/display/c/STR31-C.+Guarantee+that+storage+for+strings+has+sufficient+space+for+character+data+and+the+null+terminator)
