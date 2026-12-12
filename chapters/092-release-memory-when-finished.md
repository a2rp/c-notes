# 092 - Release Memory When Finished

**Course section:** C memory management

**Prerequisites:** Chapter 088 - Manage Memory During a Program, Chapter 089 - Allocate Memory for Runtime Data

**Core idea:** Every successful allocation should have a clear lifetime and owner. Call `free` once when that lifetime ends, and never use the released pointer again.

| [Previous: Resize an Allocation Carefully](091-resize-an-allocation-carefully.md) | [All chapters](../README.md) | [Next: Store Structures in Dynamic Memory](093-store-structures-in-dynamic-memory.md) |
| --- | :---: | --- |

## Release a block with `free`

`free(pointer)` returns an allocation previously obtained from a standard allocation function. It is safe to call `free(NULL)`. Passing an unrelated pointer, freeing a block twice, or using a block after freeing it causes undefined behavior.

```c
int *number = malloc(sizeof *number);
if (number == NULL) {
    return 1;
}
*number = 25;
printf("%d\n", *number);
free(number);
number = NULL;
```

Setting the owner variable to `NULL` makes a later accidental `free(number)` harmless. It does not clear any copied aliases to the same block.

## Release every element of a dynamic array

An array allocated as one block needs one `free` call for that block. Do not free each element separately unless each element was itself separately allocated.

```c
char *buffer = malloc(128 * sizeof *buffer);
if (buffer != NULL) {
    /* Work with buffer[0] through buffer[127]. */
    free(buffer);
    buffer = NULL;
}
```

The array's elements are part of the same allocation. `free(&buffer[0])` happens to be the same address in some cases, but use the original owning pointer for clarity.

## Use one cleanup path for several resources

When a function acquires multiple resources, every failure path should release resources already acquired. Initialize owner pointers to `NULL` so cleanup can safely release only acquired blocks.

```c
int process_data(size_t count)
{
    int result = 1;
    int *values = NULL;
    char *label = NULL;

    values = malloc(count * sizeof *values);
    if (values == NULL) goto cleanup;

    label = malloc(32 * sizeof *label);
    if (label == NULL) goto cleanup;

    /* Process both resources. */
    result = 0;

cleanup:
    free(label);
    free(values);
    return result;
}
```

For untrusted `count`, check multiplication overflow before allocation. The `goto cleanup` pattern is one straightforward C convention for avoiding duplicated cleanup code; a small function can instead use clearly structured early returns.

## Understand ownership transfer

If a function returns an allocated pointer, define whether the caller owns it. If a function accepts a pointer, specify whether it only borrows the memory or takes ownership.

```c
/* Caller owns the returned copy and must free it. */
int *copy_one(int value)
{
    int *copy = malloc(sizeof *copy);
    if (copy != NULL) {
        *copy = value;
    }
    return copy;
}
```

Names and comments can make the contract clear. Do not let both caller and callee believe they own the same allocation.

## Releasing nested allocations

If each pointer in a collection owns a separate allocation, release each inner block before releasing the outer collection.

```c
char **names = calloc(2, sizeof *names);
if (names != NULL) {
    names[0] = malloc(16 * sizeof *names[0]);
    names[1] = malloc(16 * sizeof *names[1]);

    /* Check each allocation before writing through it. */
    free(names[1]);
    free(names[0]);
    free(names);
}
```

Production code must handle partial failure: if the second string allocation fails, the first one still needs to be freed. A single flat character buffer can be simpler when independent string ownership is unnecessary.

## Solved review questions

1. **Is `free(NULL)` valid?** Yes, it does nothing.
2. **Should each element of one allocated array be freed separately?** No. Free the array's owning base pointer once.
3. **Can a pointer be used after `free`?** No. Its value is dangling; do not read through it or free it again.
4. **Why initialize owner pointers to `NULL`?** Cleanup can safely call `free` on pointers whose allocation may not have happened.
5. **How should nested allocations be released?** Free each owned inner allocation, then free the outer allocation that stores their pointers.

## Solved exercises

1. **A `malloc` call returned `NULL`. Is it necessary to call `free`?** No allocation was obtained. A cleanup call to `free(NULL)` is harmless.
2. **A function returns an allocated string. Who releases it?** The documented owner. If ownership transfers to the caller, the caller releases it.
3. **Can setting `owner = NULL` repair a separate alias?** No. The alias remains dangling.
4. **How many `free` calls should release one `malloc` array?** One call using its owning pointer.

## Solved coding challenge

Write a function that creates an array of `count` integers, fills it with a fixed value, prints the values, and releases the allocation on every successful-allocation path.

```c
int print_repeated(size_t count, int value)
{
    if (count == 0 || count > SIZE_MAX / sizeof(int)) {
        return 0;
    }

    int *items = malloc(count * sizeof *items);
    if (items == NULL) {
        return 0;
    }

    for (size_t i = 0; i < count; i++) {
        items[i] = value;
        printf("%d\n", items[i]);
    }

    free(items);
    return 1;
}
```

Include `<stdio.h>`, `<stdint.h>`, and `<stdlib.h>`. The function returns failure for zero count, an overflowing size request, or allocation failure. The allocated block is released before a successful return.

| [Previous: Resize an Allocation Carefully](091-resize-an-allocation-carefully.md) | [All chapters](../README.md) | [Next: Store Structures in Dynamic Memory](093-store-structures-in-dynamic-memory.md) |
| --- | :---: | --- |

## References

- [free](https://en.cppreference.com/w/c/memory/free)
