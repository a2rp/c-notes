# 057 - Classify and Convert Characters

**Course section:** C strings and input

**Prerequisites:** Chapter 016 - Store One Character at a Time, Chapter 054 - Visit String Characters with a Loop

**Core idea:** The `<ctype.h>` functions classify characters and convert letter case. Pass `EOF` or a value representable as `unsigned char` to these functions to avoid undefined behavior with negative plain `char` values.

| [Previous: Use Standard String Functions](056-use-standard-string-functions.md) | [All chapters](../README.md) | [Next: Store Several Strings in an Array](058-store-several-strings-in-an-array.md) |
| --- | :---: | ---: |

## Classify a character

Functions such as `isalpha`, `isdigit`, and `isspace` return zero for false and nonzero for true.

```c
#include <ctype.h>
#include <stdio.h>

int main(void)
{
    char symbol = '7';
    if (isdigit((unsigned char)symbol)) {
        puts("The character is a digit.");
    }
    return 0;
}
```

The cast to `unsigned char` is important when a plain `char` may hold a negative value. The ctype functions accept only `EOF` or a value representable as `unsigned char`.

## Common classification functions

| Function | True when the input is... |
| --- | --- |
| `isalpha` | An alphabetic letter in the current locale |
| `isdigit` | A decimal digit character |
| `isalnum` | A letter or decimal digit |
| `isspace` | A whitespace character |
| `islower` | A lowercase letter |
| `isupper` | An uppercase letter |
| `ispunct` | A printable punctuation character |

Include `<ctype.h>` for these declarations. Their result is a nonzero value when the classification is true, not necessarily exactly 1.

## Convert case with `toupper` and `tolower`

```c
#include <ctype.h>
#include <stdio.h>

int main(void)
{
    char original = 'm';
    int uppercase = toupper((unsigned char)original);
    int lowercase = tolower((unsigned char)'Q');

    printf("Upper: %c\n", uppercase);
    printf("Lower: %c\n", lowercase);
    return 0;
}
```

The program prints `M` and `q`. The conversion functions return `int` to support `EOF` and the full unsigned character range.

## Normalize a string in place

If the string is stored in a modifiable array, convert each character while preserving the terminator:

```c
#include <ctype.h>

void make_lowercase(char text[])
{
    for (size_t index = 0; text[index] != '\0'; index++) {
        text[index] = (char)tolower((unsigned char)text[index]);
    }
}
```

The cast for the function argument makes it valid. The result is converted back to `char` for storage. Locale-specific and multibyte text require more advanced handling; this basic example is for single-byte characters.

## Process input returned by `getchar`

Keep the result of `getchar` in an `int` until checking for `EOF`:

```c
int input = getchar();
if (input != EOF && isspace((unsigned char)input)) {
    puts("Whitespace was entered.");
}
```

Converting to `char` before checking `EOF` can lose the distinction between an input character and end-of-file.

## Solved review questions

1. **Which header declares `isdigit` and `toupper`?** `<ctype.h>`.
2. **What arguments may a ctype function receive?** `EOF` or a value representable as `unsigned char`.
3. **Why cast a possibly signed `char` before classifying it?** A negative value other than `EOF` is not a valid argument and can cause undefined behavior.
4. **What type does `getchar` return?** `int`.
5. **Does `isalpha` necessarily return exactly 1 when true?** No. It returns a nonzero value.

## Solved exercises

1. **Check if `ch` is whitespace.** `isspace((unsigned char)ch) != 0`.
2. **Convert `letter` to uppercase.** `toupper((unsigned char)letter)`.
3. **How do you check `getchar` for end-of-file?** Store the result in `int` and compare it with `EOF`.
4. **Convert every character in a writable string to lowercase.** Loop to `\0` and assign `(char)tolower((unsigned char)text[index])`.
5. **Can `tolower` correctly process every Unicode character in a UTF-8 string one byte at a time?** No. UTF-8 characters may span multiple bytes and need Unicode-aware processing.

## Solved coding challenge: count letters and digits

Scan a known null-terminated string and count its letters, digits, and spaces.

```c
#include <ctype.h>
#include <stdio.h>

int main(void)
{
    const char text[] = "Room 204 is ready";
    size_t letters = 0;
    size_t digits = 0;
    size_t spaces = 0;

    for (size_t index = 0; text[index] != '\0'; index++) {
        unsigned char current = (unsigned char)text[index];
        if (isalpha(current)) letters++;
        if (isdigit(current)) digits++;
        if (isspace(current)) spaces++;
    }

    printf("Letters: %zu\nDigits: %zu\nSpaces: %zu\n",
           letters, digits, spaces);
    return 0;
}
```

The result is 11 letters, 3 digits, and 3 spaces. Each classification receives an `unsigned char` value.

| [Previous: Use Standard String Functions](056-use-standard-string-functions.md) | [All chapters](../README.md) | [Next: Store Several Strings in an Array](058-store-several-strings-in-an-array.md) |
| --- | :---: | ---: |

## References

- [<ctype.h> character handling](https://en.cppreference.com/w/c/string/byte)
