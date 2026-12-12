# 043 - Repeat a Counted Task with `for`

**Course section:** C loops

**Prerequisites:** Chapter 040 - Repeat a Task with `while`, Chapter 042 - Use a Loop for a Practical Process

**Core idea:** A `for` loop keeps its initialization, continuation condition, and update together. It is a natural choice when a task repeats over a known counter range.

| [Previous: Use a Loop for a Practical Process](042-use-a-loop-for-a-practical-process.md) | [All chapters](../README.md) | [Next: Place Loops Inside Other Loops](044-place-loops-inside-other-loops.md) |
| --- | :---: | ---: |

## Basic `for` loop structure

```c
#include <stdio.h>

int main(void)
{
    for (int count = 1; count <= 5; count++) {
        printf("Count: %d\n", count);
    }
    return 0;
}
```

The loop initializes `count` to 1, checks `count <= 5` before each iteration, and increments `count` after each body execution. It prints 1 through 5.

## Understand the three expressions

The form is `for (initialization; condition; update)`. The initialization runs once. The condition is checked before each iteration. The update runs after each completed body.

Any of these expressions can be omitted, but doing so can make a loop harder to understand. A missing condition means the loop condition is always true, so it needs a clear exit inside the body.

## Count down

```c
for (int seconds = 5; seconds > 0; seconds--) {
    printf("%d\n", seconds);
}
puts("Start");
```

The counter decreases toward the stopping condition. Be careful not to decrement beyond the range of a signed integer.

## Advance by a step

```c
for (int step = 0; step <= 10; step += 2) {
    printf("%d ", step);
}
puts("");
```

The values are 0, 2, 4, 6, 8, and 10. The update determines the sequence.

## Calculate a running total

```c
int total = 0;
for (int number = 1; number <= 5; number++) {
    total += number;
}
printf("Sum: %d\n", total);
```

The result is 15. The loop counter is declared in the `for` initializer, so its scope ends after the loop.

## Choose between `for` and `while`

Use `for` when the loop's progression is a clear counter or sequence. Use `while` when repetition depends on a changing condition and a counted progression is not central. Both can express many of the same loops; choose the clearest form.

## Solved review questions

1. **When does the `for` initialization run?** Once before the first condition check.
2. **When does the update run?** After each completed loop body.
3. **Does a `for` condition get checked before the body?** Yes.
4. **What numbers does `for (int i = 2; i <= 6; i += 2)` produce?** 2, 4, and 6.
5. **Where is a counter declared in the initializer visible?** In the loop header and body, but not after the loop.

## Solved exercises

1. **Print 1 through 10.** Use `for (int i = 1; i <= 10; i++)`.
2. **Print even numbers from 2 through 12.** Start at 2, continue while `i <= 12`, and update with `i += 2`.
3. **Sum the values from 1 through 100.** Initialize `total` to zero and add each loop counter; the result is 5050.
4. **Print 5 through 1.** Start at 5, continue while `i >= 1`, and decrement.
5. **Which loop is a natural fit for processing exactly 20 items?** A `for` loop with a counter from 0 through 19.

## Solved coding challenge: build a multiplication table row

Print the multiples of a chosen number from multiplier 1 through 10.

```c
#include <stdio.h>

int main(void)
{
    int base = 7;

    for (int multiplier = 1; multiplier <= 10; multiplier++) {
        printf("%d x %d = %d\n",
               base,
               multiplier,
               base * multiplier);
    }

    return 0;
}
```

The first line is `7 x 1 = 7` and the last line is `7 x 10 = 70`. Change `base` to generate another row.

| [Previous: Use a Loop for a Practical Process](042-use-a-loop-for-a-practical-process.md) | [All chapters](../README.md) | [Next: Place Loops Inside Other Loops](044-place-loops-inside-other-loops.md) |
| --- | :---: | ---: |

## References

- [for loop](https://en.cppreference.com/w/c/language/for)
