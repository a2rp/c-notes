# 016 - Store One Character at a Time

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type

**Core idea:** A `char` object stores one character-sized integer value. Character literals use single quotes, and standard character functions can classify or convert character values safely when given `EOF` or a value representable as `unsigned char`.

| [Previous: Choose a C Data Type](015-choose-a-c-data-type.md) | [All chapters](../README.md) | [Next: Work with Whole Numbers](017-work-with-whole-numbers.md) |
| --- | :---: | ---: |

## Declare a character

Use `char` when one value represents a single character, such as a grade, menu choice, or punctuation mark.

```c
#include <stdio.h>

int main(void)
{
    char grade = 'A';
    char answer = 'y';
    char punctuation = '!';

    printf("Grade: %c\n", grade);
    printf("Answer: %c\n", answer);
    printf("Punctuation: %c\n", punctuation);
    return 0;
}
```

Each literal has a single quote on each side. A character literal such as `'A'` is an integer character constant in C; assigning it to `char` stores its value in a character object.

## Character and string literals are different

Single quotes represent a character constant. Double quotes represent a string literal, which is an array of characters ending with a null character.

```c
char initial = 'M';
char name[] = "Mina";
```

`initial` stores one character. `name` stores the sequence `M`, `i`, `n`, `a`, followed by the string terminator `\0`. Do not assign a multi-character string such as `"Mina"` to one `char`.

## Use common escape sequences

Some characters need an escape sequence inside a literal:

| Escape | Meaning |
| --- | --- |
| `\n` | Newline |
| `\t` | Horizontal tab |
| `\\` | Backslash character |
| `\'` | Single quote character |
| `\"` | Double quote character |
| `\0` | Null character value |

```c
#include <stdio.h>

int main(void)
{
    char quote = '\'';
    char backslash = '\\';

    printf("Quote mark: %c\n", quote);
    printf("Backslash: %c\n", backslash);
    printf("First\tSecond\n");
    return 0;
}
```

The escaped quote lets the compiler tell that the quote is part of the character, not the end of the literal.

## Characters are integer values too

A character value can be printed as a character with `%c` or as an integer with `%d` after conversion to `int`:

```c
#include <stdio.h>

int main(void)
{
    char letter = 'A';

    printf("As a character: %c\n", letter);
    printf("As an integer value: %d\n", (int)letter);
    return 0;
}
```

The integer value depends on the execution character set used by the implementation. ASCII-compatible systems commonly show 65 for `A`, but portable C code should not assume that every implementation uses ASCII numeric values.

## Compare character values

Character values can be compared. For the basic execution character set, the decimal digits are consecutive and ordered, so a range test can recognize those digits.

```c
char symbol = '7';
if (symbol >= '0' && symbol <= '9') {
    printf("It is a basic decimal digit.\n");
}
```

For broader character classification, use `<ctype.h>` rather than hand-written assumptions about alphabetic ranges. Pass either `EOF` or a value representable as `unsigned char` to functions such as `isalpha` and `toupper`.

```c
#include <ctype.h>
#include <stdio.h>

int main(void)
{
    char input = 'b';
    int upper = toupper((unsigned char)input);

    printf("Uppercase: %c\n", upper);
    printf("Is alphabetic: %s\n",
           isalpha((unsigned char)input) ? "yes" : "no");
    return 0;
}
```

Casting to `unsigned char` avoids passing a negative plain `char` value to a character classification function on systems where plain `char` is signed.

## Read one character from standard input

`getchar` returns an `int`, not a `char`, because it must represent every possible unsigned character value and the special `EOF` result.

```c
#include <stdio.h>

int main(void)
{
    int input = getchar();

    if (input == EOF) {
        puts("No character was read.");
        return 0;
    }

    printf("You entered: %c\n", input);
    return 0;
}
```

When typing into a terminal, input may not be delivered to the program until Enter is pressed. The chapter on user input will cover input handling more fully.

## Solved review questions

1. **Which quotes are used for a single character literal?** Single quotes, as in `'K'`.
2. **How is a string literal different from a character literal?** A string contains a sequence of characters and a terminating null character; a `char` object stores one character-sized value.
3. **What does `\\` represent inside a character literal?** One backslash character.
4. **Why does `getchar` return `int`?** It must represent all character results and the distinct `EOF` value.
5. **Why cast a possibly signed `char` to `unsigned char` before calling `toupper`?** The ctype functions require `EOF` or a value representable as `unsigned char`.

## Solved exercises

1. **Declare the character `Z`.** `char letter = 'Z';`.
2. **Declare a single quote character.** `char quote = '\'';`.
3. **Print a tab between two words.** `printf("left\tright\n");`.
4. **Print a character and its integer value.** Use `printf("%c %d\n", letter, (int)letter);`. The numeric result is implementation-dependent beyond the guaranteed character set rules.
5. **Check whether `candidate` is a decimal digit using `<ctype.h>`.** Use `isdigit((unsigned char)candidate) != 0`.

## Solved coding challenge: normalize a menu choice

Read one character, convert it to uppercase safely, and report whether it requests the start action.

```c
#include <ctype.h>
#include <stdio.h>

int main(void)
{
    int input = getchar();

    if (input == EOF) {
        puts("No choice was provided.");
        return 0;
    }

    int choice = toupper((unsigned char)input);
    if (choice == 'S') {
        puts("Starting.");
    } else {
        printf("Choice %c was not S.\n", choice);
    }

    return 0;
}
```

Typing `s` and pressing Enter prints `Starting.`. The check handles end-of-file before converting, and the cast makes the ctype call valid for every non-EOF input value.

| [Previous: Choose a C Data Type](015-choose-a-c-data-type.md) | [All chapters](../README.md) | [Next: Work with Whole Numbers](017-work-with-whole-numbers.md) |
| --- | :---: | ---: |

## References

- [Character types](https://en.cppreference.com/w/c/language/arithmetic_types#Character_types)
