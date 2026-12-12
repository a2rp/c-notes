# 055 - Write Special Characters in Strings

**Course section:** C strings and input

**Prerequisites:** Chapter 008 - Write Helpful C Comments, Chapter 052 - Store Text in a Character Array, Chapter 053 - End a C String with the Null Character

**Core idea:** Escape sequences let a C string contain quotes, backslashes, and control characters such as newlines and tabs. The backslash introduces the escape; it is not usually printed as a separate character.

| [Previous: Visit String Characters with a Loop](054-visit-string-characters-with-a-loop.md) | [All chapters](../README.md) | [Next: Use Standard String Functions](056-use-standard-string-functions.md) |
| --- | :---: | ---: |

## Print a new line inside a string

The `\n` escape sequence moves output to a new line:

```c
#include <stdio.h>

int main(void)
{
    printf("First line\nSecond line\n");
    return 0;
}
```

The output has two lines. The escape is stored as one newline character in the string.

## Add a horizontal tab

Use `\t` to insert a horizontal tab:

```c
printf("Name\tScore\nAsha\t92\n");
```

Tabs are useful for simple aligned output, but spacing can vary by terminal. For structured data, a CSV or another clear format may be more appropriate.

## Include quotes in a string

Escape a double quote inside a double-quoted string with `\"`:

```c
printf("She said, \"Hello!\"\n");
```

To put an apostrophe in a string, no escape is needed because the string uses double quotes:

```c
printf("It's ready.\n");
```

## Include a backslash

Use `\\` in a string literal to represent one backslash:

```c
printf("Folder: C:\\notes\\c\n");
```

This prints `Folder: C:\notes\c`. A single backslash begins an escape sequence, so it must itself be escaped when it is intended as visible text.

## Common escape sequences

| Sequence | Meaning |
| --- | --- |
| `\n` | Newline |
| `\t` | Horizontal tab |
| `\\` | Backslash |
| `\"` | Double quote |
| `\'` | Single quote in a character literal |
| `\0` | Null character |
| `\r` | Carriage return |

Use escapes only where they are needed. A literal newline can also be placed in source by adjacent string literals or other formatting, but `\n` is usually clearest for output.

## Adjacent string literals

C concatenates adjacent string literals during translation:

```c
const char *message = "This sentence is split "
                      "across two source lines.";
```

The resulting string contains a space between the words because the first literal includes it. No newline is inserted automatically.

## Solved review questions

1. **Which escape starts a new output line?** `\n`.
2. **How do you write one visible backslash in a string literal?** Use `\\` in the source literal.
3. **How do you include double quote characters inside a double-quoted string?** Escape them with `\"`.
4. **Does splitting adjacent string literals across source lines insert a space?** No. Include the space in one of the literals if it is needed.
5. **What does `\t` represent?** A horizontal tab character.

## Solved exercises

1. **Print `A` and `B` on separate lines.** `printf("A\nB\n");`.
2. **Print the text `Use "quotes"`.** `printf("Use \"quotes\"\n");`.
3. **Print a Windows-style path.** Use a doubled backslash between each component, such as `"C:\\temp\\file.txt"` in the C source.
4. **Does `\\` produce one visible slash or two?** It produces one visible backslash.
5. **How do you ensure two adjacent string literals have a space between words?** Put a space at the end of the first literal or at the start of the second.

## Solved coding challenge: print a compact receipt

Print a small receipt with a title, quoted item name, and a tab-separated quantity and amount.

```c
#include <stdio.h>

int main(void)
{
    printf("Mini receipt\n");
    printf("Item: \"Notebook\"\n");
    printf("Quantity\tAmount\n");
    printf("2\t$8.50\n");
    return 0;
}
```

The output uses line breaks, escaped quotes, and tabs to separate the receipt fields. In C, `$` does not need escaping in a string; it is shown here literally.

| [Previous: Visit String Characters with a Loop](054-visit-string-characters-with-a-loop.md) | [All chapters](../README.md) | [Next: Use Standard String Functions](056-use-standard-string-functions.md) |
| --- | :---: | ---: |

## References

- [Escape sequences](https://en.cppreference.com/w/c/language/escape)
