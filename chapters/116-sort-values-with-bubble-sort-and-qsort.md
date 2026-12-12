# 116 - Sort Values with Bubble Sort and `qsort`

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 047 - Store Related Values in an Array, Chapter 115 - Search Data with Linear and Binary Search

**Core idea:** Sorting arranges elements according to a comparison rule. Bubble sort makes the mechanics visible; the standard `qsort` function handles general arrays when given a correct comparator.

| [Previous: Search Data with Linear and Binary Search](115-search-data-with-linear-and-binary-search.md) | [All chapters](../README.md) | [Next: Build a Last-In, First-Out Stack](117-build-a-last-in-first-out-stack.md) |
| --- | :---: | --- |

## Bubble sort

Bubble sort compares neighboring values and swaps them when they are out of order. After each full pass, the largest remaining value has moved to the end of the unsorted section.

```c
void bubble_sort(int values[], size_t count)
{
    for (size_t end = count; end > 1; end--) {
        int changed = 0;
        for (size_t i = 1; i < end; i++) {
            if (values[i - 1] > values[i]) {
                int temp = values[i - 1];
                values[i - 1] = values[i];
                values[i] = temp;
                changed = 1;
            }
        }
        if (!changed) break;
    }
}
```

The early exit stops when a pass makes no swaps. Bubble sort is easy to learn, but its worst-case work grows roughly with the square of the number of elements, so it is unsuitable for large collections.

## Sort with the standard `qsort`

`qsort` receives a base pointer, element count, element size, and comparator function. The comparator returns a negative value, zero, or a positive value when the first item is less than, equal to, or greater than the second.

```c
int compare_ints(const void *left, const void *right)
{
    int a = *(const int *)left;
    int b = *(const int *)right;
    return (a > b) - (a < b);
}

qsort(values, count, sizeof values[0], compare_ints);
```

The comparator avoids `a - b`, which can overflow for extreme integers. Include `<stdlib.h>` for `qsort` and `<stddef.h>` if using `size_t` in surrounding code.

## Sort records by a field

The comparator can inspect structure members and define a chosen ordering.

```c
struct Product { int code; double price; };

int compare_products(const void *left, const void *right)
{
    const struct Product *a = left;
    const struct Product *b = right;
    return (a->code > b->code) - (a->code < b->code);
}
```

This orders products by code. The comparison must be consistent; changing its rule changes the resulting order.

## Stability and ordering

An algorithm is stable when equal-key elements keep their original relative order. The C standard does not promise that `qsort` is stable. If stability matters, include a tie-breaker in the key or use a stable algorithm.

## Solved review questions

1. **What does one bubble-sort pass do?** It moves large out-of-order values toward the end through adjacent swaps.
2. **What does a `qsort` comparator return for equality?** Zero.
3. **Why avoid returning `a - b` from an integer comparator?** The subtraction can overflow for extreme values.
4. **Does `qsort` promise a stable ordering?** No.
5. **Why is bubble sort primarily useful for learning?** Its cost grows quadratically in the worst case, making it inefficient for large inputs.

## Solved exercises

1. **Sort `{5, 2, 4}` ascending by bubble sort.** Compare 5 and 2 then swap, compare 5 and 4 then swap, giving `{2, 4, 5}` after the pass.
2. **What does the comparator return when values are equal?** Zero.
3. **How can a comparator sort in descending order without subtracting?** Compare `b` to `a` with relational operators.
4. **What is the cost class of bubble sort in the worst case?** Quadratic, commonly written `O(n^2)`.

## Solved coding challenge

Write a comparator for sorting integers from largest to smallest.

```c
int compare_ints_descending(const void *left, const void *right)
{
    int a = *(const int *)left;
    int b = *(const int *)right;
    return (b > a) - (b < a);
}
```

Call `qsort(values, count, sizeof values[0], compare_ints_descending)`. The comparator avoids subtraction and places larger integers before smaller ones.

| [Previous: Search Data with Linear and Binary Search](115-search-data-with-linear-and-binary-search.md) | [All chapters](../README.md) | [Next: Build a Last-In, First-Out Stack](117-build-a-last-in-first-out-stack.md) |
| --- | :---: | --- |

## References

- [qsort](https://en.cppreference.com/w/c/algorithm/qsort)
