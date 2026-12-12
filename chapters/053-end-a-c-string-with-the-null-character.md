# 053 - End a C String with the Null Character

**Course section:** C strings and input

**Prerequisites:** Chapter 016 - Store One Character at a Time, Chapter 052 - Store Text in a Character Array

**Core idea:** The null character `\0` marks the end of a C string. It is part of the array but is not part of the visible text, and string functions depend on finding it before the array ends.

| [Previous: Store Text in a Character Array](052-store-text-in-a-character-array.md) | [All chapters](../README.md) | [Next: Visit String Characters with a Loop](054-visit-string-characters-with-a-loop.md) |
| --- | :---: | ---: |

## Write the null character

The escape sequence `\0` represents the zero-valued null character in a character literal:

```c
char terminator = '\0';
```

This is different from the character `'0'`, which is a visible digit, and the character `'\n'`, which is a newline.

## See the terminator in an initialized string

```c
char word[] = "Sun";
```

The array contains three letters followed by a null terminator.

You can show the character codes as integers for the basic execution character set:

```c
#include <stdio.h>

int main(void)
{
    char word[] = "Sun";
    for (size_t index = 0; index < sizeof word; index++) {
        printf("%d\n", (unsigned char)word[index]);
    }
    return 0;
}
```

The final printed value is zero. Numeric codes for visible characters are implementation-dependent beyond the standard guarantees.

## The terminator is not the array's capacity

An array can have unused space after the current string terminator:

```c
char label[12] = "Go";
```

The current string ends at index 2, where the terminator is stored. The array has room for up to 11 visible characters, as long as any later edits preserve a terminator within the array.

## String length and array size differ

`strlen` counts visible characters before the terminator. `sizeof` on an array counts all elements in the array, including unused capacity and the terminator.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char label[12] = "Go";
    printf("Text length: %zu\n", strlen(label));
    printf("Array elements: %zu\n", sizeof label);
    return 0;
}
```

This prints a string length of 2 and an array size of 12 elements. The `strlen` function requires a valid null-terminated string.

## Do not lose the terminator

If the terminator is overwritten, string functions continue reading beyond the intended text until they encounter another zero byte. This may read outside the array and cause undefined behavior.

```c
char code[4] = "ABC";
/* code[3] is the terminator. Do not replace it if code must stay a string. */
```

For three visible characters, all four elements are needed. A buffer used for string output must always contain a terminator within its bounds.

## Initialize a character buffer safely

```c
char buffer[20] = {0};
```

This initializes every element to zero, so the initial string is empty. When adding text later, ensure the new content fits and keep a terminator.

## Solved review questions

1. **What does `\0` represent?** The zero-valued null character used to mark the end of a C string.
2. **Is `'0'` the same character as `\0`?** No. `'0'` is a visible digit; `\0` is the string terminator.
3. **Does `strlen` include the terminator in its result?** No.
4. **Does `sizeof label` on an array include unused capacity?** Yes, it reports the full array size in C bytes, and each `char` is one C byte.
5. **What can happen if a string has no terminator within its array?** String operations may read out of bounds, causing undefined behavior.

## Solved exercises

1. **How many array elements are needed for `"Tree"`?** Five, including the terminator.
2. **What is `strlen("Hi")`?** 2.
3. **What is the array size in `char text[20] = "Hi";`?** 20 `char` elements, even though the current string length is 2.
4. **How do you initialize all 8 elements of a char array to zero?** `char text[8] = {0};`.
5. **Why should you not overwrite the final element of `char word[4] = "Cat";` with a visible letter?** That element stores the terminator needed to keep the array a valid C string.

## Solved coding challenge: compare string length and capacity

Print the visible string length and total array capacity for a short label.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char label[16] = "Ready";
    size_t visible_length = strlen(label);
    size_t capacity = sizeof label;

    printf("Label: %s\n", label);
    printf("Visible characters: %zu\n", visible_length);
    printf("Array capacity: %zu char elements\n", capacity);
    return 0;
}
```

The visible length is 5 and the array capacity is 16. The array has extra space, and the initial string still ends at its null terminator.

| [Previous: Store Text in a Character Array](052-store-text-in-a-character-array.md) | [All chapters](../README.md) | [Next: Visit String Characters with a Loop](054-visit-string-characters-with-a-loop.md) |
| --- | :---: | ---: |

## References

- [Null-terminated byte strings](https://en.cppreference.com/w/c/string/byte)
