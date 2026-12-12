# 027 - Compare Values

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 017 - Work with Whole Numbers, Chapter 024 - Use Operators to Build Expressions

**Core idea:** Comparison operators test relationships between values. A comparison evaluates to zero when false and a nonzero integer when true, making comparisons useful in conditions and calculations.

| [Previous: Update Values with Assignment Operators](026-update-values-with-assignment-operators.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Operators](028-combine-conditions-with-logical-operators.md) |
| --- | :---: | ---: |

## Compare for equality and difference

Use `==` to test whether two values are equal and `!=` to test whether they differ.

```c
int selected = 2;
int expected = 2;
int matches = selected == expected;
int is_other = selected != 5;
```

Both results are nonzero, which represents true. Remember: `=` assigns, while `==` compares.

## Compare order and boundaries

The operators `<`, `>`, `<=`, and `>=` compare numeric values:

```c
int age = 18;
int can_register = age >= 18;
int is_under_limit = age < 65;
```

At age 18, both expressions are true. `<=` and `>=` include equality at the boundary; `<` and `>` do not.

## Use comparisons in conditions

A comparison is often used directly in an `if` statement. The conditions chapter will explain branching in detail.

```c
int stock = 3;
if (stock > 0) {
    puts("Available");
}
```

The body runs because `stock > 0` evaluates as true.

## Avoid confusing assignment and comparison

This code assigns 1 instead of checking whether `ready` equals 1:

```c
int ready = 0;
ready = 1; /* Assignment */
```

The comparison is:

```c
if (ready == 1) {
    puts("Ready");
}
```

For a Boolean variable, it is usually clearer to write `if (is_ready)` than `if (is_ready == true)`.

## Compare floating-point values thoughtfully

Exact equality can be surprising for results produced by floating-point arithmetic. Use a problem-appropriate tolerance when testing approximate values.

```c
#include <math.h>

int nearly_same(double left, double right)
{
    const double tolerance = 0.000001;
    return fabs(left - right) < tolerance;
}
```

This example requires `<math.h>`. The tolerance must be chosen based on the expected magnitude and accuracy of the values. Do not apply this technique blindly to every domain.

## Comparison results are not always the literal number 1

In C, relational and equality operators produce an `int` whose value is 0 or 1. General truth contexts treat zero as false and nonzero as true. If displaying the result, `%d` is appropriate for the comparison's `int` result.

```c
printf("Is 4 less than 9? %d\n", 4 < 9);
```

This prints `1`.

## Solved review questions

1. **Which operator tests equality?** `==`.
2. **What does `=` do?** Assignment.
3. **Is `score >= 50` true when score is exactly 50?** Yes.
4. **What integer result does `3 > 8` produce?** 0.
5. **Why can exact floating-point equality fail after calculations?** The stored values may be nearby approximations rather than exact decimal fractions.

## Solved exercises

1. **Check whether `count` equals 10.** `count == 10`.
2. **Check whether a temperature is at most zero.** `temperature <= 0`.
3. **Check whether a value is outside the inclusive range 1 through 9.** `value < 1 || value > 9`; logical operators are covered next.
4. **What is `6 != 6`?** False, represented by 0.
5. **Which condition accepts values from 12 through 20 inclusive?** `value >= 12 && value <= 20`.

## Solved coding challenge: classify a passing score

Compare a score to the passing threshold and print the result.

```c
#include <stdio.h>

int main(void)
{
    int score = 72;
    const int passing_score = 60;
    int passed = score >= passing_score;

    printf("Score: %d\n", score);
    printf("Passed: %s\n", passed ? "yes" : "no");
    return 0;
}
```

The program prints `Passed: yes` because 72 is greater than or equal to 60.

| [Previous: Update Values with Assignment Operators](026-update-values-with-assignment-operators.md) | [All chapters](../README.md) | [Next: Combine Conditions with Logical Operators](028-combine-conditions-with-logical-operators.md) |
| --- | :---: | ---: |

## References

- [Comparison operators](https://en.cppreference.com/w/c/language/operator_comparison)
