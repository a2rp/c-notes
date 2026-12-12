# 070 - Solve Function Design Challenges

**Course section:** C functions

**Prerequisites:** Chapter 066 - Pass Information to a Function, Chapter 067 - Update Caller Data Through a Pointer, Chapter 069 - Declare a Function Before Calling It

**Core idea:** Solve a larger task by choosing small function interfaces, assigning each function one responsibility, and checking normal and boundary cases.

| [Previous: Declare a Function Before Calling It](069-declare-a-function-before-calling-it.md) | [All chapters](../README.md) | [Next: Calculate with Standard Math Functions](071-calculate-with-standard-math-functions.md) |
| --- | :---: | --- |

## Plan the interface before writing the body

For a score summary, decide what information is needed and what result is produced:

```c
double average_score(const int scores[], size_t count);
int find_maximum(const int values[], size_t count, int *maximum);
```

The first function returns one average. The second needs a status result because an empty array has no maximum; it writes the answer through a pointer only when it has one. An array parameter does not carry its element count, so pass the count separately.

## Validate inputs at the boundary

```c
#include <stddef.h>

double average_score(const int scores[], size_t count)
{
    if (scores == NULL || count == 0) {
        return 0.0;
    }

    long total = 0;
    for (size_t index = 0; index < count; ++index) {
        total += scores[index];
    }
    return (double)total / (double)count;
}
```

This example uses `0.0` as a simple fallback. A real API should distinguish an invalid or empty input from a legitimate average of zero, perhaps by returning a status and writing the average through an output pointer.

## Keep one function responsible for one step

```c
int find_maximum(const int values[], size_t count, int *maximum)
{
    if (values == NULL || maximum == NULL || count == 0) {
        return 0;
    }

    int largest = values[0];
    for (size_t index = 1; index < count; ++index) {
        if (values[index] > largest) {
            largest = values[index];
        }
    }
    *maximum = largest;
    return 1;
}
```

The function returns `1` when it writes a result and `0` for invalid input. This avoids pretending that a valid maximum is always available.

## Test a function with representative cases

For a maximum function, test a single element, several elements, negative numbers, and invalid empty input. A tiny test harness can report failures:

```c
int main(void)
{
    int values[] = {-4, 8, 2};
    int largest = 0;

    if (!find_maximum(values, 3, &largest) || largest != 8) {
        return 1;
    }
    if (find_maximum(values, 0, &largest)) {
        return 1;
    }
    return 0;
}
```

Returning zero from `main` signals success; a nonzero value signals a failed check.

## Improve names and avoid hidden side effects

Prefer `calculate_average(scores, count)` to a vague name such as `do_work`. A calculation function should usually return its result instead of printing it, so callers can choose how to use the result. Avoid modifying global state unexpectedly.

## Solved review questions

1. **Why pass an array's count separately?** A function parameter written as an array is adjusted to a pointer and does not carry the element count.
2. **How can a function report that no maximum exists for an empty array?** Return a status and only write through the output pointer on success.
3. **Why test a one-element array?** It checks the boundary where the initial element is already the complete answer.
4. **Should a reusable calculation always print its own result?** No. Returning a value keeps the calculation usable in different contexts.
5. **What should a clear function name tell the reader?** The action performed and, where helpful, the value being acted on.

## Solved exercises

1. **What is the maximum of `{3, -2, 11, 5}`?** `11`.
2. **What should `find_maximum` do when `count` is zero?** Return failure and leave the output value untouched.
3. **How many times does the loop inspect elements for an array of one value?** Zero times after initialization, because index starts at one; the first value is already the maximum.
4. **Why is a `long` accumulator used for a set of `int` values?** It provides more range on common implementations, though a robust API should still consider overflow for its target platform and input limits.

## Solved coding challenge

Write a function that returns the count of values meeting a minimum score. It must not print, and it must handle an empty array.

```c
#include <stddef.h>

size_t count_at_least(const int scores[], size_t count, int minimum)
{
    if (scores == NULL) {
        return 0;
    }

    size_t matches = 0;
    for (size_t index = 0; index < count; ++index) {
        if (scores[index] >= minimum) {
            ++matches;
        }
    }
    return matches;
}
```

For `{65, 80, 92, 79}` with minimum `80`, it returns `2`. With count zero, it returns `0` without reading an element.

| [Previous: Declare a Function Before Calling It](069-declare-a-function-before-calling-it.md) | [All chapters](../README.md) | [Next: Calculate with Standard Math Functions](071-calculate-with-standard-math-functions.md) |
| --- | :---: | --- |

## References

- [C function declarations and definitions](https://en.cppreference.com/w/c/language/functions)
