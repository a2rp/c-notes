# 054 - Visit String Characters with a Loop

**Course section:** C strings and input

**Prerequisites:** Chapter 043 - Repeat a Counted Task with `for`, Chapter 052 - Store Text in a Character Array, Chapter 053 - End a C String with the Null Character

**Core idea:** A loop can visit the characters in a valid C string until it reaches the null terminator. Stop at `\0`, not at the array's capacity, unless the task intentionally processes the entire buffer.

| [Previous: End a C String with the Null Character](053-end-a-c-string-with-the-null-character.md) | [All chapters](../README.md) | [Next: Write Special Characters in Strings](055-write-special-characters-in-strings.md) |
| --- | :---: | ---: |

## Visit characters until the terminator

```c
#include <stdio.h>

int main(void)
{
    char word[] = "Cedar";
    size_t index = 0;

    while (word[index] != '\0') {
        printf("%c\n", word[index]);
        index++;
    }
    return 0;
}
```

The loop prints one character per line and stops at the terminator. The string must be valid and terminated within its array.

## Use a `for` loop for a known string

The length can be measured with `strlen` from `<string.h>`:

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char word[] = "Cedar";
    size_t length = strlen(word);

    for (size_t index = 0; index < length; index++) {
        putchar(word[index]);
        putchar('\n');
    }
    return 0;
}
```

`strlen` scans for the terminator, so it also requires a valid string. For code that only needs one pass, a `while` loop can avoid scanning twice.

## Count visible characters

```c
char message[] = "hello";
size_t letters = 0;
while (message[letters] != '\0') {
    letters++;
}
```

The count is 5. This recreates the basic behavior of `strlen` for learning. In normal code, use the standard library function where appropriate.

## Modify characters in a writable array

```c
char word[] = "world";
for (size_t index = 0; word[index] != '\0'; index++) {
    if (word[index] == 'w') {
        word[index] = 'W';
    }
}
printf("%s\n", word);
```

The output is `World`. This works because `word` is a modifiable array. Do not modify a string literal through a pointer.

## Do not confuse capacity with length

```c
char name[20] = "Li";
```

The array has capacity for 20 characters, but the current string has length 2. A loop over the entire capacity would also visit unused zero-initialized elements only because this initializer zeros them. For a partially initialized or reused buffer, process the string up to the terminator or track the initialized length.

## Solved review questions

1. **What marks the end of a C string during traversal?** The null terminator `\0`.
2. **How many visible characters does `"Cedar"` contain?** Five.
3. **What does `strlen` return?** The number of characters before the terminator.
4. **Why can looping to the full array capacity be wrong?** The current text may end earlier, or later elements may not contain initialized character data.
5. **Can a loop modify characters in a string literal?** No. Modify a writable character array instead.

## Solved exercises

1. **Print every character of `"Hi"` on one line.** Loop while the element is not `\0` and call `putchar` for each character.
2. **Count the characters in `"array"`.** The count is 5, excluding the terminator.
3. **Change all `a` characters in a writable string to `A`.** Loop to the terminator and replace matching elements.
4. **What length does `strlen` return for an empty string `""`?** 0.
5. **Why does a character loop need a valid terminator?** Otherwise it may continue reading beyond the array.

## Solved coding challenge: count vowels in a word

Scan a writable word and count the lowercase vowels.

```c
#include <stdio.h>

int main(void)
{
    char word[] = "education";
    size_t vowel_count = 0;

    for (size_t index = 0; word[index] != '\0'; index++) {
        char current = word[index];
        if (current == 'a' || current == 'e' || current == 'i' ||
            current == 'o' || current == 'u') {
            vowel_count++;
        }
    }

    printf("Vowels: %zu\n", vowel_count);
    return 0;
}
```

The result is 5. The loop checks each visible character and stops before processing the terminator.

| [Previous: End a C String with the Null Character](053-end-a-c-string-with-the-null-character.md) | [All chapters](../README.md) | [Next: Write Special Characters in Strings](055-write-special-characters-in-strings.md) |
| --- | :---: | ---: |

## References

- [C strings](https://en.cppreference.com/w/c/string/byte)
