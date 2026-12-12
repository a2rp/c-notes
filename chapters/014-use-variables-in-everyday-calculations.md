# 014 - Use Variables in Everyday Calculations

**Course section:** C foundations

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 011 - Update a Variable's Value, Chapter 013 - Choose Clear C Variable Names

**Core idea:** Variables make practical calculations easier to follow. Choose names and types that match real quantities, keep units clear, and check that the formula matches the problem.

| [Previous: Choose Clear C Variable Names](013-choose-clear-c-variable-names.md) | [All chapters](../README.md) | [Next: Choose a C Data Type](015-choose-a-c-data-type.md) |
| --- | :---: | ---: |

## Calculate a shopping total

Store a price in cents so the arithmetic uses whole numbers:

```c
#include <stdio.h>

int main(void)
{
    int notebook_price_cents = 325;
    int notebook_count = 4;
    int total_cents = notebook_price_cents * notebook_count;

    printf("Total: %d cents\n", total_cents);
    return 0;
}
```

The result is 1,300 cents. Naming the unit in the variable makes the meaning clearer than a name such as `price` alone.

## Calculate elapsed time

```c
int hours = 2;
int minutes_per_hour = 60;
int total_minutes = hours * minutes_per_hour;
```

For two hours, `total_minutes` is 120. Keeping units in names can prevent a later calculation from mixing minutes and seconds.

## Calculate an average with a floating-point type

```c
double first_score = 82.0;
double second_score = 91.0;
double average_score = (first_score + second_score) / 2.0;
printf("Average: %.1f\n", average_score);
```

The output is `Average: 86.5`. The use of `2.0` and `double` keeps the calculation in floating-point arithmetic. A later operators chapter explains how integer and floating-point division differ.

## Convert units with a named factor

```c
double kilometers = 5.0;
double meters_per_kilometer = 1000.0;
double meters = kilometers * meters_per_kilometer;
```

The result is 5,000 meters. A named conversion factor makes the formula easier to inspect and adjust.

## Keep money calculations understandable

For simple totals, store a currency amount as an integer number of its smallest unit, such as cents. Do not assume every currency uses two decimal places. Real applications must also consider currency rules, tax policies, rounding, and overflow limits.

```c
int subtotal_cents = 2499;
int shipping_cents = 350;
int total_cents = subtotal_cents + shipping_cents;
```

The total is 2,849 cents. This example is arithmetic practice, not a complete payment system.

## Solved review questions

1. **Why use `price_cents` instead of `price` for an integer amount?** The name makes the unit explicit.
2. **Which type is a better fit for an average that may contain a fraction?** A floating-point type such as `double`.
3. **What is 2 hours in minutes?** `2 * 60`, which is 120 minutes.
4. **Why name a conversion factor?** It documents the relationship used in the formula and avoids unexplained numbers.
5. **Does storing cents solve every financial programming problem?** No. Currency-specific precision, rounding, policies, and range limits still matter.

## Solved exercises

1. **Four items cost 275 cents each.** Store `item_price_cents = 275`, `item_count = 4`, and calculate `total_cents = item_price_cents * item_count`; the result is 1,100 cents.
2. **Convert 3 hours into minutes.** Multiply 3 by 60 to get 180 minutes.
3. **Average scores 70 and 81.** Use `double average = (70.0 + 81.0) / 2.0;`; the result is 75.5.
4. **A formula adds minutes to a value in seconds. What should you fix?** Convert one value so both quantities use the same unit before combining them.

## Solved coding challenge: calculate a weekly study summary

```c
#include <stdio.h>

int main(void)
{
    int monday_minutes = 25;
    int wednesday_minutes = 35;
    int saturday_minutes = 40;
    int total_minutes = monday_minutes + wednesday_minutes + saturday_minutes;
    double average_per_session = total_minutes / 3.0;

    printf("Total study time: %d minutes\n", total_minutes);
    printf("Average session: %.1f minutes\n", average_per_session);
    return 0;
}
```

The total is 100 minutes, and the average is about 33.3 minutes per session. Dividing by `3.0` keeps a fractional result.

| [Previous: Choose Clear C Variable Names](013-choose-clear-c-variable-names.md) | [All chapters](../README.md) | [Next: Choose a C Data Type](015-choose-a-c-data-type.md) |
| --- | :---: | ---: |

## References

- [Arithmetic operators](https://en.cppreference.com/w/c/language/operator_arithmetic)
