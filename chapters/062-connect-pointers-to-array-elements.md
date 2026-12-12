# 062 - Connect Pointers to Array Elements

**Course section:** C memory and pointers

**Prerequisites:** Chapter 047 - Store Several Values in an Array, Chapter 048 - Find an Array's Element Count, Chapter 061 - Store and Use an Address with a Pointer

**Core idea:** In most expressions, an array converts to a pointer to its first element. Pointer indexing can access array elements, but the array's element count and valid bounds must still be tracked separately.

| [Previous: Store and Use an Address with a Pointer](061-store-and-use-an-address-with-a-pointer.md) | [All chapters](../README.md) | [Next: Move Through Elements with Pointer Arithmetic](063-move-through-elements-with-pointer-arithmetic.md) |
| --- | :---: | ---: |

## An array can provide a pointer to its first element

```c
int values[] = {10, 20, 30};
int *first = values;
```

In this initialization, `values` converts to a pointer to `values[0]`. The array itself still has three elements; the pointer does not carry the array length.

## Index through a pointer

```c
printf("%d\n", first[0]);
printf("%d\n", first[1]);
```

The subscript operator works with a pointer and an index. `first[1]` accesses the second integer.

## Array indexing is defined through pointer arithmetic

For a valid array element, `array[index]` is defined in terms of pointer addition and dereferencing. These expressions access the same element:

```c
values[2]
*(values + 2)
```

Prefer normal array indexing in beginner code because it clearly communicates the intended element access.

## Pass an array and its length to a function

```c
#include <stddef.h>
#include <stdio.h>

void print_values(const int values[], size_t count)
{
    for (size_t index = 0; index < count; index++) {
        printf("%d\n", values[index]);
    }
}
```

The parameter is adjusted to a pointer type. The function receives `count` separately so it knows how many elements it may access.

## Protect arrays from accidental writes with `const`

The parameter `const int values[]` means this function should not modify the elements through that parameter. It is a useful promise for functions that only read an array.

```c
int sum_values(const int values[], size_t count)
{
    int total = 0;
    for (size_t index = 0; index < count; index++) {
        total += values[index];
    }
    return total;
}
```

The caller remains responsible for passing a pointer to at least `count` valid elements.

## Do not access outside the array

For an array of `count` elements, valid element indexes are from 0 through `count - 1` when count is positive. A pointer to one past the final element may be formed for loop comparisons, but it must not be dereferenced.

```c
for (int *current = values; current < values + count; current++) {
    printf("%d\n", *current);
}
```

This loop dereferences only pointers to actual elements and stops at the one-past pointer. Pointer arithmetic is explained in the next chapter.

## Solved review questions

1. **What does an array usually convert to in an expression?** A pointer to its first element.
2. **Does a pointer know how many array elements exist?** No. Pass or otherwise track the count.
3. **Which element does `values[2]` access?** The third element.
4. **Can a one-past-the-end pointer be dereferenced?** No.
5. **What does `const int values[]` communicate in a function parameter?** The function should not modify elements through that parameter.

## Solved exercises

1. **Initialize a pointer to the first element of `int nums[4]`.** `int *pointer = nums;`.
2. **Read the fourth element through that pointer.** `pointer[3]`, if the array has at least four elements.
3. **How can a function know the count of an array passed to it?** Receive the count as another parameter.
4. **What does `*(values + 1)` access?** The second array element, if it exists.
5. **May a loop compare against one-past the end?** Yes, it may form and compare that pointer within the same array, but must not dereference it.

## Solved coding challenge: find the first value over a limit

Write a function that searches an array and returns a pointer to the first value greater than a limit, or `NULL` if none exists.

```c
#include <stddef.h>
#include <stdio.h>

const int *find_above(const int values[], size_t count, int limit)
{
    for (size_t index = 0; index < count; index++) {
        if (values[index] > limit) {
            return &values[index];
        }
    }
    return NULL;
}

int main(void)
{
    int readings[] = {12, 18, 23, 17};
    size_t count = sizeof readings / sizeof readings[0];
    const int *match = find_above(readings, count, 20);

    if (match != NULL) {
        printf("First value above limit: %d\n", *match);
    } else {
        puts("No matching value.");
    }
    return 0;
}
```

The result is 23. The returned pointer points into the still-live array in `main`, and the caller checks for `NULL` before dereferencing it.

| [Previous: Store and Use an Address with a Pointer](061-store-and-use-an-address-with-a-pointer.md) | [All chapters](../README.md) | [Next: Move Through Elements with Pointer Arithmetic](063-move-through-elements-with-pointer-arithmetic.md) |
| --- | :---: | ---: |

## References

- [Pointers and arrays](https://en.cppreference.com/w/c/language/array)
