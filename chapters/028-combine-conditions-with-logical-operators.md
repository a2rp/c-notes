# 028 - Combine Conditions with Logical Operators

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 027 - Compare Values

**Core idea:** Logical operators combine truth values: `&&` means both conditions must be true, `||` means at least one must be true, and `!` reverses a truth value. The `&&` and `||` operators short-circuit when the result is already known.

| [Previous: Compare Values](027-compare-values.md) | [All chapters](../README.md) | [Next: Read Operator Precedence Clearly](029-read-operator-precedence-clearly.md) |
| --- | :---: | ---: |

## Require two conditions with `&&`

`left && right` is true only when both operands are true.

```c
int age = 21;
int has_ticket = 1;
int can_enter = (age >= 18) && (has_ticket != 0);
```

`can_enter` is true because the age requirement and ticket check both pass.

## Accept either condition with `||`

`left || right` is true if at least one operand is true.

```c
int is_weekend = 0;
int is_holiday = 1;
int is_day_off = is_weekend || is_holiday;
```

`is_day_off` is true because the holiday condition is true.

## Reverse a condition with `!`

The logical NOT operator `!` changes false to true and true to false.

```c
int is_locked = 0;
int can_open = !is_locked;
```

`can_open` evaluates as true. Avoid double negatives in variable names and conditions because they are harder to read.

## C truth values

For logical operators, zero is false and any nonzero scalar value is true. The logical operators produce an `int` value of 0 or 1.

```c
int first = -3;
int second = 0;
printf("first && second: %d\n", first && second);
```

The output is 0. The value `-3` is considered true in a logical context, while zero is false.

## Use short-circuiting to protect an operation

For `&&`, the right operand is not evaluated if the left operand is false. For `||`, the right operand is not evaluated if the left operand is true. This is called short-circuit evaluation.

```c
int divisor = 0;
int safe_to_divide = divisor != 0 && (100 / divisor > 2);
```

The division is not evaluated because `divisor != 0` is false. Keep the protective test on the left so it is evaluated first.

## Do not confuse logical and bitwise operators

Logical `&&` and `||` combine truth conditions and short-circuit. Bitwise `&` and `|` operate on integer bits and evaluate both operands.

```c
int is_valid = (age >= 18) && (age <= 120);
unsigned int mask = 0x04U | 0x01U;
```

The first line checks conditions. The second combines bit flags. Use the operator that matches the task.

## Group conditions for readability

Parentheses help readers see the intended groups:

```c
int qualifies = (score >= 80 && attendance >= 0.9) || has_instructor_approval;
```

This means the person qualifies by meeting both numeric requirements, or by having instructor approval. If the policy differs, adjust the parentheses to match the real rule.

## Solved review questions

1. **When is `a && b` true?** Only when both `a` and `b` are true.
2. **When is `a || b` false?** Only when both operands are false.
3. **What does `!0` evaluate to?** 1, representing true.
4. **Why can `check != 0 && value / check > 2` be safe from division by zero?** The division is skipped when the left check is false.
5. **How is `&` different from `&&`?** `&` operates on bits and evaluates both operands; `&&` combines truth values and short-circuits.

## Solved exercises

1. **Require both `has_id` and `is_adult`.** `has_id && is_adult`.
2. **Accept a visitor who is a member or has a day pass.** `is_member || has_day_pass`.
3. **Invert `is_empty`.** `!is_empty`.
4. **Safely test whether `amount / divisor` is greater than 10.** `divisor != 0 && amount / divisor > 10` for integer variables.
5. **What is `0 || 5`?** 1, because zero is false and nonzero is true.

## Solved coding challenge: check a room reservation

A reservation is allowed only when the room is open, the requested group fits, and at least one of membership or a day pass is valid.

```c
#include <stdio.h>

int main(void)
{
    int room_is_open = 1;
    int requested_people = 4;
    int room_capacity = 8;
    int is_member = 0;
    int has_day_pass = 1;

    int can_reserve = room_is_open &&
                      requested_people > 0 &&
                      requested_people <= room_capacity &&
                      (is_member || has_day_pass);

    printf("Reservation: %s\n", can_reserve ? "approved" : "denied");
    return 0;
}
```

The reservation is approved. Parentheses make the alternative access rule clear, while `&&` requires every other condition to pass.

| [Previous: Compare Values](027-compare-values.md) | [All chapters](../README.md) | [Next: Read Operator Precedence Clearly](029-read-operator-precedence-clearly.md) |
| --- | :---: | ---: |

## References

- [Logical operators](https://en.cppreference.com/w/c/language/operator_logical)
