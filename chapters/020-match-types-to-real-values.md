# 020 - Match Types to Real Values

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 017 - Work with Whole Numbers, Chapter 018 - Store Decimal Measurements

**Core idea:** Select a C type by asking what a value means, whether it can be negative, what range it needs, and how much precision the task requires. Real-life examples become safer when units and limits are explicit.

| [Previous: Inspect Type Sizes](019-inspect-type-sizes.md) | [All chapters](../README.md) | [Next: Explore Additional C Types](021-explore-additional-c-types.md) |
| --- | :---: | ---: |

## Start from the meaning of the value

Do not choose a type only because it is familiar. First describe the domain:

| Value | Questions to ask | Beginner choice |
| --- | --- | --- |
| Number of books | Can it be negative? How large can the library get? | `int`, if its range is sufficient |
| Temperature reading | Can it have a fractional part? | `double` |
| Menu letter | Is it one character? | `char` |
| Feature enabled | Is it true or false? | `bool` from `<stdbool.h>` |
| File size in a system API | What exact range and interface type does the API require? | Follow the API's declared type |

The right choice depends on the program's limits and interfaces.

## Store counts as integers

A count normally represents indivisible items. Use a signed type if negative values are meaningful, such as a change in stock. For a count that cannot be negative, reject invalid values at the boundary instead of assuming the input is safe.

```c
#include <stdio.h>

int main(void)
{
    int tickets_sold = 36;
    int tickets_remaining = 64;
    int venue_capacity = tickets_sold + tickets_remaining;

    printf("Venue capacity: %d\n", venue_capacity);
    return 0;
}
```

The result is 100. Production code should validate input and consider whether the sum can exceed the chosen integer type's range.

## Store measured quantities with a suitable precision

Measurements often need fractions. `double` is a convenient choice for a learning example, but the task may require a specific precision, tolerance, or representation.

```c
#include <stdio.h>

int main(void)
{
    double package_weight_kg = 2.35;
    double package_count = 4.0;
    double total_weight_kg = package_weight_kg * package_count;

    printf("Total weight: %.2f kg\n", total_weight_kg);
    return 0;
}
```

The calculated total is 9.40 kg. Naming the unit helps prevent accidentally combining kilograms with grams.

## Store money according to the rules

For simple exercises, a fixed minor-unit integer is often easier to reason about than binary floating-point:

```c
int price_cents = 1299;
int quantity = 3;
int subtotal_cents = price_cents * quantity;
```

This yields 3,897 cents. The multiplication can overflow if inputs are very large, so real code checks limits. Some currencies do not use two decimal places, and discounts, tax, and rounding rules may require a decimal arithmetic strategy chosen for the application.

## Use Boolean values for state

Include `<stdbool.h>` when a value represents a state rather than a quantity.

```c
#include <stdbool.h>

bool is_available = true;
bool payment_received = false;
```

This communicates intent more clearly than a variable named `flag` whose possible values are undocumented.

## Keep units in the model

Do not combine values merely because they have the same C type. Seconds and meters can both use `double`, but adding them makes no sense. Names, comments, and functions should make units visible.

```c
double distance_m = 1500.0;
double time_s = 300.0;
double speed_m_per_s = distance_m / time_s;
```

The calculation produces 5 meters per second. Converting units should be an explicit step with a named conversion factor.

## Use a type required by an API

When calling a library or operating-system function, use the types in its declaration. For example, a file API may use `size_t` for a byte count, while a time API may define its own time type. Substituting an `int` because the values look small can lead to warnings or incorrect behavior on another platform.

## Solved review questions

1. **What is a practical beginner type for a whole-number ticket count?** `int`, provided its range is sufficient.
2. **Why might `double` suit a measured package weight?** The measurement may include a fractional part.
3. **Can two values with the same type always be added meaningfully?** No. Their units and meanings must also be compatible.
4. **Why might fixed minor units help in a simple price example?** Integer arithmetic avoids representing common decimal fractions as binary floating-point approximations.
5. **Should a program ignore an API's declared parameter type?** No. Match the function's interface.

## Solved exercises

1. **Choose a type for the number of chairs in a room.** `int` is appropriate if its range is sufficient.
2. **Choose a type for a laboratory reading of 0.125.** `double` is a reasonable beginner choice.
3. **Choose a type for whether a door is locked.** `bool` from `<stdbool.h>`.
4. **A value stores 2500 milliseconds. How can its unit be made clear?** Name it `duration_ms` and convert explicitly if seconds are required.
5. **A price is stored in cents and multiplied by a large quantity. What additional concern matters?** Check that multiplication does not exceed the integer type's range.

## Solved coding challenge: calculate a delivery summary

Calculate a delivery total using integer minor units and a weight using `double`.

```c
#include <stdio.h>

int main(void)
{
    int box_price_cents = 275;
    int box_count = 4;
    int order_total_cents = box_price_cents * box_count;
    double box_weight_kg = 0.65;
    double total_weight_kg = box_weight_kg * box_count;

    printf("Order total: %d cents\n", order_total_cents);
    printf("Shipment weight: %.2f kg\n", total_weight_kg);
    return 0;
}
```

The output is 1,100 cents and 2.60 kg. The variable names show the unit for each result, and the two kinds of quantities use types suited to their simple roles.

| [Previous: Inspect Type Sizes](019-inspect-type-sizes.md) | [All chapters](../README.md) | [Next: Explore Additional C Types](021-explore-additional-c-types.md) |
| --- | :---: | ---: |

## References

- [Arithmetic types](https://en.cppreference.com/w/c/language/arithmetic_types)
