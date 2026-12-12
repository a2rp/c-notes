# 059 - Read and Validate User Input

**Course section:** C strings and input

**Prerequisites:** Chapter 052 - Store Text in a Character Array, Chapter 056 - Use Standard String Functions, Chapter 057 - Classify and Convert Characters

**Core idea:** Input is data that may be missing, malformed, or too large. Check whether a read succeeded, bound text input to the buffer, and validate converted values before using them.

| [Previous: Store Several Strings in an Array](058-store-several-strings-in-an-array.md) | [All chapters](../README.md) | [Next: Inspect a Value's Memory Address](060-inspect-a-values-memory-address.md) |
| --- | :---: | ---: |

## Read one character with `getchar`

`getchar` returns an `int` so it can represent every input byte value and the special `EOF` result.

```c
#include <stdio.h>

int main(void)
{
    int input = getchar();
    if (input == EOF) {
        puts("No character was read.");
        return 1;
    }
    printf("You entered: %c\n", input);
    return 0;
}
```

Do not convert the result to `char` before checking for `EOF`.

## Check the return value of `scanf`

`scanf` reports how many input items it successfully assigned. Check that count before using the variables.

```c
#include <stdio.h>

int main(void)
{
    int age;
    printf("Age: ");
    if (scanf("%d", &age) != 1) {
        puts("Please enter a whole number.");
        return 1;
    }
    printf("Next year: %d\n", age + 1);
    return 0;
}
```

The `&` operator supplies the address where `scanf` should store the result. A later pointer chapter explains addresses in detail.

## Bound text scans

An unbounded `%s` can write past the destination array. Provide a field width that leaves space for the null terminator:

```c
char name[32];
if (scanf("%31s", name) == 1) {
    printf("Hello, %s\n", name);
}
```

This reads one whitespace-delimited word with at most 31 characters. It does not read a full line containing spaces, and extra characters may remain in the input stream.

## Read a line with `fgets`

`fgets` reads at most `capacity - 1` characters and then adds a null terminator when it succeeds.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char line[80];
    if (fgets(line, sizeof line, stdin) == NULL) {
        puts("No line was read.");
        return 1;
    }

    line[strcspn(line, "\n")] = '\0';
    printf("Line: %s\n", line);
    return 0;
}
```

`strcspn` finds the first newline or the string terminator. If there is no newline in the buffer, the expression points to the existing terminator and safely assigns zero there. If a line is longer than the buffer, the remaining part stays in the input stream and needs deliberate handling.

## Parse an integer from a line

For robust numeric text input, read a line and convert it with `strtol`, then check whether conversion succeeded and whether the result fits the destination type.

```c
#include <errno.h>
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>

int main(void)
{
    char line[80];
    if (fgets(line, sizeof line, stdin) == NULL) {
        return 1;
    }

    errno = 0;
    char *end = NULL;
    long value = strtol(line, &end, 10);

    while (*end != '\0' && isspace((unsigned char)*end)) {
        end++;
    }

    if (end == line || *end != '\0' || errno == ERANGE ||
        value < INT_MIN || value > INT_MAX) {
        puts("Enter one valid integer in range.");
        return 1;
    }

    printf("Accepted: %ld\n", value);
    return 0;
}
```

This rejects empty input, trailing non-whitespace text, overflow reported by `strtol`, and values outside `int` range. It accepts surrounding whitespace.

## Handle leftover newline characters

Mixing `scanf` and `fgets` can surprise beginners because formatted input may leave the newline in the stream. A following `fgets` can then read that leftover newline as an empty line. For new programs, consistently reading complete lines and parsing them is often easier to reason about.

## Solved review questions

1. **Why does `getchar` return `int`?** To represent all character input values and `EOF` distinctly.
2. **What should be checked after `scanf("%d", &value)`?** That it returned 1 before using `value`.
3. **What does `%31s` protect when reading into `char name[32]`?** It limits visible input to 31 characters, leaving room for the terminator.
4. **How many characters can `fgets(buffer, sizeof buffer, stdin)` store from the line?** At most buffer capacity minus one, plus the terminator.
5. **Why validate the `strtol` end pointer?** It shows whether digits were parsed and whether unexpected trailing characters remain.

## Solved exercises

1. **Read an integer and reject failed `scanf` input.** Check `scanf("%d", &number) == 1` before using it.
2. **Read one word into `char word[20]` with a width limit.** Use `scanf("%19s", word)` and check the return value.
3. **Read a full line into `char line[100]`.** Use `fgets(line, sizeof line, stdin)` and check for `NULL`.
4. **Why can a `scanf("%s", name)` without width be unsafe?** An arbitrarily long token can overflow the destination array.
5. **How should malformed numeric text be handled?** Reject it and request or report valid input rather than using an uninitialized or partial value.

## Solved coding challenge: validate a whole-number quantity

Read one line, convert it to an integer, and accept only a quantity from 1 through 100.

```c
#include <ctype.h>
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    char line[80];
    if (fgets(line, sizeof line, stdin) == NULL) {
        puts("Input was not available.");
        return 1;
    }

    errno = 0;
    char *end = NULL;
    long quantity = strtol(line, &end, 10);
    while (*end != '\0' && isspace((unsigned char)*end)) {
        end++;
    }

    if (end == line || *end != '\0' || errno == ERANGE ||
        quantity < 1 || quantity > 100) {
        puts("Enter a whole-number quantity from 1 through 100.");
        return 1;
    }

    printf("Accepted quantity: %ld\n", quantity);
    return 0;
}
```

The solution checks line input, conversion, trailing text, conversion range, and the required business range before using the quantity.

| [Previous: Store Several Strings in an Array](058-store-several-strings-in-an-array.md) | [All chapters](../README.md) | [Next: Inspect a Value's Memory Address](060-inspect-a-values-memory-address.md) |
| --- | :---: | ---: |

## References

- [scanf](https://en.cppreference.com/w/c/io/fscanf)
