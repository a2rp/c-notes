# 089 - Allocate Memory for Runtime Data

**Course section:** C memory management

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 088 - Manage Memory During a Program

**Core idea:** `malloc` and `calloc` request storage while a program runs. Check that the request succeeded, calculate its size safely, initialize values before reading them, and eventually release the allocation.

| [Previous: Manage Memory During a Program](088-manage-memory-during-a-program.md) | [All chapters](../README.md) | [Next: Access Allocated Memory Safely](090-access-allocated-memory-safely.md) |
| --- | :---: | --- |

## Include the allocation tools

The standard allocation functions are declared in `<stdlib.h>`. `size_t`, the type used for object sizes, is available through standard headers such as `<stddef.h>`.

```c
#include <stddef.h>
#include <stdlib.h>
```

## Allocate one object with `malloc`

`malloc(byte_count)` requests a block of at least the requested number of bytes. On success it returns a pointer to the block. On failure it returns `NULL`. The returned bytes are uninitialized, so assign a value before reading it.

```c
int *score = malloc(sizeof *score);
if (score == NULL) {
    /* Handle the allocation failure. */
} else {
    *score = 95;
    /* Use *score here. */
    free(score);
    score = NULL;
}
```

Using `sizeof *score` keeps the requested size tied to the pointed-to type. If the pointer type later changes, the expression still requests the correct size.

## Allocate an array

For an array, multiply the element count by the size of one element. `sizeof *values` is usually safer to maintain than repeating the type name.

```c
size_t count = 4;
int *values = malloc(count * sizeof *values);

if (values == NULL) {
    /* Report the problem or choose another program path. */
} else {
    for (size_t i = 0; i < count; i++) {
        values[i] = (int)(i * 10);
    }

    free(values);
    values = NULL;
}
```

For this example the array has four `int` elements. Valid indexes are `0` through `3`; allocation does not make out-of-range indexes safe.

## Zero-initialize with `calloc`

`calloc(element_count, element_size)` requests space for an array and initializes all its bytes to zero. This is useful when zero is a valid initial value for the data being represented.

```c
size_t count = 3;
double *measurements = calloc(count, sizeof *measurements);

if (measurements == NULL) {
    /* Handle failure before access. */
} else {
    for (size_t i = 0; i < count; i++) {
        printf("%.1f\n", measurements[i]);
    }
    free(measurements);
}
```

`calloc` guarantees all bits in the requested bytes are zero. For integer counters this gives the expected starting value of zero. Do not assume an all-bits-zero representation is the semantic zero for every possible type, such as every floating-point or pointer type. Initialize objects explicitly when their required starting state is more specific.

## Protect the size calculation

Multiplying an untrusted count by an element size can overflow `size_t`. If it does, the program may allocate a block that is too small and later write past its end. Before multiplying, compare the count against the largest safe count.

```c
#include <stdint.h>

int *make_values(size_t count)
{
    if (count == 0 || count > SIZE_MAX / sizeof(int)) {
        return NULL;
    }

    int *values = malloc(count * sizeof *values);
    return values;
}
```

`SIZE_MAX` is provided by `<stdint.h>` in C99 and later. A caller must still check the returned pointer and must free it after use. This function leaves element initialization to its caller.

## Keep ownership and cleanup clear

An allocation should have a clear owner. The owner is responsible for freeing the block exactly once or transferring that responsibility to another function. If a function returns an allocated pointer, document that the caller owns it.

```c
int *make_counter(void)
{
    int *counter = malloc(sizeof *counter);
    if (counter == NULL) {
        return NULL;
    }

    *counter = 0;
    return counter; /* Ownership passes to the caller. */
}

int main(void)
{
    int *counter = make_counter();
    if (counter == NULL) {
        return 1;
    }

    (*counter)++;
    printf("%d\n", *counter);
    free(counter);
    return 0;
}
```

Include `<stdio.h>` for `printf`. A real program may report allocation errors with a message and use a consistent cleanup path.

## Choose between `malloc` and `calloc`

- Use `malloc(bytes)` when you will initialize every value before reading it, or when preserving uninitialized bytes is specifically required.
- Use `calloc(count, size)` when a zero-filled starting block is useful.
- Both can fail and return `NULL`.
- Both return storage that must be released with `free` when its lifetime ends.

## Solved review questions

1. **What does `malloc` return if it cannot satisfy a request?** It returns `NULL`; the program must check before dereferencing the pointer.
2. **Are values from `malloc` automatically zero?** No. Treat them as uninitialized and assign valid values before reading.
3. **What is the main difference between `calloc` and `malloc`?** `calloc` takes an element count and element size and zero-initializes the requested bytes; `malloc` takes a byte count and does not initialize them.
4. **Why use `sizeof *pointer`?** It expresses the size of the pointed-to object and continues to match if the pointed-to type changes.
5. **Why check `count > SIZE_MAX / sizeof *items` before multiplying?** It prevents the byte-count multiplication from wrapping to a smaller size.
6. **Who frees memory returned by a creation function?** The documented owner. When the function transfers ownership to its caller, the caller eventually calls `free`.

## Solved exercises

1. **Allocate space for eight `char` values.** `char *letters = malloc(8 * sizeof *letters);` then check `letters != NULL` before use.
2. **Start four integer counters at zero.** `int *counts = calloc(4, sizeof *counts);` then check the result and later call `free(counts)`.
3. **What is unsafe about this?** `int *items = malloc(5 * sizeof *items); printf("%d", items[0]);` It reads an uninitialized value. Assign `items[0]` first and check allocation success.
4. **Should `free` be called after a failed allocation?** `free(NULL)` is valid, but no allocated block exists. Handle the failure and avoid accessing the pointer.
5. **How many bytes are requested for `n` objects of type `T`?** `n * sizeof(T)`, after ensuring the multiplication cannot overflow. Prefer `n * sizeof *ptr` when `ptr` points to `T`.

## Solved coding challenge

Write a function that allocates a zero-initialized array of integers, fills it with consecutive values beginning at a requested starting number, and returns it to the caller. Return `NULL` for an invalid or failed request.

```c
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>

int *make_sequence(size_t count, int first_value)
{
    if (count == 0 || count > SIZE_MAX / sizeof(int)) {
        return NULL;
    }

    int *items = calloc(count, sizeof *items);
    if (items == NULL) {
        return NULL;
    }

    for (size_t i = 0; i < count; i++) {
        items[i] = first_value + (int)i;
    }
    return items;
}
```

The caller must verify the pointer, use only indexes below `count`, and call `free(items)` once. In production code, also constrain `count` so converting the index to `int` and adding it to `first_value` cannot overflow.

| [Previous: Manage Memory During a Program](088-manage-memory-during-a-program.md) | [All chapters](../README.md) | [Next: Access Allocated Memory Safely](090-access-allocated-memory-safely.md) |
| --- | :---: | --- |

## References

- [malloc](https://en.cppreference.com/w/c/memory/malloc)
