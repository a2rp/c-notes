# 008 - Write Helpful C Comments

**Course section:** C foundations

**Prerequisites:** Chapter 004 - Read and Write Basic C Syntax

**Core idea:** Comments explain intent to people reading the source. C has single-line and block comments, and neither kind is compiled as program instructions.

| [Previous: Place Output on New Lines](007-place-output-on-new-lines.md) | [All chapters](../README.md) | [Next: Store Data in C Variables](009-store-data-in-c-variables.md) |
| --- | :---: | ---: |

## Write a single-line comment

Two slashes begin a comment that continues to the end of the source line:

```c
#include <stdio.h>

int main(void)
{
    // Keep the number of practice minutes in one variable.
    int minutes = 20;
    printf("Practice time: %d minutes\n", minutes);
    return 0;
}
```

The compiler ignores the comment. It helps a reader understand why the value is stored.

## Write a block comment

The characters `/*` begin a block comment and `*/` end it. A block comment can span multiple lines:

```c
/*
   The report is intentionally short.
   Add one message for each completed section.
*/
printf("Section one complete.\n");
```

Use block comments for a short explanation that benefits from several lines. Keep comments accurate when code changes.

## Explain intent, not every symbol

This comment repeats what the code already says:

```c
// Add one to count.
count = count + 1;
```

A more useful comment explains a decision that might not be obvious:

```c
// Reserve one slot for the terminating null character.
char label[32];
```

Comments do not make incorrect code correct. Prefer clear names and simple logic, then comment important reasoning, assumptions, or constraints.

## Comments are not nested

C block comments do not nest. This is not a safe way to disable code:

```c
/* outer comment
   /* inner comment */
   more text
*/
```

The first `*/` ends the block comment. If you need to disable a small region temporarily, use line comments consistently, or remove the unused code. Do not leave large commented-out sections in finished work.

Text that looks like a comment inside a string literal remains string data:

```c
printf("The symbols // are part of this message.\n");
```

## Solved review questions

1. **How does a single-line comment begin?** With `//` and it continues to the end of the source line.
2. **How does a block comment begin and end?** With `/*` and `*/`.
3. **Does a comment print output?** No, the compiler does not treat it as an executable statement.
4. **Can C block comments be nested?** No. The first closing `*/` ends the block.
5. **Should a comment explain `x = x + 1` as "add one to x"?** Usually not. A good comment adds context that the code itself does not make clear.

## Solved exercises

1. **Add a comment above a constant that stores a maximum.** `// Maximum number of attempts allowed by this exercise.`
2. **Comment out one temporary line without using nested blocks.** Prefix the line with `//`.
3. **Print the characters `/*` as text.** Put them inside a string literal, such as `printf("/*");`.
4. **A comment says a function returns seconds, but the function now returns minutes. What should you do?** Update or remove the stale comment so it matches the code.

## Solved coding challenge: annotate a conversion

Add a helpful comment explaining that the calculation converts hours into minutes:

```c
#include <stdio.h>

int main(void)
{
    int hours = 2;
    // There are 60 minutes in each hour.
    int minutes = hours * 60;

    printf("%d hours equals %d minutes.\n", hours, minutes);
    return 0;
}
```

The comment explains the relationship behind the multiplier rather than narrating every statement. The output is `2 hours equals 120 minutes.`

| [Previous: Place Output on New Lines](007-place-output-on-new-lines.md) | [All chapters](../README.md) | [Next: Store Data in C Variables](009-store-data-in-c-variables.md) |
| --- | :---: | ---: |

## References

- [Comments](https://en.cppreference.com/w/c/comment)
