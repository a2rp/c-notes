# 042 - Use a Loop for a Practical Process

**Course section:** C loops

**Prerequisites:** Chapter 040 - Repeat a Task with `while`, Chapter 041 - Run a Loop Body Before Checking, Chapter 025 - Calculate with Arithmetic Operators

**Core idea:** A practical loop repeats a process until a meaningful goal or stopping condition is reached. Keep track of the state, validate the starting values, and check that each iteration makes progress.

| [Previous: Run a Loop Body Before Checking](041-run-a-loop-body-before-checking.md) | [All chapters](../README.md) | [Next: Repeat a Counted Task with `for`](043-repeat-a-counted-task-with-for.md) |
| --- | :---: | ---: |

## Add deposits until reaching a goal

```c
#include <stdio.h>

int main(void)
{
    int saved_cents = 500;
    const int deposit_cents = 300;
    const int goal_cents = 2000;
    int deposit_count = 0;

    while (saved_cents < goal_cents) {
        saved_cents += deposit_cents;
        deposit_count++;
    }

    printf("Deposits: %d\n", deposit_count);
    printf("Saved: %d cents\n", saved_cents);
    return 0;
}
```

The goal is reached after 5 deposits, with 2,000 cents saved. This loop has a clear state, condition, and progress step.

## Count down for a timer

```c
int seconds_left = 5;
while (seconds_left > 0) {
    printf("%d seconds left\n", seconds_left);
    seconds_left--;
}
puts("Finished");
```

The loop terminates when the countdown reaches zero. A real timer would use a clock or wait function rather than printing instantly, but the counter logic is the same.

## Process fixed-size steps

A loop can update a quantity by a fixed amount:

```c
int distance_m = 0;
while (distance_m < 100) {
    distance_m += 10;
    printf("Distance: %d m\n", distance_m);
}
```

The values are 10 through 100. If the step were zero or negative, the loop might not approach its stopping condition; choose and validate the step.

## Avoid overflow when accumulating

Repeated addition can exceed a type's range. For small demonstrations, values are chosen to fit. Programs using external values should check before each addition or use an appropriate wider representation.

```c
#include <limits.h>

int can_add_nonnegative(int total, int increment)
{
    return increment >= 0 && total <= INT_MAX - increment;
}
```

This guard is for nonnegative increments. A robust design should specify allowed ranges and handle errors rather than allowing signed overflow.

## Choose `while` or `do...while`

Use `while` when the process may already be complete before the first iteration. Use `do...while` when one attempt or display must happen before checking whether to repeat. The goal and precondition determine the correct form.

## Solved review questions

1. **What three loop properties should you identify?** Initial state, repeat condition, and progress step.
2. **Why is a named goal clearer than an unexplained literal?** It explains why the loop stops and makes the value easy to change.
3. **When can repeated addition fail?** It can overflow or fail to reach the goal if the increment is invalid.
4. **Which loop runs zero times if the goal is already reached?** `while`.
5. **What should a real countdown do besides decrementing?** It should use an appropriate timing mechanism if actual elapsed time matters.

## Solved exercises

1. **Add 5 points each iteration until reaching 30 from zero.** Use a `while (score < 30)` loop that adds 5; it runs 6 times.
2. **Count down from 8 to 1.** Start at 8, print while positive, and subtract one each iteration.
3. **Advance a meter reading by 2 until it reaches 10.** Start at zero, continue while below 10, and add 2; the loop reaches 10 in five steps.
4. **What should happen if the initial balance already exceeds the target?** A `while` loop should run zero times.
5. **What is a risk of a negative increment when waiting for a value to reach a higher target?** The state may move away from the target and never terminate.

## Solved coding challenge: fill a water tank in measured steps

Add 250 milliliters at each step until a tank reaches at least 1,000 milliliters.

```c
#include <stdio.h>

int main(void)
{
    int water_ml = 0;
    const int pour_ml = 250;
    const int target_ml = 1000;
    int pours = 0;

    while (water_ml < target_ml) {
        water_ml += pour_ml;
        pours++;
        printf("After pour %d: %d ml\n", pours, water_ml);
    }

    printf("Target reached in %d pours.\n", pours);
    return 0;
}
```

The loop completes after four pours. The units are part of each variable name, so the quantity is clear.

| [Previous: Run a Loop Body Before Checking](041-run-a-loop-body-before-checking.md) | [All chapters](../README.md) | [Next: Repeat a Counted Task with `for`](043-repeat-a-counted-task-with-for.md) |
| --- | :---: | ---: |

## References

- [while loop](https://en.cppreference.com/w/c/language/while)
