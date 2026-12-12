# 015 - Choose a C Data Type

**Course section:** C data types and constants

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 010 - Format Values for Output, Chapter 014 - Use Variables in Everyday Calculations

**Core idea:** A C data type tells the compiler what kind of value a variable stores and how operations on that value behave. Pick a type that matches the information, then use the matching `printf` format specifier.

| [Previous: Use Variables in Everyday Calculations](014-use-variables-in-everyday-calculations.md) | [All chapters](../README.md) | [Next: Store One Character at a Time](016-store-one-character-at-a-time.md) |
| --- | :---: | ---: |

## Why types matter

A variable is not just a named box. Its type determines which values it can represent, how much storage it uses, and which operations make sense. For example, an age is usually a whole number, a temperature may have a fractional part, and a yes-or-no state can be represented by an integer value of `0` or `1` in basic C.

```c
int age = 28;
double temperature_celsius = 21.5;
char grade = 'A';
```

These declarations tell the compiler the kind of value each variable is expected to hold.

## The main beginner types

| Type | Typical use | Example value | `printf` conversion |
| --- | --- | --- | --- |
| `char` | One character or a small integer character code | `'R'` | `%c` for a character, `%d` for its integer code |
| `int` | Whole-number counts and quantities | `42` | `%d` |
| `float` | Fractional values with limited precision | `3.14f` | `%f` after promotion in a variadic call |
| `double` | Fractional values with more precision than `float` | `3.14159` | `%f` |
| `_Bool` | A logical false or true value | `1` | `%d` after integer promotion |

`short`, `long`, `signed`, and `unsigned` can modify integer types. Their exact ranges are implementation-dependent within limits set by the C standard. The `<stdint.h>` header offers fixed-width types such as `int32_t` when an exact width is needed and the implementation provides that type.

## Store whole numbers with integer types

Use `int` for everyday whole numbers such as a number of seats, steps, or completed tasks.

```c
#include <stdio.h>

int main(void)
{
    int seats = 4;
    int occupied = 3;
    int available = seats - occupied;

    printf("Available seats: %d\n", available);
    return 0;
}
```

The output is `Available seats: 1`. Integer types do not store a fractional part. For example, integer division `7 / 2` produces `3`; a later arithmetic chapter explores this behavior in detail.

## Store fractional numbers with floating-point types

Use `double` for many beginner calculations that need a decimal fraction. A decimal written without a suffix, such as `2.75`, has type `double`.

```c
#include <stdio.h>

int main(void)
{
    double distance_km = 3.5;
    double hours = 0.5;
    double average_speed = distance_km / hours;

    printf("Average speed: %.1f km/h\n", average_speed);
    return 0;
}
```

The output is `Average speed: 7.0 km/h`. The `%.1f` format prints one digit after the decimal point. Floating-point values are approximate for many decimal fractions, so they are not automatically suitable for exact currency accounting.

A `float` literal commonly uses the `f` suffix:

```c
float screen_scale = 1.25f;
double precise_measurement = 1.25;
```

`double` is a good default for learning decimal calculations. Choose `float` when an API or memory constraint calls for it.

## Store a single character with `char`

Use single quotes for one character. Double quotes create a string, which is a sequence of characters.

```c
char menu_choice = 'S';
char punctuation = '!';
printf("Choice: %c, marker: %c\n", menu_choice, punctuation);
```

The result is `Choice: S, marker: !`. A `char` is also an integer type in C, so it can hold a small integer character code. The next chapter explores character values and character codes.

## Represent a simple true-or-false value

In C, a comparison produces an integer result: zero means false and nonzero means true. Include `<stdbool.h>` to write clearer Boolean declarations with `bool`, `true`, and `false`.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    bool is_open = true;
    bool has_items = false;

    printf("Open flag: %d\n", is_open);
    printf("Has items flag: %d\n", has_items);
    return 0;
}
```

The output values are `1` for `true` and `0` for `false`. This is useful for displaying a basic flag, although real programs often print words such as `yes` and `no` for people.

## Match each `printf` format to the value

The conversion in a formatted output call must match the type of the corresponding argument. A mismatch can cause undefined behavior, so do not guess the specifier.

```c
#include <stdio.h>

int main(void)
{
    int items = 12;
    char section = 'B';
    double rating = 4.75;

    printf("Items: %d\n", items);
    printf("Section: %c\n", section);
    printf("Rating: %.2f\n", rating);
    return 0;
}
```

Common `printf` conversions for these examples are `%d` for `int`, `%c` for a character, and `%f` for `double`. `float` arguments are promoted to `double` when passed through `printf`'s variable argument list, so `%f` is used for a `float` too.

## Think about range and storage

Do not assume every C implementation gives every integer type the same size. You can inspect a size on your current system with `sizeof` and print it using `%zu`:

```c
#include <stdio.h>

int main(void)
{
    printf("char: %zu byte(s)\n", sizeof(char));
    printf("int: %zu byte(s)\n", sizeof(int));
    printf("float: %zu byte(s)\n", sizeof(float));
    printf("double: %zu byte(s)\n", sizeof(double));
    return 0;
}
```

`sizeof(char)` is always `1`, but a byte is defined by the C implementation and is not required to be exactly eight bits. Other sizes vary across systems. Chapter 019 looks more closely at `sizeof`.

For many tasks, pick a type based on the domain and required range, not a guessed byte count. If a value must never be negative, an unsigned type may be appropriate, but unsigned arithmetic has its own rules and should not be used just to avoid choosing a range thoughtfully.

## Choose a type from the problem

1. A whole-number number of library books: `int` is a straightforward choice.
2. A measured length such as `12.6` centimeters: use `double` for a beginner calculation.
3. One grade letter: use `char`.
4. Whether a task is complete: use `bool` from `<stdbool.h>`.
5. A very large or carefully bounded count: first identify the permitted range, then choose an integer type that can represent it on the target implementation.

The type should describe the value and support the operations the program needs.

## Common mistakes

- Using `"A"` where a single `char` value needs `'A'`.
- Printing an `int` with `%f`, or a `double` with `%d`.
- Expecting an integer variable to retain a decimal fraction.
- Assuming a type has the same size on every computer.
- Assuming floating-point values represent every decimal exactly.
- Using an unsigned type without considering what happens when subtraction goes below zero.

## Solved review questions

1. **Which type is a reasonable choice for a whole-number item count?** `int` is a common beginner choice.
2. **Which type can store a value such as `18.25`?** A floating-point type such as `double`.
3. **How do you write a single character literal `Q`?** `'Q'` with single quotes.
4. **What does `sizeof` report?** The size in C bytes of an object or type on the current implementation.
5. **What does `false` print as in the example with `%d`?** `0`.
6. **Why must a `printf` format specifier match the argument?** A mismatch can cause undefined behavior and incorrect output.

## Solved exercises

1. **Choose a type for a person's age in whole years.** Use `int age = 31;` for a basic exercise.
2. **Choose a type for a temperature of `19.5` degrees.** Use `double temperature = 19.5;`.
3. **Declare a one-character room label.** Use `char room = 'C';`.
4. **Declare whether a user is signed in.** Include `<stdbool.h>` and write `bool is_signed_in = false;`.
5. **Print an integer and a decimal.** Use `printf("Count: %d, rate: %.2f\n", count, rate);` where `count` is `int` and `rate` is `double`.
6. **Can you claim `int` is always four bytes?** No. Check `sizeof(int)` on the target implementation if the size matters.

## Solved coding challenge: print a typed reading card

Create a small reading card with an integer page count, a decimal completion fraction, a character shelf code, and a Boolean finished flag.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    int pages_read = 84;
    double completion_percent = 56.0;
    char shelf_code = 'N';
    bool is_finished = false;

    printf("Pages read: %d\n", pages_read);
    printf("Complete: %.1f%%\n", completion_percent);
    printf("Shelf: %c\n", shelf_code);
    printf("Finished flag: %d\n", is_finished);
    return 0;
}
```

Expected output:

```text
Pages read: 84
Complete: 56.0%
Shelf: N
Finished flag: 0
```

The solution uses a type that fits each value and matching output conversions. The `%%` in the format string prints a literal percent sign.

| [Previous: Use Variables in Everyday Calculations](014-use-variables-in-everyday-calculations.md) | [All chapters](../README.md) | [Next: Store One Character at a Time](016-store-one-character-at-a-time.md) |
| --- | :---: | ---: |

## References

- [Arithmetic types](https://en.cppreference.com/w/c/language/arithmetic_types)
