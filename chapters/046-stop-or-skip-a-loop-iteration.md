# 046 - Stop or Skip a Loop Iteration

**Course section:** C loops

**Prerequisites:** Chapter 040 - Repeat a Task with `while`, Chapter 043 - Repeat a Counted Task with `for`, Chapter 039 - Select a Named Option with `switch`

**Core idea:** `break` exits the nearest loop or `switch`, while `continue` skips the rest of the current loop body and proceeds to the next iteration. Use them when they make the stopping or skipping rule clearer.

| [Previous: Apply Loops to Practical Counts](045-apply-loops-to-practical-counts.md) | [All chapters](../README.md) | [Next: Store Several Values in an Array](047-store-several-values-in-an-array.md) |
| --- | :---: | ---: |

## Stop a loop with `break`

```c
#include <stdio.h>

int main(void)
{
    for (int value = 1; value <= 10; value++) {
        if (value == 5) {
            break;
        }
        printf("%d ", value);
    }
    putchar('\n');
    return 0;
}
```

The loop stops when `value` reaches 5, so it prints 1 through 4. `break` exits the closest enclosing loop.

## Skip one iteration with `continue`

```c
for (int value = 1; value <= 6; value++) {
    if (value == 3) {
        continue;
    }
    printf("%d ", value);
}
```

The output is `1 2 4 5 6`. The loop continues after the current iteration's remaining statements are skipped.

## Be careful with `continue` in a `while` loop

In a `for` loop, `continue` proceeds to the update expression. In a `while` loop, it jumps to the condition check. If the required progress step appears after `continue`, the loop may never advance.

```c
int value = 0;
while (value < 5) {
    value++;
    if (value == 3) {
        continue;
    }
    printf("%d ", value);
}
```

The increment occurs before `continue`, so the loop still progresses. Keep this control flow obvious.

## `break` exits only the nearest loop

Inside nested loops, `break` exits the inner loop, not every enclosing loop:

```c
for (int row = 1; row <= 3; row++) {
    for (int column = 1; column <= 3; column++) {
        if (column == 2) {
            break;
        }
        printf("row %d, column %d\n", row, column);
    }
}
```

The outer loop continues through all rows. For a multi-level exit, use a clear helper function or a named status flag rather than obscure jumps.

## Use `break` in a `switch`

In a switch, `break` exits the switch statement and continues after it. Without it, execution may fall through into later case bodies. This is distinct from `break` inside a loop.

## Prefer clear loop conditions when possible

A well-designed loop condition often makes a `break` unnecessary. Use an early `break` when a search finds a match or a sentinel value ends processing, but avoid scattering exits that make it hard to see when the loop finishes.

## Solved review questions

1. **What does `break` do inside a loop?** Exits the nearest enclosing loop.
2. **What does `continue` do?** Skips the rest of the current iteration and moves to the next one.
3. **In a `while` loop, where does `continue` go?** To the condition check.
4. **In nested loops, which loop does `break` exit?** The nearest enclosing loop.
5. **What happens to a `for` update after `continue`?** The update expression runs before the next condition check.

## Solved exercises

1. **Print 1 through 10 but stop before 7.** Break when `value == 7` before printing.
2. **Skip even values from 1 through 6.** Continue when `value % 2 == 0`; print the other values.
3. **Does `break` inside a switch exit an enclosing loop too?** No, it exits the switch. A separate loop break is needed if that is intended.
4. **Why can `continue` cause an infinite `while` loop?** It may skip the statement that updates the loop's condition state.
5. **In the nested example, does the outer loop stop at column 2?** No. Only the inner loop ends; the next outer row begins.

## Solved coding challenge: find the first matching number

Scan numbers from 1 upward, print the first multiple of 7, then stop. Skip numbers divisible by 2.

```c
#include <stdio.h>

int main(void)
{
    for (int number = 1; number <= 30; number++) {
        if (number % 2 == 0) {
            continue;
        }
        if (number % 7 == 0) {
            printf("First odd multiple of 7: %d\n", number);
            break;
        }
    }
    return 0;
}
```

The output is 7. Even numbers are skipped, and the loop stops immediately when it finds the first qualifying value.

| [Previous: Apply Loops to Practical Counts](045-apply-loops-to-practical-counts.md) | [All chapters](../README.md) | [Next: Store Several Values in an Array](047-store-several-values-in-an-array.md) |
| --- | :---: | ---: |

## References

- [break and continue statements](https://en.cppreference.com/w/c/language/break)
