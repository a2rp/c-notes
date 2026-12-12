# 040 - Repeat a Task with `while`

**Course section:** C loops

**Prerequisites:** Chapter 032 - Make a Decision with `if`, Chapter 039 - Select a Named Option with `switch`

**Core idea:** A `while` loop repeats a block while its condition remains true. Update the state used by the condition so the loop can eventually finish.

| [Previous: Select a Named Option with `switch`](039-select-a-named-option-with-switch.md) | [All chapters](../README.md) | [Next: Run a Loop Body Before Checking](041-run-a-loop-body-before-checking.md) |
| --- | :---: | ---: |

## Basic `while` structure

```c
#include <stdio.h>

int main(void)
{
    int count = 1;
    while (count <= 5) {
        printf("Count: %d\n", count);
        count++;
    }
    return 0;
}
```

The output counts from 1 through 5. The condition is checked before each iteration, and the update advances `count` toward the stopping condition.

## The three parts to plan

Before writing a loop, identify:

1. **Starting state:** Where does the counter or other state begin?
2. **Continue condition:** While which condition should the work repeat?
3. **Progress step:** What changes so the condition can eventually become false?

For the previous example, these are `count = 1`, `count <= 5`, and `count++`.

## A `while` loop may run zero times

Because the condition is checked first, a false condition skips the body:

```c
int temperature = -3;
while (temperature > 0) {
    puts("Above zero");
}
```

The body never runs. This is useful when there may be no work to process.

## Accumulate a total

```c
int number = 1;
int total = 0;
while (number <= 4) {
    total += number;
    number++;
}
printf("Total: %d\n", total);
```

The result is 10, the sum of 1 + 2 + 3 + 4. The loop both processes each value and advances to the next one.

## Avoid infinite loops

If the loop condition never becomes false, the loop continues indefinitely. Check that every path through the body makes the required progress.

```c
int tries = 0;
while (tries < 3) {
    printf("Try %d\n", tries + 1);
    tries++;
}
```

Removing `tries++` would create an infinite loop because `tries` would stay zero.

## Process a countdown

```c
int seconds = 3;
while (seconds > 0) {
    printf("%d\n", seconds);
    seconds--;
}
puts("Go!");
```

The counter moves toward zero. Do not decrement a signed integer past its minimum value.

## Solved review questions

1. **When is a `while` condition checked?** Before each loop body execution.
2. **Can the body run zero times?** Yes, if the condition is false initially.
3. **What causes many accidental infinite loops?** The state used by the condition is not updated toward termination.
4. **What total does the loop from 1 through 4 calculate?** 10.
5. **What is the progress step in a countdown from 3?** Decrementing the counter.

## Solved exercises

1. **Print 2, 4, and 6 with a `while` loop.** Start `int value = 2;`, continue while `value <= 6`, print it, then add 2.
2. **Count down from 5 to 1.** Start at 5, loop while positive, print, and decrement.
3. **Add integers from 1 through 10.** Initialize `total = 0`, add the current value each pass, and increment through 10; the result is 55.
4. **Should a loop that might have no items use a condition check before processing?** Yes. A `while` loop naturally allows zero iterations.
5. **What should you verify when a loop does not end?** Check the condition, initial value, and every update path.

## Solved coding challenge: calculate a savings target

Start with a balance and add a fixed weekly deposit until the target is reached. Report how many deposits were required.

```c
#include <stdio.h>

int main(void)
{
    int balance_cents = 1200;
    const int weekly_deposit_cents = 800;
    const int target_cents = 4000;
    int weeks = 0;

    while (balance_cents < target_cents) {
        balance_cents += weekly_deposit_cents;
        weeks++;
    }

    printf("Weeks: %d\n", weeks);
    printf("Balance: %d cents\n", balance_cents);
    return 0;
}
```

The target is reached after 4 deposits, with a balance of 4,400 cents. A production program should check that repeated addition cannot overflow.

| [Previous: Select a Named Option with `switch`](039-select-a-named-option-with-switch.md) | [All chapters](../README.md) | [Next: Run a Loop Body Before Checking](041-run-a-loop-body-before-checking.md) |
| --- | :---: | ---: |

## References

- [while loop](https://en.cppreference.com/w/c/language/while)
