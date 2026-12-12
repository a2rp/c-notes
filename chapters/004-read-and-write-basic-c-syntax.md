# 004 - Read and Write Basic C Syntax

**Course section:** C foundations

**Prerequisites:** Chapter 003 - Set Up a C Compiler

**Core idea:** A C program combines declarations, expressions, statements, and blocks. Punctuation such as semicolons and braces is part of the language and changes how the compiler reads the program.

| [Previous: Set Up a C Compiler](003-set-up-a-c-compiler.md) | [All chapters](../README.md) | [Next: Organize Instructions as C Statements](005-organize-instructions-as-c-statements.md) |
| --- | :---: | ---: |

## Read a complete program

```c
#include <stdio.h>

int main(void)
{
    int books = 3;
    printf("Books on my desk: %d\n", books);
    return 0;
}
```

The first line is a preprocessor directive that makes declarations from the standard input/output header available. The `main` function is the program's entry point. Parentheses contain its parameter list, and braces mark the function body. Inside the body, each complete statement ends with a semicolon.

## Semicolons end many statements

The semicolon is not decorative. It marks the end of a declaration or expression statement:

```c
int score = 0;
score = score + 5;
printf("Score: %d\n", score);
```

Forgetting a semicolon often causes a compiler diagnostic on the following line. Read the first error carefully because later messages may be consequences of the first one.

## Braces create a block

A block groups declarations and statements. Functions use braces for their bodies. Later, selection and loop statements will also use blocks to group what runs together:

```c
int main(void)
{
    int first = 10;
    int second = 20;
    printf("Total: %d\n", first + second);
    return 0;
}
```

Indent statements inside a block consistently. Indentation improves readability, while braces determine the actual structure.

## C is case-sensitive

Names with different letter case are different identifiers:

```c
int total = 7;
int Total = 12;
printf("%d and %d\n", total, Total);
```

Here `total` and `Total` are separate variables. Use a consistent naming style so a change in capitalization does not become a hard-to-spot bug.

## Whitespace helps readers

Spaces and line breaks can make expressions easier to read:

```c
int result = (4 + 6) * 2;
```

The compiler does not use indentation to decide which statements belong to a function. The braces do. Still, consistent formatting makes it easier for people to understand the code.

## Solved review questions

1. **What symbol ends a declaration such as `int count = 0`?** A semicolon.
2. **What do braces mark in a function?** The beginning and end of its body.
3. **Are `score` and `Score` the same C identifier?** No, C is case-sensitive.
4. **Does indentation create a C block?** No, braces create a block. Indentation only helps people read it.
5. **What does `#include <stdio.h>` do?** It asks the preprocessor to include declarations from the standard input/output header.

## Solved exercises

1. **Fix `int count = 4` if it is followed by another statement.** Write `int count = 4;`.
2. **Create two different identifiers by case.** `int speed = 5;` and `int Speed = 8;` are distinct, though using such similar names is discouraged.
3. **Where does the body of `main` begin?** At the opening brace `{` after its declaration.
4. **The code is indented but its braces are missing. Is the block defined?** No. C uses braces to define the block.

## Solved coding challenge: calculate a labeled total

Write a complete program that adds two values and prints a labeled result:

```c
#include <stdio.h>

int main(void)
{
    int pencils = 6;
    int markers = 4;
    int supplies = pencils + markers;

    printf("Pencils: %d\n", pencils);
    printf("Markers: %d\n", markers);
    printf("Supplies: %d\n", supplies);
    return 0;
}
```

Expected output:

```text
Pencils: 6
Markers: 4
Supplies: 10
```

The variables are declared before they are read. Each declaration and call is a complete statement with a semicolon.

| [Previous: Set Up a C Compiler](003-set-up-a-c-compiler.md) | [All chapters](../README.md) | [Next: Organize Instructions as C Statements](005-organize-instructions-as-c-statements.md) |
| --- | :---: | ---: |

## References

- [C language reference](https://en.cppreference.com/w/c/language)
