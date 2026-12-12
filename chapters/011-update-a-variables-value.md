# 011 - Update a Variable's Value

**Course section:** C foundations

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 010 - Format Values for Output

**Core idea:** Assignment replaces the value stored in an existing variable. The right side is evaluated first, then its result is stored in the left-side object.

| [Previous: Format Values for Output](010-format-values-for-output.md) | [All chapters](../README.md) | [Next: Declare Several Related Variables](012-declare-several-related-variables.md) |
| --- | :---: | ---: |

## Assign a new value

```c
#include <stdio.h>

int main(void)
{
    int temperature = 18;
    printf("Before: %d\n", temperature);

    temperature = 23;
    printf("After: %d\n", temperature);
    return 0;
}
```

The assignment `temperature = 23;` replaces the old value 18 with 23. The type stays `int` because assignment does not redeclare the variable.

## Use the current value to calculate the next value

An assignment can use the variable's old value on the right:

```c
int points = 10;
points = points + 5;
printf("Points: %d\n", points);
```

The right side is evaluated using the current value, then the result is stored back. The final value is 15.

## Reassignment is not declaration

Declare a variable once in the same scope, then assign to it as needed:

```c
int level = 1;
level = 2;
level = 3;
```

Writing `int level = 2;` again in the same scope is a second declaration and causes an error. Use plain assignment when changing an existing variable.

## Change different types carefully

An assignment converts the right-side value to the left-side type. Some conversions can lose information, so understand the types before changing values:

```c
int count = 4;
double measurement = 2.75;

count = 9;
measurement = 3.5;
```

This example stores values in variables of their original types. A later chapter explains conversion between types and the possible loss of fractional parts.

## Solved review questions

1. **What does `score = 12;` do to an already declared `score`?** It stores 12 in that variable.
2. **Does assignment change a variable's declared type?** No. The destination object's type remains the one from its declaration.
3. **What is the result of `points = points + 3;` when `points` is 7?** The new value is 10.
4. **Should you write the type again when changing a variable?** No. Declare it once, then assign a new value.
5. **Can assignment from another type lose information?** Yes, conversions can change or discard parts of a value.

## Solved exercises

1. **Set `attempts` from 0 to 1.** Declare `int attempts = 0;`, then assign `attempts = 1;`.
2. **Increase `total` by 8 when its current value is 12.** Write `total = total + 8;`; the result is 20.
3. **Store a new measurement in a `double`.** Assign a floating-point literal such as `measurement = 4.25;`.
4. **The code declares `int value` twice in one block.** Keep one declaration and turn the second line into an assignment.

## Solved coding challenge: update a savings balance

```c
#include <stdio.h>

int main(void)
{
    int balance_cents = 2500;
    int deposit_cents = 875;
    int purchase_cents = 430;

    balance_cents = balance_cents + deposit_cents;
    balance_cents = balance_cents - purchase_cents;

    printf("Remaining balance: %d cents\n", balance_cents);
    return 0;
}
```

The balance becomes 2,945 cents: 2,500 + 875 - 430. Integer cents avoid storing currency with a binary floating-point approximation.

| [Previous: Format Values for Output](010-format-values-for-output.md) | [All chapters](../README.md) | [Next: Declare Several Related Variables](012-declare-several-related-variables.md) |
| --- | :---: | ---: |

## References

- [Assignment operators](https://en.cppreference.com/w/c/language/operator_assignment)
