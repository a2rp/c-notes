# 012 - Declare Several Related Variables

**Course section:** C foundations

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 011 - Update a Variable's Value

**Core idea:** You can declare several variables of the same type in one declaration, but each variable needs its own initializer if it will be read. Separate declarations can make different values easier to understand.

| [Previous: Update a Variable's Value](011-update-a-variables-value.md) | [All chapters](../README.md) | [Next: Choose Clear C Variable Names](013-choose-clear-c-variable-names.md) |
| --- | :---: | ---: |

## Declare several variables of one type

```c
int red = 12, green = 8, blue = 5;
```

All three variables have type `int`. Each has its own initializer. You can write the same idea on separate lines:

```c
int red = 12;
int green = 8;
int blue = 5;
```

Separate declarations are often easier to scan and edit. Choose the style that keeps the relationship clear.

## Every variable needs a known starting value

An initializer after a comma belongs only to the variable immediately before it:

```c
int first = 4, second = 9;
```

Both values are initialized. In this declaration, only `second` is initialized:

```c
int first, second = 9;
```

Do not read `first` until you assign it a valid value.

## Use separate declarations for different types

A declaration has one base type for its declared variables. Write separate declarations when the types differ:

```c
int pages = 220;
double rating = 4.6;
char category = 'N';
```

This is clearer than trying to put different types into one declaration.

## Avoid unclear compressed declarations

Many variables in one line can make mistakes harder to see:

```c
int a = 1, b = 2, c, d = 4;
```

The variables `c` is not initialized in this example. For beginner code, prefer one declaration per line when values have different roles or initialization needs to be obvious.

## Solved review questions

1. **What type do `low`, `middle`, and `high` have in `int low = 1, middle = 5, high = 9;`?** All three are `int`.
2. **Are both variables initialized in `int one, two = 2;`?** No, only `two` is initialized.
3. **Can one declaration give one variable type `int` and another type `double`?** No. Use separate declarations for different types.
4. **Why might separate lines be easier to read?** Each name, type, and starting value is clear on its own line.
5. **Should an uninitialized variable be read?** No. Assign a valid value first.

## Solved exercises

1. **Declare `start` and `end`, both initialized as integers.** Use `int start = 2, end = 6;` or two separate declarations.
2. **In `int x, y = 7;`, which variable has a known starting value?** Only `y`.
3. **Declare a `double` called `weight` and a `char` called `unit`.** Use `double weight = 1.25;` and `char unit = 'k';`.
4. **Why is `int pages = 80, average = 4.5;` not a good way to store a decimal average?** Both declarators have type `int`, so `average` cannot preserve the fractional part. Use a separate `double` declaration.

## Solved coding challenge: summarize a three-part kit

```c
#include <stdio.h>

int main(void)
{
    int notebooks = 2;
    int pens = 5;
    int folders = 3;
    int total_items = notebooks + pens + folders;

    printf("Notebooks: %d\n", notebooks);
    printf("Pens: %d\n", pens);
    printf("Folders: %d\n", folders);
    printf("Total items: %d\n", total_items);
    return 0;
}
```

The program uses separate declarations because the values represent different items. The total is 10.

| [Previous: Update a Variable's Value](011-update-a-variables-value.md) | [All chapters](../README.md) | [Next: Choose Clear C Variable Names](013-choose-clear-c-variable-names.md) |
| --- | :---: | ---: |

## References

- [Declarations](https://en.cppreference.com/w/c/language/declarations)
