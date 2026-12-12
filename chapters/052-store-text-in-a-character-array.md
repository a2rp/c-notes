# 052 - Store Text in a Character Array

**Course section:** C strings and input

**Prerequisites:** Chapter 016 - Store One Character at a Time, Chapter 047 - Store Several Values in an Array

**Core idea:** C does not have a built-in string object. A C string is a sequence of `char` values ending with a zero-valued null character, written as a backslash followed by zero. Its array must have room for that terminator.

| [Previous: Arrange Data in a Two-Dimensional Array](051-arrange-data-in-a-two-dimensional-array.md) | [All chapters](../README.md) | [Next: End a C String with the Null Character](053-end-a-c-string-with-the-null-character.md) |
| --- | :---: | ---: |

## Store a string literal in an array

```c
char city[] = "Pune";
```

The compiler creates a character array containing `P`, `u`, `n`, `e`, and the terminating null character. The array size is five even though the visible text has four characters.

## Reserve capacity for text

```c
char nickname[16] = "Mira";
```

This array can hold at most 15 visible characters plus the required terminator when used as a string. Keep the actual content within the array's capacity.

## Print a C string

Use `%s` with `printf` to print a null-terminated character sequence:

```c
#include <stdio.h>

int main(void)
{
    char greeting[] = "Hello, C";
    printf("%s\n", greeting);
    return 0;
}
```

`printf` continues reading characters until it finds a null terminator. Passing an array that is not properly terminated can make it read beyond the array, which is undefined behavior.

## Character array versus pointer to a string literal

These declarations are different:

```c
char message[] = "Ready";
const char *label = "Ready";
```

`message` is a modifiable array initialized with a copy of the characters. `label` points to a string literal, which must not be modified. Use `const char *` for a pointer to a string literal.

## Modify an array's characters

```c
char code[] = "CAT";
code[0] = 'B';
printf("%s\n", code);
```

The output is `BAT`. The array is modifiable and still ends with its original null character.

## Include the terminator in capacity planning

For a text value containing `n` characters, the array needs room for at least `n + 1` elements. The extra element stores the zero-valued null terminator.

```c
char initials[3] = "AB";
```

The array stores `A`, `B`, and the terminator. A two-element array would not have enough room for this C string.

## Solved review questions

1. **What is a C string?** A character sequence terminated by a null character.
2. **How many elements does `char city[] = "Pune";` have?** Five: four visible letters and the terminator.
3. **How many visible characters fit in `char name[10]` as a string?** At most nine, leaving one element for the terminator.
4. **Can a string literal be modified through `char *p = "Hi"`?** No. Modifying a string literal has undefined behavior; use `const char *` to express that it is read-only.
5. **What does `%s` expect?** A pointer to a valid null-terminated character sequence.

## Solved exercises

1. **Declare a string containing `Code`.** `char word[] = "Code";`.
2. **How many elements are needed to store up to 20 visible characters?** 21, including the terminator.
3. **Change the first character of `char word[] = "Map"` to `C`.** `word[0] = 'C';`.
4. **How many visible characters can `char title[32]` hold as a string?** Up to 31.
5. **Why must a `%s` argument be null-terminated?** Printing stops at the terminator; without one it can read beyond the valid array.

## Solved coding challenge: build a short label

Create a modifiable label array, update one character, and print it as a string.

```c
#include <stdio.h>

int main(void)
{
    char label[] = "BOX";
    label[0] = 'P';
    label[2] = 'N';

    printf("Label: %s\n", label);
    return 0;
}
```

The output is `Label: PON`. The array has room for all three letters and its terminator, so changing the visible characters preserves a valid string.

| [Previous: Arrange Data in a Two-Dimensional Array](051-arrange-data-in-a-two-dimensional-array.md) | [All chapters](../README.md) | [Next: End a C String with the Null Character](053-end-a-c-string-with-the-null-character.md) |
| --- | :---: | ---: |

## References

- [Character strings](https://en.cppreference.com/w/c/language/string_literal)
