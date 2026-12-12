# 010 - Format Values for Output

**Course section:** C foundations

**Prerequisites:** Chapter 006 - Print Program Output, Chapter 009 - Store Data in C Variables

**Core idea:** A `printf` format string controls how values appear. Use a conversion specifier that matches each argument, and add width or precision when a readable layout needs it.

| [Previous: Store Data in C Variables](009-store-data-in-c-variables.md) | [All chapters](../README.md) | [Next: Update a Variable's Value](011-update-a-variables-value.md) |
| --- | :---: | ---: |

## Format values with conversion specifiers

```c
#include <stdio.h>

int main(void)
{
    char level = 'B';
    int pages = 96;
    double hours = 2.5;
    const char course[] = "C basics";

    printf("Course: %s\n", course);
    printf("Level: %c\n", level);
    printf("Pages: %d\n", pages);
    printf("Hours: %f\n", hours);
    return 0;
}
```

In these examples, `%s` formats a string, `%c` formats a character, `%d` formats an `int`, and `%f` formats a floating-point value passed to `printf`. The number and types of arguments must match the conversion specifiers in order.

## Set decimal precision

Precision controls the number of digits after the decimal point for `%f`:

```c
double price = 12.5;
printf("Default: %f\n", price);
printf("Two decimal places: %.2f\n", price);
```

The second line prints `12.50`. Formatting changes how a value is displayed. It does not change the value stored in the variable.

## Set a minimum field width

Width can align columns in simple terminal output:

```c
printf("%-12s %6d\n", "Notebook", 84);
printf("%-12s %6d\n", "Pencil", 7);
```

The `-` flag left-aligns text within a field. The number sets a minimum width. If the value needs more characters, `printf` prints the full value rather than cutting it off.

## Print a percent sign

In a `printf` format string, `%%` prints one literal percent character:

```c
int completed = 75;
printf("Progress: %d%%\n", completed);
```

The output is `Progress: 75%`.

## Treat format mismatches as bugs

Each conversion specifier expects a specific type. A wrong type or a missing argument can make behavior undefined. For example, `%d` is for an `int`, not a `double`:

```c
int count = 8;
double ratio = 0.5;
printf("Count: %d, ratio: %.1f\n", count, ratio);
```

Compile with warnings enabled. The compiler can often identify mismatched formats before the program runs. Do not silence a format warning by changing the specifier randomly. Check the variable's actual type.

## Solved review questions

1. **Which `printf` specifier is used for an `int` in these examples?** `%d`.
2. **What does `%.2f` do?** It prints a floating-point value with two digits after the decimal point.
3. **Does display precision change the stored floating-point value?** No, it changes only the printed representation.
4. **How do you print a literal `%` with `printf`?** Use `%%` in the format string.
5. **What happens if the format and argument types do not match?** The behavior is undefined and the result may be incorrect; compiler warnings can help find the mistake.

## Solved exercises

1. **Print the integer `items` with a label.** Use `printf("Items: %d\n", items);`.
2. **Print `3.14159` with two fractional digits.** Use `printf("%.2f", value);`; the displayed result is `3.14`.
3. **Display a completion percentage of 40.** Use `printf("%d%%", 40);`.
4. **Align two labels left in a 10-character field.** Use `printf("%-10s", label);`.
5. **A `double` is passed to `%d`. What should you do?** Use an appropriate floating-point specifier such as `%f` and verify all arguments in order.

## Solved coding challenge: print an aligned scorecard

```c
#include <stdio.h>

int main(void)
{
    const char topic[] = "Variables";
    int exercises = 8;
    double accuracy = 93.456;

    printf("Topic:       %s\n", topic);
    printf("Exercises:   %d\n", exercises);
    printf("Accuracy:    %.1f%%\n", accuracy);
    return 0;
}
```

Expected output:

```text
Topic:       Variables
Exercises:   8
Accuracy:    93.5%
```

The `%.1f` rounds the displayed value to one decimal digit, and `%%` writes the percent sign.

| [Previous: Store Data in C Variables](009-store-data-in-c-variables.md) | [All chapters](../README.md) | [Next: Update a Variable's Value](011-update-a-variables-value.md) |
| --- | :---: | ---: |

## References

- [printf format specification](https://en.cppreference.com/w/c/io/fprintf)
