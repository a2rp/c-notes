# 049 - Visit Array Elements with a Loop

**Course section:** C arrays

**Prerequisites:** Chapter 043 - Repeat a Counted Task with `for`, Chapter 047 - Store Several Values in an Array, Chapter 048 - Find an Array's Element Count

**Core idea:** A loop can visit each array element by index. Keep the index within the array's bounds, and use the loop to display, total, count, or search values.

| [Previous: Find an Array's Element Count](048-find-an-arrays-element-count.md) | [All chapters](../README.md) | [Next: Use Arrays in Practical Summaries](050-use-arrays-in-practical-summaries.md) |
| --- | :---: | ---: |

## Print each element

```c
#include <stdio.h>

int main(void)
{
    int levels[] = {2, 4, 6, 8};
    size_t count = sizeof levels / sizeof levels[0];

    for (size_t index = 0; index < count; index++) {
        printf("Level %zu: %d\n", index, levels[index]);
    }
    return 0;
}
```

The loop visits indexes 0 through 3. A `size_t` index pairs naturally with the count returned by the `sizeof` expression.

## Calculate a sum and average

```c
int readings[] = {10, 12, 9, 13};
size_t count = sizeof readings / sizeof readings[0];
int total = 0;

for (size_t index = 0; index < count; index++) {
    total += readings[index];
}
double average = count > 0 ? (double)total / count : 0.0;
```

The total is 44 and the average is 11.0. The conditional prevents dividing by zero if the design permits an empty array represented by a count of zero.

## Find a largest value

Start with the first element when the array is known to be nonempty, then compare the remaining elements:

```c
int values[] = {14, 8, 23, 17};
size_t count = sizeof values / sizeof values[0];
int largest = values[0];

for (size_t index = 1; index < count; index++) {
    if (values[index] > largest) {
        largest = values[index];
    }
}
```

The largest value is 23. This algorithm requires at least one element. Check the count before reading element zero if the array could be empty.

## Count values that satisfy a condition

```c
int temperatures[] = {12, 19, 22, 17, 25};
size_t count = sizeof temperatures / sizeof temperatures[0];
size_t warm_days = 0;

for (size_t index = 0; index < count; index++) {
    if (temperatures[index] >= 20) {
        warm_days++;
    }
}
```

There are two warm days. The counter uses `size_t` because it represents an element count.

## Search for a value

```c
int codes[] = {104, 208, 312};
size_t count = sizeof codes / sizeof codes[0];
int target = 208;
int found = 0;

for (size_t index = 0; index < count; index++) {
    if (codes[index] == target) {
        found = 1;
        break;
    }
}
```

The loop stops after finding the target. A later chapter discusses strings and searching text.

## Solved review questions

1. **What is the usual loop condition for `count` array elements?** `index < count`.
2. **How do you calculate an average without integer truncation?** Convert the total to floating point before division.
3. **What must be true before reading `values[0]`?** The array must contain at least one element.
4. **When can a search loop use `break`?** As soon as a matching item is found, if no later work is needed.
5. **What type is a natural choice for an array index and element count?** `size_t`.

## Solved exercises

1. **Print all three values in `{5, 10, 15}`.** Use an index from zero while it is less than the calculated element count.
2. **Total `{3, 7, 2}`.** Add each item in a loop; the sum is 12.
3. **Count values greater than 10 in `{8, 11, 15, 10}`.** Increment for 11 and 15, giving a count of 2.
4. **Find the minimum in a nonempty array.** Initialize `minimum` from the first element and compare the remaining values.
5. **How should a function process a potentially empty array?** Check whether the count is zero before accessing any element.

## Solved coding challenge: report a week of readings

Calculate the total, average, and highest reading in a fixed set of values.

```c
#include <stdio.h>

int main(void)
{
    int readings[] = {12, 15, 11, 18, 14, 16, 13};
    size_t count = sizeof readings / sizeof readings[0];
    int total = 0;
    int highest = readings[0];

    for (size_t index = 0; index < count; index++) {
        total += readings[index];
        if (readings[index] > highest) {
            highest = readings[index];
        }
    }

    double average = (double)total / count;
    printf("Total: %d\n", total);
    printf("Average: %.2f\n", average);
    printf("Highest: %d\n", highest);
    return 0;
}
```

The total is 99, the average is about 14.14, and the highest reading is 18. This example's array is known to be nonempty, so initializing `highest` from its first element is valid.

| [Previous: Find an Array's Element Count](048-find-an-arrays-element-count.md) | [All chapters](../README.md) | [Next: Use Arrays in Practical Summaries](050-use-arrays-in-practical-summaries.md) |
| --- | :---: | ---: |

## References

- [Array subscripting](https://en.cppreference.com/w/c/language/operator_member_access)
