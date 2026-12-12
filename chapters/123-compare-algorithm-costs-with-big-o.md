# 123 - Compare Algorithm Costs with Big O

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 114 - Understand Data Structures and Algorithms, Chapter 115 - Search Data with Linear and Binary Search

**Core idea:** Big O describes how an algorithm's resource use grows with input size. It helps compare approaches, but it is not a stopwatch or a complete performance measurement.

| [Previous: Store Keyed Values in a Hash Table](122-store-keyed-values-in-a-hash-table.md) | [All chapters](../README.md) | [Next: Practice with Original C Examples](124-practice-with-original-c-examples.md) |
| --- | :---: | --- |

## Constant time: `O(1)`

An operation is constant-time when its work does not grow with the number of items.

```c
int first_item(const int values[])
{
    return values[0];
}
```

This assumes the array is nonempty. It performs one indexed access, regardless of array length.

## Linear time: `O(n)`

An operation is linear when it may inspect each input item once.

```c
int contains(const int values[], size_t count, int target)
{
    for (size_t i = 0; i < count; i++) {
        if (values[i] == target) return 1;
    }
    return 0;
}
```

In the worst case, this linear search checks all `n` values.

## Quadratic time: `O(n^2)`

Two nested loops over the same input often produce quadratic work.

```c
size_t comparisons = 0;
for (size_t i = 0; i < count; i++) {
    for (size_t j = 0; j < count; j++) {
        comparisons++;
    }
}
```

The body can execute `n * n` times. Actual loops may do less, but this is a common upper-bound model.

## Logarithmic and `n log n` growth

Binary search halves the remaining range after each comparison, giving logarithmic growth when data is sorted. Efficient comparison sorts commonly take about `n log n` comparisons, though `qsort`'s specific algorithm and complexity are not guaranteed by the C standard.

## Ignore constant factors for growth comparison

For a growth comparison, `3n + 20` is `O(n)` because the linear term dominates as `n` becomes large. Big O suppresses constants and lower-order terms. For small inputs, constant factors still affect real elapsed time.

## Time and space costs

Time complexity estimates operation growth; space complexity estimates extra storage growth. An algorithm may use `O(n)` time but only `O(1)` additional space, or trade extra storage for faster lookups.

## Solved review questions

1. **What does `n` usually represent?** Input size, such as the number of values.
2. **What is the worst-case time growth of a full linear search?** `O(n)`.
3. **What pattern often indicates `O(n^2)` work?** Two nested loops that each scale with `n`.
4. **What does binary search require to achieve logarithmic comparisons?** A sorted range and a correct halving step.
5. **Does Big O tell the exact runtime in milliseconds?** No; it describes growth, while actual time depends on hardware, implementation, data, and other factors.

## Solved exercises

1. **Classify one array element access by index.** `O(1)`.
2. **Classify a loop that visits every item once.** `O(n)`.
3. **Classify a nested loop over every pair of items.** `O(n^2)`.
4. **Simplify `5n + 8` in Big O notation.** `O(n)`.

## Solved coding challenge

Write a function that counts how many times a target occurs. State its time and extra-space costs.

```c
size_t count_matches(const int values[], size_t count, int target)
{
    size_t matches = 0;
    for (size_t i = 0; i < count; i++) {
        if (values[i] == target) matches++;
    }
    return matches;
}
```

It takes `O(n)` time because it may inspect every element, and `O(1)` additional space because it uses a fixed number of local variables.

| [Previous: Store Keyed Values in a Hash Table](122-store-keyed-values-in-a-hash-table.md) | [All chapters](../README.md) | [Next: Practice with Original C Examples](124-practice-with-original-c-examples.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
