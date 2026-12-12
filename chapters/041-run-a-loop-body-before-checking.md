# 041 - Run a Loop Body Before Checking

**Course section:** C loops

**Prerequisites:** Chapter 040 - Repeat a Task with `while`

**Core idea:** A `do...while` loop executes its body at least once, then checks whether to repeat. It is useful when the first action must happen before a condition can be evaluated.

| [Previous: Repeat a Task with `while`](040-repeat-a-task-with-while.md) | [All chapters](../README.md) | [Next: Use a Loop for a Practical Process](042-use-a-loop-for-a-practical-process.md) |
| --- | :---: | ---: |

## Basic `do...while` form

```c
#include <stdio.h>

int main(void)
{
    int count = 1;
    do {
        printf("Count: %d\n", count);
        count++;
    } while (count <= 3);
    return 0;
}
```

The body runs, then the condition is checked. Notice the semicolon after the closing parenthesis of the `while` condition.

## It always runs at least once

Even if the condition starts false, the body executes once:

```c
int value = 10;
do {
    printf("Value: %d\n", value);
    value++;
} while (value < 5);
```

It prints `Value: 10` once. A normal `while (value < 5)` loop would skip the body.

## Choose `do...while` for a first action

This form can be useful for showing a menu at least once before checking whether to display it again:

```c
int show_menu_again = 0;
do {
    puts("1. Continue");
    puts("0. Exit");
    /* Read and validate a choice here. */
} while (show_menu_again);
```

The example shows the loop shape. Real input handling must update `show_menu_again` based on the user's choice.

## Keep the update before the condition

The body must update the state that controls repetition when needed:

```c
int attempts = 0;
do {
    attempts++;
    printf("Attempt %d\n", attempts);
} while (attempts < 3);
```

This prints attempts 1, 2, and 3. The condition is checked after each body execution.

## Compare with `while`

Use `while` when the body might need to run zero times. Use `do...while` when one initial execution is required. Both forms need a clear stopping condition and a plan for progress.

## Solved review questions

1. **When is a `do...while` condition checked?** After the loop body runs.
2. **How many times does its body run at minimum?** Once.
3. **What punctuation follows the condition?** A semicolon.
4. **Which loop is better when the body may run zero times?** A regular `while` loop.
5. **What must change for a repeating `do...while` to end?** Its state or condition must eventually become false.

## Solved exercises

1. **Print `Hello` once with `do...while`.** Put `puts("Hello");` in a `do` block followed by `while (0);`.
2. **Print numbers 1 through 4.** Initialize to 1, print and increment in the body, and continue while the number is at most 4.
3. **If `int n = 8;` and the condition is `n < 3`, how many times does the body run?** Once.
4. **What syntax error is common at the end of a `do...while`?** Forgetting the semicolon after `while (condition)`.
5. **Should a menu be shown at least once before asking whether to repeat?** `do...while` is a suitable loop form.

## Solved coding challenge: ask for a valid menu range

Demonstrate a retry structure that validates a value at least once. This example uses a preset first choice so it can run without interactive input.

```c
#include <stdio.h>

int main(void)
{
    int choice = 0;
    int attempts = 0;

    do {
        attempts++;
        printf("Validation attempt %d\n", attempts);
        if (choice < 1 || choice > 3) {
            puts("Choice must be from 1 through 3.");
            choice = 2; /* Simulate receiving a corrected choice. */
        }
    } while (choice < 1 || choice > 3);

    printf("Accepted choice: %d\n", choice);
    return 0;
}
```

The body runs once, detects the invalid initial value, simulates a corrected value, and then stops. A later user-input chapter can replace the simulated assignment with validated input.

| [Previous: Repeat a Task with `while`](040-repeat-a-task-with-while.md) | [All chapters](../README.md) | [Next: Use a Loop for a Practical Process](042-use-a-loop-for-a-practical-process.md) |
| --- | :---: | ---: |

## References

- [do-while loop](https://en.cppreference.com/w/c/language/do)
