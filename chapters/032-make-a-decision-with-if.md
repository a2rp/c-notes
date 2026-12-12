# 032 - Make a Decision with `if`

**Course section:** C decisions

**Prerequisites:** Chapter 027 - Compare Values, Chapter 028 - Combine Conditions with Logical Operators, Chapter 030 - Represent True and False

**Core idea:** An `if` statement runs a block only when its condition is true. Conditions use zero as false and nonzero as true, and braces make the controlled block clear.

| [Previous: Use Boolean Values in Everyday Logic](031-use-boolean-values-in-everyday-logic.md) | [All chapters](../README.md) | [Next: Add an Alternative with `else`](033-add-an-alternative-with-else.md) |
| --- | :---: | ---: |

## Basic `if` structure

Write a condition in parentheses after `if`, then place the statements to run inside braces.

```c
#include <stdio.h>

int main(void)
{
    int temperature = 28;

    if (temperature > 25) {
        puts("It is a warm day.");
    }

    return 0;
}
```

The message prints because the condition is true. If the condition is false, the block is skipped.

## Use comparisons in conditions

Conditions commonly compare a variable with a limit:

```c
int available_seats = 5;
if (available_seats > 0) {
    puts("A seat is available.");
}
```

Use `==` to compare for equality. Writing `if (available_seats = 0)` assigns zero instead of checking it.

## Use braces even for one statement

C permits omitting braces for a single statement, but braces make the block boundaries visible and prevent mistakes when a second statement is added.

```c
if (score >= passing_score) {
    puts("Pass");
    printf("Score: %d\n", score);
}
```

Indent the statements inside the block consistently.

## Conditions may use logical operators

Combine requirements in one condition:

```c
if (age >= 18 && has_permission) {
    puts("Entry allowed.");
}
```

The block runs only when both parts are true. Use parentheses around complex groups to communicate the intended rule.

## A condition does not need to be a comparison

Any scalar expression can be used as a condition. Zero is false and nonzero is true:

```c
if (is_ready) {
    puts("Ready");
}
```

This reads clearly when `is_ready` is a Boolean-like variable. For a count or numeric value, a direct comparison such as `count > 0` often explains the intention better.

## Solved review questions

1. **When does an `if` block run?** When its condition evaluates to nonzero, meaning true.
2. **What happens when the condition is false?** The block is skipped.
3. **Why use `==` instead of `=` in a comparison?** `==` tests equality; `=` assigns a value.
4. **Why are braces helpful for a one-statement block?** They make the block boundary explicit and safer to extend.
5. **What does `if (0)` do?** Its block is skipped because zero is false.

## Solved exercises

1. **Print a message when `battery` is below 20.** `if (battery < 20) { puts("Low battery"); }`.
2. **Print `Available` when `stock` is positive.** `if (stock > 0) { puts("Available"); }`.
3. **Check that age is at least 18 and consent is given.** `if (age >= 18 && consent_given) { ... }`.
4. **Does `if (-1)` run its block?** Yes. Any nonzero scalar value is true.
5. **Find the bug: `if (score = 100)`.** It assigns 100. Use `score == 100` to compare, or compare against an appropriately named threshold.

## Solved coding challenge: show a delivery warning

Print a warning only when the remaining fuel is below the minimum for the planned trip.

```c
#include <stdio.h>

int main(void)
{
    double fuel_liters = 4.5;
    double minimum_for_trip = 5.0;

    if (fuel_liters < minimum_for_trip) {
        puts("Refuel before starting the trip.");
    }

    return 0;
}
```

The warning is printed because 4.5 is less than 5.0. If the available fuel were exactly 5.0 liters, this condition would not print the warning.

| [Previous: Use Boolean Values in Everyday Logic](031-use-boolean-values-in-everyday-logic.md) | [All chapters](../README.md) | [Next: Add an Alternative with `else`](033-add-an-alternative-with-else.md) |
| --- | :---: | ---: |

## References

- [if statement](https://en.cppreference.com/w/c/language/if)
