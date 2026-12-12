# 101 - Solve Problems with a Clear Process

**Course section:** Problem solving

**Prerequisites:** Chapter 096 - Recognize Common C Program Errors, Chapter 100 - Validate User Input Safely

**Core idea:** Before writing C code, define the problem, identify inputs and outputs, note constraints, split the work into steps, and test the plan with small examples.

| [Previous: Validate User Input Safely](100-validate-user-input-safely.md) | [All chapters](../README.md) | [Next: Turn a Problem into a Logic Plan](102-turn-a-problem-into-a-logic-plan.md) |
| --- | :---: | --- |

## Specify the task

Write down what the program receives, what it must produce, and any rules or limits. Words such as "largest" or "valid" need precise definitions.

Example task: receive `count` integer measurements, with `count > 0`, and print the largest value. The output is one of the input elements. No sorting is required.

## Work a small example by hand

For values `{4, 9, 2}`, compare them one by one. Start with 4 as the current largest, replace it with 9, then keep 9 after comparing 2. This gives a simple algorithm before any C syntax is written.

## Break the task into steps

1. Read and validate the number of measurements.
2. Read each measurement and detect input failure.
3. Track the largest value seen so far.
4. Print the result.

For a larger task, put each meaningful step in a function with a clear input and output contract.

## Write pseudocode

Pseudocode describes the algorithm without committing to exact C syntax.

```text
largest = first value
for each remaining value:
    if value is greater than largest:
        largest = value
print largest
```

This plan exposes a precondition: a first value must exist. If empty input is allowed, define how that case should be reported before coding.

## Translate one step at a time

```c
int largest_of(const int *values, size_t count, int *result)
{
    if (values == NULL || result == NULL || count == 0) return 0;

    int largest = values[0];
    for (size_t i = 1; i < count; i++) {
        if (values[i] > largest) largest = values[i];
    }
    *result = largest;
    return 1;
}
```

The function states its assumptions through checks and a status return. Include `<stddef.h>` for `size_t` and `NULL`.

## Trace state and test boundaries

Make a trace table with the loop index, current value, and current largest. Also test the smallest allowed count, repeated values, negative values, and invalid input. Use boundary cases to check the specification, not just typical examples.

## Solved review questions

1. **Why specify input and output before coding?** It prevents solving a different problem and reveals missing rules.
2. **What is pseudocode useful for?** Checking the algorithm independently of language syntax.
3. **Why test an empty case explicitly?** The algorithm may rely on an element that does not exist.
4. **What does a trace table show?** How important variable values change as the algorithm executes.
5. **When should a large task be divided into functions?** When parts have clear responsibilities and can be understood or tested independently.

## Solved exercises

1. **Find the largest of 6, 1, and 8 by hand.** Start at 6, replace with 8 after comparing 1 and 8, so the answer is 8.
2. **What must be clarified for an average task?** Whether empty input is allowed, how many values exist, and how input errors are reported.
3. **Name a useful boundary test for a count-limited array.** Test the smallest allowed count and the maximum allowed count.
4. **Why test negative numbers when finding the largest?** It verifies the initial value comes from the data rather than an incorrect assumption that values are nonnegative.

## Solved coding challenge

Design and implement a function that counts how many values exceed a threshold.

```c
size_t count_above(const int *values, size_t count, int threshold)
{
    size_t matches = 0;
    for (size_t i = 0; i < count; i++) {
        if (values[i] > threshold) matches++;
    }
    return matches;
}
```

The caller provides a valid array whenever `count` is nonzero. The loop visits each element once. For `{2, 7, 9}` with threshold `6`, the result is 2.

| [Previous: Validate User Input Safely](100-validate-user-input-safely.md) | [All chapters](../README.md) | [Next: Turn a Problem into a Logic Plan](102-turn-a-problem-into-a-logic-plan.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
