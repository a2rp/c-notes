# 038 - Apply Decisions to Everyday Rules

**Course section:** C decisions

**Prerequisites:** Chapter 033 - Add an Alternative with `else`, Chapter 034 - Choose Among Ranges with `else if`, Chapter 037 - Combine Decision Rules with Logic

**Core idea:** Everyday programs classify values, validate boundaries, and select an outcome. Write the rule in plain language first, then translate each boundary and alternative into a condition.

| [Previous: Combine Decision Rules with Logic](037-combine-decision-rules-with-logic.md) | [All chapters](../README.md) | [Next: Select a Named Option with `switch`](039-select-a-named-option-with-switch.md) |
| --- | :---: | ---: |

## Set a threshold rule

A learner passes when the score is at least 60. The phrase "at least" means the threshold is included.

```c
int score = 60;
if (score >= 60) {
    puts("Pass");
} else {
    puts("Try again");
}
```

Exactly 60 passes. Choosing `>` instead would exclude the boundary.

## Classify a value into ranges

```c
int score = 76;

if (score < 0 || score > 100) {
    puts("Invalid score");
} else if (score >= 90) {
    puts("Excellent");
} else if (score >= 70) {
    puts("Good");
} else if (score >= 60) {
    puts("Pass");
} else {
    puts("Keep practicing");
}
```

The invalid range is rejected first. The descending thresholds ensure that a high score does not match a lower category first.

## Calculate a discount decision

A store might offer a discount if either the customer is a member or the basket meets a spending threshold:

```c
double basket_total = 75.00;
int is_member = 0;
int gets_discount = is_member || basket_total >= 50.00;
```

This customer qualifies through the basket amount. When a decision affects money, make policy and rounding explicit in the real application.

## Use decisions to validate an input value

Before using a requested quantity, check that it is within the supported range:

```c
int requested_quantity = 7;
int available_quantity = 10;

if (requested_quantity <= 0) {
    puts("Quantity must be positive.");
} else if (requested_quantity > available_quantity) {
    puts("Not enough items are available.");
} else {
    puts("Request accepted.");
}
```

The sequence reports a useful reason for rejection instead of returning one vague result.

## Test boundary values

For every rule, test values just below, exactly at, and just above each boundary. For a threshold of 50, test 49, 50, and 51. For a range from 10 through 20, test 9, 10, 20, and 21.

This simple habit catches many off-by-one errors before they reach a user.

## Keep conditions tied to policy

Avoid hiding policy inside a large expression:

```c
int has_valid_age = age >= 18 && age <= 120;
int has_access = is_member || has_invitation;
int may_register = has_valid_age && has_access;
```

These names state the rule in parts and make it easier to update when requirements change.

## Solved review questions

1. **What operator matches the phrase "at least 60"?** `>= 60`.
2. **Why validate a score before assigning a grade?** Out-of-range values should not be misclassified as valid results.
3. **Why are range categories often checked from highest threshold to lowest?** The first matching branch runs, so ordering prevents broad lower ranges from hiding more specific outcomes.
4. **Which boundary tests should be tried for a threshold of 50?** 49, 50, and 51.
5. **What makes a complex decision easier to maintain?** Named intermediate conditions that reflect the policy.

## Solved exercises

1. **A delivery is free at 100 or more.** `order_total >= 100.0`.
2. **A valid level is 1 through 5 inclusive.** `level >= 1 && level <= 5`.
3. **Reject a count if negative or greater than capacity.** `count < 0 || count > capacity`.
4. **A learner passes with at least 50, or with a teacher override.** `score >= 50 || teacher_override`.
5. **Which values test a valid range 3 through 8 inclusive?** Test 2, 3, 8, and 9.

## Solved coding challenge: calculate a shipping category

Choose a shipping category based on package weight. A package must weigh more than zero; up to 2 kg is Basic, up to 10 kg is Priority, and heavier packages need Freight.

```c
#include <stdio.h>

int main(void)
{
    double weight_kg = 7.5;

    if (weight_kg <= 0.0) {
        puts("Invalid weight");
    } else if (weight_kg <= 2.0) {
        puts("Basic");
    } else if (weight_kg <= 10.0) {
        puts("Priority");
    } else {
        puts("Freight");
    }

    return 0;
}
```

The example prints `Priority`. Try 0, 2, 2.01, 10, and 10.01 to verify the boundaries and nearby values.

| [Previous: Combine Decision Rules with Logic](037-combine-decision-rules-with-logic.md) | [All chapters](../README.md) | [Next: Select a Named Option with `switch`](039-select-a-named-option-with-switch.md) |
| --- | :---: | ---: |

## References

- [Selection statements](https://en.cppreference.com/w/c/language/selection)
