# 090 - Access Allocated Memory Safely

**Course section:** C memory management

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 089 - Allocate Memory for Runtime Data

**Core idea:** An allocation is a region of bytes, not an automatically bounds-checked array. Track its element count, use valid indexes, initialize before reading, and avoid keeping pointers past the allocation's lifetime.

| [Previous: Allocate Memory for Runtime Data](089-allocate-memory-for-runtime-data.md) | [All chapters](../README.md) | [Next: Resize an Allocation Carefully](091-resize-an-allocation-carefully.md) |
| --- | :---: | --- |

## Treat a successful allocation as an array

After checking the allocation result, use array indexing or pointer arithmetic only within the requested element range. A pointer does not remember that range for you.

```c
size_t count = 3;
int *scores = malloc(count * sizeof *scores);
if (scores == NULL) {
    return 1;
}

scores[0] = 72;
scores[1] = 84;
scores[2] = 91;
printf("Last score: %d\n", scores[count - 1]);
free(scores);
```

This snippet belongs inside a function and needs `<stdio.h>`, `<stdlib.h>`, and `<stddef.h>`. Valid indexes are `0`, `1`, and `2`. Accessing `scores[3]` is outside the allocation and has undefined behavior.

## Keep the count beside the pointer

An `int *` does not reveal its number of elements. Store the count and pass both together so helper functions can validate indexes and loop bounds.

```c
void print_values(const int *values, size_t count)
{
    for (size_t i = 0; i < count; i++) {
        printf("%d\n", values[i]);
    }
}
```

The pointer is `const` because this function only reads the elements. The caller must provide a valid allocation containing at least `count` integers. `const` does not check that promise at runtime.

## Initialize before reading

`malloc` provides uninitialized storage. Assign each element before using its value in a calculation, comparison, or output.

```c
int *temperatures = malloc(2 * sizeof *temperatures);
if (temperatures == NULL) {
    return 1;
}

temperatures[0] = 18;
temperatures[1] = 21;
int average_times_two = temperatures[0] + temperatures[1];
free(temperatures);
```

If only part of an allocation is initialized, only read that initialized part. A common design is to keep a `used` count separate from a `capacity` count.

## Pointer arithmetic has limits

For an array pointer `p`, `p + i` points to element `i` only when `i` is within the array or exactly one past its end. The one-past pointer can be compared or used as an endpoint, but must not be dereferenced.

```c
for (int *current = values; current < values + count; current++) {
    printf("%d\n", *current);
}
```

The expression `values + count` is a valid one-past endpoint. `*(values + count)` is not a valid element access.

## Avoid stale aliases

Two pointers may refer to the same allocation. Freeing through one does not update the other. After release, every alias to that allocation becomes invalid.

```c
int *owner = malloc(sizeof *owner);
if (owner != NULL) {
    int *alias = owner;
    *owner = 7;
    printf("%d\n", *alias);
    free(owner);
    owner = NULL;
    /* alias is dangling and must not be read or freed. */
}
```

Prefer a clear owner and short-lived borrowed pointers. A borrowed pointer may be used only while the owner keeps the allocation alive.

## Solved review questions

1. **Does a pointer store the allocated element count?** No. Keep the count in a separate variable or pass it to the function that uses the pointer.
2. **What indexes are valid for `count` elements?** From zero through `count - 1`, when `count` is greater than zero.
3. **Can a one-past pointer be dereferenced?** No. It is useful as a loop endpoint but does not designate an element.
4. **What happens to an alias after the allocation is freed?** It becomes a dangling pointer and must not be dereferenced or passed to `free`.
5. **Why pass `const int *` to a printing function?** It communicates that the function reads values without modifying them; it does not validate pointer length.

## Solved exercises

1. **How many values can `int *p = malloc(6 * sizeof *p)` hold after success?** Six integers, indexed `0` through `5`.
2. **Is `p[6]` valid for that allocation?** No. It is the first index beyond the allocation.
3. **What should a loop use as its condition for `count` items?** `i < count`, with `i` starting at zero.
4. **Can an uninitialized item be printed safely?** No. Assign a valid value first.

## Solved coding challenge

Implement a helper that finds the largest value in a nonempty allocated array. It returns success through a status value and writes the result through an output pointer.

```c
int find_largest(const int *values, size_t count, int *result)
{
    if (values == NULL || result == NULL || count == 0) {
        return 0;
    }

    int largest = values[0];
    for (size_t i = 1; i < count; i++) {
        if (values[i] > largest) {
            largest = values[i];
        }
    }
    *result = largest;
    return 1;
}
```

The caller supplies at least `count` initialized integers and a valid result pointer. On success the function returns `1`; otherwise it returns `0` and leaves the output unchanged.

| [Previous: Allocate Memory for Runtime Data](089-allocate-memory-for-runtime-data.md) | [All chapters](../README.md) | [Next: Resize an Allocation Carefully](091-resize-an-allocation-carefully.md) |
| --- | :---: | --- |

## References

- [malloc and allocated storage](https://en.cppreference.com/w/c/memory/malloc)
