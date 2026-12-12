# 050 - Use Arrays in Practical Summaries

**Course section:** C arrays

**Prerequisites:** Chapter 047 - Store Several Values in an Array, Chapter 048 - Find an Array's Element Count, Chapter 049 - Visit Array Elements with a Loop

**Core idea:** Arrays let a program keep related values together, then summarize them with loops. Define what each value represents, check whether the collection may be empty, and use a type with enough range for totals.

| [Previous: Visit Array Elements with a Loop](049-visit-array-elements-with-a-loop.md) | [All chapters](../README.md) | [Next: Arrange Data in a Two-Dimensional Array](051-arrange-data-in-a-two-dimensional-array.md) |
| --- | :---: | ---: |

## Store related readings together

```c
double daily_rain_mm[] = {0.0, 2.4, 1.2, 0.0, 5.1};
size_t day_count = sizeof daily_rain_mm / sizeof daily_rain_mm[0];
```

The array represents five daily readings in order. The variable name and unit suffix explain what each element means.

## Calculate a total and average

```c
#include <stdio.h>

int main(void)
{
    double hours[] = {1.5, 2.0, 0.75, 1.25};
    size_t count = sizeof hours / sizeof hours[0];
    double total = 0.0;

    for (size_t index = 0; index < count; index++) {
        total += hours[index];
    }

    double average = count > 0 ? total / count : 0.0;
    printf("Total: %.2f hours\n", total);
    printf("Average: %.2f hours\n", average);
    return 0;
}
```

The total is 5.50 hours and the average is 1.38 hours after formatting to two decimal places.

## Count values meeting a threshold

```c
int scores[] = {58, 74, 91, 66, 82};
size_t count = sizeof scores / sizeof scores[0];
size_t passing = 0;

for (size_t index = 0; index < count; index++) {
    if (scores[index] >= 60) {
        passing++;
    }
}
```

Four of the five scores meet the threshold. The threshold is written explicitly so the summary rule can be reviewed.

## Find a minimum and maximum

Initialize the two results from the first element when the collection is nonempty, then compare every element:

```c
int readings[] = {14, 9, 21, 12};
size_t count = sizeof readings / sizeof readings[0];
int minimum = readings[0];
int maximum = readings[0];

for (size_t index = 1; index < count; index++) {
    if (readings[index] < minimum) minimum = readings[index];
    if (readings[index] > maximum) maximum = readings[index];
}
```

The minimum is 9 and the maximum is 21. If the array could be empty, check `count` before reading index zero.

## Keep the collection and its count together

When passing an array to a function, pass its element count as a separate argument. Keep the count accurate and do not let a loop access more elements than were initialized or allocated.

## Solved review questions

1. **Why include a unit in a variable name such as `daily_rain_mm`?** It clarifies what each value measures and helps prevent unit mistakes.
2. **How do you protect an average from an empty collection?** Check that the count is nonzero before dividing.
3. **How should minimum and maximum be initialized for a nonempty array?** Start both from its first element.
4. **What type is useful for an element count?** `size_t`.
5. **What determines whether a total can overflow?** The input values, number of elements, and range of the chosen type.

## Solved exercises

1. **Total `{2.5, 1.5, 4.0}` hours.** Add the elements in a loop; the total is 8.0 hours.
2. **Count scores at least 70 in `{70, 60, 90, 69}`.** Two scores qualify.
3. **Find the largest in `{8, 13, 5}`.** Initialize from the first value and compare the rest; the result is 13.
4. **What must a function receive along with an array pointer?** The number of elements it may process.
5. **What happens when the count is zero in a guarded average?** Return or display an agreed empty result without dividing.

## Solved coding challenge: summarize weekly expenses

Calculate a weekly total, the average per recorded day, and how many days exceeded 1,000 cents.

```c
#include <stdio.h>

int main(void)
{
    int expense_cents[] = {850, 1250, 990, 1500, 700, 1100, 600};
    size_t days = sizeof expense_cents / sizeof expense_cents[0];
    int total_cents = 0;
    size_t high_spend_days = 0;

    for (size_t day = 0; day < days; day++) {
        total_cents += expense_cents[day];
        if (expense_cents[day] > 1000) {
            high_spend_days++;
        }
    }

    double average_cents = days > 0 ? (double)total_cents / days : 0.0;
    printf("Total: %d cents\n", total_cents);
    printf("Average per day: %.1f cents\n", average_cents);
    printf("Days over 1000 cents: %zu\n", high_spend_days);
    return 0;
}
```

The total is 6,990 cents, the average is about 998.6 cents, and two days exceed 1,000 cents. The program uses an integer for fixed minor-unit inputs and converts the total before division.

| [Previous: Visit Array Elements with a Loop](049-visit-array-elements-with-a-loop.md) | [All chapters](../README.md) | [Next: Arrange Data in a Two-Dimensional Array](051-arrange-data-in-a-two-dimensional-array.md) |
| --- | :---: | ---: |

## References

- [Arrays](https://en.cppreference.com/w/c/language/array)
