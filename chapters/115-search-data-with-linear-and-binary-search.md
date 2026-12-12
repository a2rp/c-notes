# 115 - Search Data with Linear and Binary Search

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 047 - Store Related Values in an Array, Chapter 114 - Understand Data Structures and Algorithms

**Core idea:** Linear search checks items one by one and works on unsorted data. Binary search repeatedly halves a sorted search range and can find a value in logarithmic steps.

| [Previous: Understand Data Structures and Algorithms](114-understand-data-structures-and-algorithms.md) | [All chapters](../README.md) | [Next: Sort Values with Bubble Sort and `qsort`](116-sort-values-with-bubble-sort-and-qsort.md) |
| --- | :---: | --- |

## Linear search

Visit each element until it matches the target or the array ends. Return an index or a sentinel value such as -1 when not found.

```c
int linear_search(const int values[], size_t count, int target)
{
    for (size_t i = 0; i < count; i++) {
        if (values[i] == target) return (int)i;
    }
    return -1;
}
```

This example assumes any matching index fits in `int`. For very large arrays, use a `size_t` output parameter and a separate status return. Linear search takes up to `count` comparisons.

## Binary search on sorted data

Binary search needs values sorted in ascending order. Compare the target with the middle value, then discard the half that cannot contain it.

```c
int binary_search(const int values[], size_t count, int target)
{
    size_t low = 0;
    size_t high = count; /* Exclusive upper bound. */

    while (low < high) {
        size_t middle = low + (high - low) / 2;
        if (values[middle] == target) return (int)middle;
        if (values[middle] < target) low = middle + 1;
        else high = middle;
    }
    return -1;
}
```

The half-open range `[low, high)` avoids subtracting one from an unsigned `high` when the array is empty. The midpoint expression avoids `low + high` overflow. This code still has the same index-to-`int` assumption as the linear example.

## Understand the trade-off

Linear search is simple and needs no preprocessing. Binary search is faster for repeated searches but requires sorted data. Sorting itself has a cost, so for one lookup in an unsorted short array, linear search may be the better choice.

## Duplicate values

The binary search above may return any matching duplicate. If the task requires the first or last occurrence, continue searching after a match while maintaining the appropriate boundary.

## Solved review questions

1. **Can linear search operate on unsorted values?** Yes; it checks each value independently.
2. **What precondition does binary search require?** The input must be sorted in the same order used by its comparisons.
3. **How many comparisons can a linear search need?** Up to one per element.
4. **What happens when the array is empty in the half-open binary search?** `low < high` is false immediately and the function returns not found.
5. **Does ordinary binary search promise the first duplicate?** No. It may return any matching position.

## Solved exercises

1. **Search `{4, 9, 12}` for 9 linearly.** Compare 4, then 9; return index 1.
2. **Can binary search correctly find 7 in `{10, 2, 7}`?** Not reliably because the array is not sorted.
3. **Why compute `low + (high - low) / 2`?** It avoids the possible overflow in `low + high`.
4. **Which method is simpler for one search in a short unsorted list?** Usually linear search.

## Solved coding challenge

Write a function that reports whether a sorted integer array contains a target using binary search.

```c
int contains_sorted(const int values[], size_t count, int target)
{
    size_t low = 0, high = count;
    while (low < high) {
        size_t mid = low + (high - low) / 2;
        if (values[mid] == target) return 1;
        if (values[mid] < target) low = mid + 1;
        else high = mid;
    }
    return 0;
}
```

The caller guarantees ascending order and a valid array when count is nonzero. Test empty input, the first and last elements, an absent value between elements, and a target outside the range.

| [Previous: Understand Data Structures and Algorithms](114-understand-data-structures-and-algorithms.md) | [All chapters](../README.md) | [Next: Sort Values with Bubble Sort and `qsort`](116-sort-values-with-bubble-sort-and-qsort.md) |
| --- | :---: | --- |

## References

- [bsearch](https://en.cppreference.com/w/c/algorithm/bsearch)
