# 056 - Use Standard String Functions

**Course section:** C strings and input

**Prerequisites:** Chapter 052 - Store Text in a Character Array, Chapter 053 - End a C String with the Null Character, Chapter 054 - Visit String Characters with a Loop

**Core idea:** The `<string.h>` header provides common operations for null-terminated strings. These functions do not know the destination array capacity, so the program must ensure every operation stays within valid storage.

| [Previous: Write Special Characters in Strings](055-write-special-characters-in-strings.md) | [All chapters](../README.md) | [Next: Classify and Convert Characters](057-classify-and-convert-characters.md) |
| --- | :---: | ---: |

## Find string length with `strlen`

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char message[] = "Hello";
    printf("Length: %zu\n", strlen(message));
    return 0;
}
```

The length is 5 and excludes the terminating null character. The input must be a valid null-terminated string.

## Compare strings with `strcmp`

Do not use `==` to compare the contents of two character arrays. `strcmp` compares their character sequences and returns zero when the strings are equal.

```c
#include <string.h>

int same_name = strcmp("Mira", "Mira") == 0;
```

The result is true. A negative or positive return value means the first differing character sequence compares before or after the other according to the implementation's comparison rules. Do not expect exactly `-1` or `1`.

## Copy a string only when capacity is sufficient

`strcpy` copies the terminator too, but it does not know the destination capacity. The caller must ensure there is enough room.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    char destination[16];
    const char source[] = "C strings";

    if (strlen(source) + 1 <= sizeof destination) {
        strcpy(destination, source);
        puts(destination);
    }
    return 0;
}
```

The `+ 1` accounts for the null terminator. If the check fails, do not copy into the buffer.

## Join strings with `strcat` only with enough room

`strcat` appends a source string after the destination's terminator. The destination must already be a valid string and have capacity for both strings plus a terminator.

```c
char greeting[32] = "Hello, ";
const char name[] = "Asha";

if (strlen(greeting) + strlen(name) + 1 <= sizeof greeting) {
    strcat(greeting, name);
}
```

After the check, `greeting` contains `Hello, Asha`. In many programs, formatted output into a buffer with `snprintf` is easier to bound.

## Search for a character or substring

`strchr` locates a character, and `strstr` locates a substring. They return a pointer to the first match or a null pointer if no match exists.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char sentence[] = "Learn C step by step";
    const char *match = strstr(sentence, "step");
    if (match != NULL) {
        printf("Found: %s\n", match);
    }
    return 0;
}
```

The output starts at the match: `step by step`. Check for `NULL` before dereferencing or using the returned pointer.

## Know what `<string.h>` functions do not do

The standard string functions do not track buffer capacities, validate user input, or guarantee that source and destination overlap safely. Understand each function's preconditions, and choose a bounded approach when handling untrusted text.

## Solved review questions

1. **Which header declares `strlen` and `strcmp`?** `<string.h>`.
2. **Does `strlen` count the terminating null character?** No.
3. **How does `strcmp` indicate equal contents?** It returns zero.
4. **Does `strcpy` check whether the destination is large enough?** No. The caller must ensure sufficient capacity.
5. **What does `strstr` return if no match exists?** A null pointer.

## Solved exercises

1. **Compare two strings for equal content.** `strcmp(left, right) == 0`.
2. **How much capacity is needed to copy a string of length 12?** At least 13 characters, including the terminator.
3. **Check that appending `suffix` fits `buffer`.** Ensure `strlen(buffer) + strlen(suffix) + 1 <= sizeof buffer` before using `strcat`.
4. **How do you search for the first `@` in an email string?** `strchr(email, '@')`, then check whether the result is `NULL`.
5. **Does `strcmp(a, b) == 1` safely test that `a` comes after `b`?** No. Test `strcmp(a, b) > 0` instead.

## Solved coding challenge: create a bounded display label

Copy a short name into a fixed destination only if it fits, then print it.

```c
#include <stdio.h>
#include <string.h>

int main(void)
{
    const char source[] = "Nova";
    char display_name[12];
    size_t required = strlen(source) + 1;

    if (required > sizeof display_name) {
        puts("Name does not fit.");
        return 1;
    }

    strcpy(display_name, source);
    printf("Display name: %s\n", display_name);
    return 0;
}
```

The program prints `Display name: Nova`. It computes the required capacity including the terminator and checks before copying.

| [Previous: Write Special Characters in Strings](055-write-special-characters-in-strings.md) | [All chapters](../README.md) | [Next: Classify and Convert Characters](057-classify-and-convert-characters.md) |
| --- | :---: | ---: |

## References

- [String library](https://en.cppreference.com/w/c/string/byte)
