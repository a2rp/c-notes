# 045 - Apply Loops to Practical Counts

**Course section:** C loops

**Prerequisites:** Chapter 040 - Repeat a Task with `while`, Chapter 043 - Repeat a Counted Task with `for`, Chapter 044 - Place Loops Inside Other Loops

**Core idea:** Loops automate repeated counting, totals, and reports. Choose bounds that match the task, track units, and test edge cases such as zero items and the final boundary.

| [Previous: Place Loops Inside Other Loops](044-place-loops-inside-other-loops.md) | [All chapters](../README.md) | [Next: Stop or Skip a Loop Iteration](046-stop-or-skip-a-loop-iteration.md) |
| --- | :---: | ---: |

## Count and total daily values

```c
#include <stdio.h>

int main(void)
{
    int deliveries[] = {4, 7, 3, 6};
    int total = 0;

    for (int day = 0; day < 4; day++) {
        total += deliveries[day];
    }

    printf("Delivery total: %d\n", total);
    return 0;
}
```

The total is 20. A later arrays chapter shows how to derive the element count rather than writing `4` directly.

## Count values that match a rule

```c
int scores[] = {45, 72, 88, 59, 91};
int passing_count = 0;

for (int index = 0; index < 5; index++) {
    if (scores[index] >= 60) {
        passing_count++;
    }
}
```

There are three passing scores. A loop can combine iteration with a condition to summarize data.

## Generate a repeated report

```c
for (int hour = 1; hour <= 4; hour++) {
    printf("Hour %d: %d tasks\n", hour, hour * 3);
}
```

This prints four rows. The starting and ending values define exactly how many report entries are generated.

## Check inclusive and exclusive endpoints

`index < count` is common when an index starts at zero and the number of items is `count`. `value <= last_value` is common when counting through an inclusive endpoint. Choose based on the problem's definition.

## Consider empty work and safe accumulation

A loop with a zero count should usually execute zero times. When totals can grow large, select a type with an adequate range and check for overflow before addition. A loop does not make unsafe arithmetic safe.

## Solved review questions

1. **What total do the deliveries example values produce?** 20.
2. **How many scores are at least 60 in the example?** Three.
3. **Why is `index < count` common for arrays?** Valid zero-based indices run from 0 through `count - 1`.
4. **What does an inclusive endpoint use?** A comparison such as `<=` when the endpoint should be processed.
5. **Should totals use any type regardless of possible range?** No. Choose a range that fits and guard against overflow when needed.

## Solved exercises

1. **Count from 1 through 8.** Use a `for` loop from 1 while `number <= 8`.
2. **Count how many of 20 values are negative.** Iterate all 20 values and increment a counter when a value is below zero.
3. **Add 10, 20, and 30.** Use an accumulator initialized to zero; the result is 60.
4. **How many times does `for (int i = 0; i < 6; i++)` run?** Six times.
5. **How should a loop behave when count is zero?** It should not access any item and normally should run zero times.

## Solved coding challenge: summarize practice sessions

Given minutes from five practice sessions, compute the total and the number of sessions lasting at least 30 minutes.

```c
#include <stdio.h>

int main(void)
{
    int minutes[] = {25, 40, 32, 18, 45};
    int total_minutes = 0;
    int long_sessions = 0;

    for (int session = 0; session < 5; session++) {
        total_minutes += minutes[session];
        if (minutes[session] >= 30) {
            long_sessions++;
        }
    }

    printf("Total minutes: %d\n", total_minutes);
    printf("Sessions of at least 30 minutes: %d\n", long_sessions);
    return 0;
}
```

The total is 160 minutes, and three sessions last at least 30 minutes. The loop visits each array element once.

| [Previous: Place Loops Inside Other Loops](044-place-loops-inside-other-loops.md) | [All chapters](../README.md) | [Next: Stop or Skip a Loop Iteration](046-stop-or-skip-a-loop-iteration.md) |
| --- | :---: | ---: |

## References

- [Iteration statements](https://en.cppreference.com/w/c/language/iteration)
