# 009 - Store Data in C Variables

**Course section:** C foundations

**Prerequisites:** Chapter 004 - Read and Write Basic C Syntax, Chapter 006 - Print Program Output

**Core idea:** A variable is a named object that stores a value of a declared type. Initialize objects before reading them, and choose a type that can represent the values the program needs.

| [Previous: Write Helpful C Comments](008-write-helpful-c-comments.md) | [All chapters](../README.md) | [Next: Format Values for Output](010-format-values-for-output.md) |
| --- | :---: | ---: |

## Declare and initialize a variable

A declaration gives a variable a type and a name. An initializer gives it a starting value:

```c
int pages = 120;
```

You can declare first and assign later, but give the object a valid value before reading it:

```c
int score;
score = 0;
score = score + 5;
```

Do not read an uninitialized automatic variable. Its value is not a predictable starting value.

## Change a stored value

Assignment stores a new value in an existing variable:

```c
int count = 2;
count = 7;
printf("Count: %d\n", count);
```

The output is `Count: 7`. Assignment uses one `=` sign. It replaces the variable's stored value after evaluating the expression on the right.

## Choose a type that matches the data

```c
char initial = 'A';
int books = 4;
double average = 3.75;
```

These declarations create objects with different types. Types influence which values can be represented, how operations behave, and which output format is appropriate. Later chapters compare integer, character, and floating-point types in detail.

## Declare multiple variables

Variables of the same type can be declared together, but separate declarations are often easier for beginners to read:

```c
int width = 8;
int height = 5;
int area = width * height;
```

A grouped declaration is also possible:

```c
int width = 8, height = 5;
```

Avoid declarations that make it unclear which variable has which value. Give each object a meaningful name.

## Variables have a lifetime and scope

Variables declared inside a function block are local to that block. The name can be used only in its scope, and the object exists only during its lifetime. A later chapter focuses on multiple variables and their naming. For now, keep variables near the code that uses them.

```c
int main(void)
{
    int minutes = 15;
    printf("Minutes: %d\n", minutes);
    return 0;
}
```

## Solved review questions

1. **What information does a variable declaration provide?** A type and a name, and optionally an initial value.
2. **What does `pages = 90;` do after `pages` has been declared?** It stores the value 90 in the variable.
3. **Is `=` the same as mathematical equality?** No. In C, `=` is assignment. Equality comparison uses `==`, covered later.
4. **Should an uninitialized local variable be read?** No. Initialize it before using its value.
5. **What is a local variable?** A variable declared in a function or block whose name is available only within its scope.

## Solved exercises

1. **Declare an integer named `attempts` with a value of 3.** `int attempts = 3;`.
2. **Change `attempts` to 4.** Write `attempts = 4;`.
3. **Store the letter `Q`.** Declare `char letter = 'Q';` using single quotes for a character constant.
4. **Store a measurement with a fractional part.** Use a floating-point type such as `double distance = 2.5;`.

## Solved coding challenge: calculate a reading session

Store a starting page, ending page, and calculate the number of pages read:

```c
#include <stdio.h>

int main(void)
{
    int starting_page = 24;
    int ending_page = 41;
    int pages_read = ending_page - starting_page;

    printf("Started at page %d\n", starting_page);
    printf("Finished at page %d\n", ending_page);
    printf("Pages read: %d\n", pages_read);
    return 0;
}
```

The result is 17 pages because the starting page is not counted as a page completed. The variables are initialized before they are used.

| [Previous: Write Helpful C Comments](008-write-helpful-c-comments.md) | [All chapters](../README.md) | [Next: Format Values for Output](010-format-values-for-output.md) |
| --- | :---: | ---: |

## References

- [Objects and variables](https://en.cppreference.com/w/c/language/object)
