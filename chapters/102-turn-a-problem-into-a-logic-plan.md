# 102 - Turn a Problem into a Logic Plan

**Course section:** Problem solving

**Prerequisites:** Chapter 032 - Choose a Branch with Conditions, Chapter 046 - Repeat Work with Loops, Chapter 101 - Solve Problems with a Clear Process

**Core idea:** A logic plan names the states and decisions a solution needs before implementation. Conditions should cover every case, and loops should make measurable progress toward a clear stopping condition.

| [Previous: Solve Problems with a Clear Process](101-solve-problems-with-a-clear-process.md) | [All chapters](../README.md) | [Next: Handle Errors and Edge Cases in a Solution](103-handle-errors-and-edge-cases-in-a-solution.md) |
| --- | :---: | --- |

## Define states and decisions

For a simple checkout total, name the input price, discount eligibility, discount amount, and final total. Decide what happens when the price is negative or the input cannot be parsed.

```text
if price is invalid:
    report input error
else if price qualifies for discount:
    subtract discount
else:
    keep original price
display final total
```

This plan is complete only if its conditions match the specification. For example, if the discount applies at 100 or above, use `price >= 100`, not `price > 100`.

## Make loop progress explicit

A loop should update a value that moves it toward termination. If the update is missing or moves the wrong way, the loop may never finish.

```c
size_t index = 0;
while (index < count) {
    process(items[index]);
    index++;
}
```

The index increases each iteration and the loop stops when it reaches `count`. The caller must ensure `items` has at least `count` valid elements.

## Use an invariant

An invariant is a fact that should remain true at a chosen point in each loop iteration. In a running-sum loop, after processing `i` values, `sum` equals the sum of the first `i` values.

```c
long sum = 0;
for (size_t i = 0; i < count; i++) {
    sum += values[i];
}
```

If input values can make `long` overflow, the program needs an explicit range policy. A logic plan should include such constraints.

## Convert a rule into a complete condition

Suppose a score is passing when it is at least 50 and no more than 100. Both boundaries belong to the passing range.

```c
int is_valid_passing_score(int score)
{
    return score >= 50 && score <= 100;
}
```

The logical AND expresses that both requirements must hold. Test 49, 50, 100, and 101 to check the boundaries.

## Trace before compiling

Choose an ordinary input, a boundary input, and an invalid input. Follow each branch by hand and record the state after every iteration. If the trace is confusing, simplify the logic before adding more code.

## Solved review questions

1. **What should every loop plan identify?** Its starting state, continuing condition, progress step, and stopping condition.
2. **What does a loop invariant describe?** A fact that remains true at a selected point during each iteration.
3. **If a rule says "at least 50," which operator represents the boundary?** `>=`.
4. **Why list invalid inputs in the plan?** They often need a distinct safe path instead of being processed as valid data.
5. **What is a useful test for a closed interval from 50 to 100?** 49, 50, 100, and 101.

## Solved exercises

1. **A loop increments from 0 while `i < 4`. Which values are processed?** 0, 1, 2, and 3.
2. **What bug exists if the loop never updates `i`?** It may run forever when the condition starts true.
3. **Translate "eligible if age is 18 or older and has consent" into logic.** `age >= 18 && has_consent`.
4. **How would you test a rule that rejects values below zero?** Test -1, 0, and a positive value.

## Solved coding challenge

Write a function that determines whether a year is a leap year using the Gregorian rule: divisible by 400, or divisible by 4 but not by 100.

```c
int is_leap_year(int year)
{
    return year % 400 == 0 ||
           (year % 4 == 0 && year % 100 != 0);
}
```

Test 2000 and 2400 as leap years, 1900 and 2100 as common years, and 2024 as a leap year. This function assumes its caller supplies a meaningful calendar year.

| [Previous: Solve Problems with a Clear Process](101-solve-problems-with-a-clear-process.md) | [All chapters](../README.md) | [Next: Handle Errors and Edge Cases in a Solution](103-handle-errors-and-edge-cases-in-a-solution.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
