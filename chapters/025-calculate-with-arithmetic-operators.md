# 025 - Calculate with Arithmetic Operators

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 017 - Work with Whole Numbers, Chapter 018 - Store Decimal Measurements, Chapter 024 - Use Operators to Build Expressions

**Core idea:** Arithmetic operators calculate sums, differences, products, quotients, and remainders. The operand types matter: integer division discards the fractional part, while division by zero must be prevented.

| [Previous: Use Operators to Build Expressions](024-use-operators-to-build-expressions.md) | [All chapters](../README.md) | [Next: Update Values with Assignment Operators](026-update-values-with-assignment-operators.md) |
| --- | :---: | ---: |

## Add, subtract, and multiply

The basic arithmetic operators are `+`, `-`, and `*`.

```c
int morning_orders = 12;
int evening_orders = 9;
int daily_orders = morning_orders + evening_orders;
int difference = morning_orders - evening_orders;
int sample_total = 4 * 7;
```

The results are 21, 3, and 28. Use variable names that identify the quantity being calculated.

## Divide integers and decimals

When both operands are integers, `/` performs integer division:

```c
int pieces = 7 / 2;           /* 3 */
double share = 7.0 / 2.0;     /* 3.5 */
double converted_share = (double)7 / 2; /* 3.5 */
```

If the program needs a fractional result, make at least one operand floating point before division. Assigning an integer quotient to `double` afterward cannot restore the discarded fraction.

## Find the remainder with `%`

The remainder operator works with integer operands:

```c
int remainder = 17 % 5;
```

The result is 2 because five fits into seventeen three times, with two left over. A common use checks whether an integer is even:

```c
int number = 24;
int is_even = (number % 2) == 0;
```

Both operands of `%` must be integer types. The behavior is undefined if the divisor is zero.

## Check before dividing

Never divide by zero. Validate a value that could be zero before applying `/` or `%`.

```c
int total = 45;
int groups = 0;

if (groups != 0) {
    int per_group = total / groups;
    printf("Each group: %d\n", per_group);
} else {
    puts("Group count must not be zero.");
}
```

The example avoids evaluating the invalid division. For integer division, the special case where the quotient is not representable, such as the minimum signed value divided by `-1`, also needs care.

## Use unary plus and minus

Unary `+` leaves a numeric value unchanged. Unary `-` changes its sign when the result is representable.

```c
int balance = 30;
int unchanged = +balance;
int adjustment = -balance;
```

`adjustment` is -30. Negating the minimum representable signed integer may overflow, so code that handles arbitrary integer values should consider that boundary.

## Combine operators with clear grouping

Multiplication and division group before addition and subtraction. Parentheses make a formula's intention visible:

```c
double average = (first_score + second_score + third_score) / 3.0;
```

Using `3.0` ensures floating-point division for a fractional average.

## Solved review questions

1. **What is `17 % 5`?** 2.
2. **What is the result of integer expression `7 / 2`?** 3.
3. **How can the same values produce 3.5?** Convert at least one operand to floating point before division, such as `7.0 / 2`.
4. **What happens when the divisor is zero?** Division and remainder by zero have undefined behavior; validate first.
5. **Can `%` be used with two `double` values?** No. `%` requires integer operands.

## Solved exercises

1. **Calculate 9 plus 14.** `9 + 14` evaluates to 23.
2. **Calculate the remainder when 29 is divided by 6.** `29 % 6` evaluates to 5.
3. **Compute an average of integers 2, 5, and 8 without truncation.** `(2.0 + 5.0 + 8.0) / 3.0` gives 5.0.
4. **How many full boxes of 8 fit 37 items, and how many remain?** `37 / 8` is 4 full boxes and `37 % 8` is 5 remaining items.
5. **What should a program do before `amount / divisor` if divisor comes from input?** Check that `divisor` is nonzero and that the quotient is representable where necessary.

## Solved coding challenge: split items into equal boxes

Given an item count and box capacity, calculate full boxes and remaining items safely.

```c
#include <stdio.h>

int main(void)
{
    int items = 53;
    int capacity = 8;

    if (items < 0 || capacity <= 0) {
        puts("Items must be nonnegative and capacity must be positive.");
        return 1;
    }

    int full_boxes = items / capacity;
    int remaining_items = items % capacity;
    printf("Full boxes: %d\n", full_boxes);
    printf("Items left: %d\n", remaining_items);
    return 0;
}
```

The result is 6 full boxes with 5 items left. Input checks protect the division and remainder operations.

| [Previous: Use Operators to Build Expressions](024-use-operators-to-build-expressions.md) | [All chapters](../README.md) | [Next: Update Values with Assignment Operators](026-update-values-with-assignment-operators.md) |
| --- | :---: | ---: |

## References

- [Arithmetic operators](https://en.cppreference.com/w/c/language/operator_arithmetic)
