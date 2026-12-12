# 091 - Resize an Allocation Carefully

**Course section:** C memory management

**Prerequisites:** Chapter 089 - Allocate Memory for Runtime Data, Chapter 090 - Access Allocated Memory Safely

**Core idea:** `realloc` changes the size of an allocated block and may move it. Save its result in a temporary pointer so failure does not lose the original allocation.

| [Previous: Access Allocated Memory Safely](090-access-allocated-memory-safely.md) | [All chapters](../README.md) | [Next: Release Memory When Finished](092-release-memory-when-finished.md) |
| --- | :---: | --- |

## The purpose of `realloc`

`realloc(pointer, new_size)` requests a block with a new size. It may extend the existing block in place or move the data to a different address. Existing bytes are preserved up to the smaller of the old and new sizes. New bytes added by growth are uninitialized.

```c
int *values = malloc(3 * sizeof *values);
if (values == NULL) {
    return 1;
}
values[0] = 4;
values[1] = 8;
values[2] = 12;
```

At this point `values` owns three initialized integers. To grow it, use a temporary pointer.

## Keep the original pointer on failure

For a nonzero requested size, if `realloc` fails it returns `NULL` and leaves the original block allocated. Assigning directly to the only pointer would lose the address of that block.

```c
int *grown = realloc(values, 6 * sizeof *values);
if (grown == NULL) {
    free(values);
    return 1;
}

values = grown;
/* The allocation now has room for six integers. */
```

After success, use the returned pointer. The old pointer must be treated as invalid even if the address appears unchanged.

## Update capacity only after success

Store element capacity separately from the pointer. Update it only after the resize succeeds.

```c
size_t capacity = 3;
int *grown = realloc(values, 6 * sizeof *values);
if (grown != NULL) {
    values = grown;
    capacity = 6;
}
```

If `grown` is `NULL`, `values` still points to the original three-element allocation and `capacity` remains three. The program can retry, report failure, or clean up.

## Check multiplication before resizing

The requested byte count must fit in `size_t`. Check before calculating `new_capacity * sizeof *values`.

```c
if (new_capacity > SIZE_MAX / sizeof *values) {
    /* Reject the requested size. */
} else {
    int *grown = realloc(values, new_capacity * sizeof *values);
    if (grown != NULL) {
        values = grown;
        capacity = new_capacity;
    }
}
```

Use `<stdint.h>` for `SIZE_MAX`. For a dynamic array, also keep a `length` representing initialized elements. After successful growth, the extra elements are not automatically initialized.

## Handle zero sizes deliberately

Avoid using `realloc(pointer, 0)` as a portable way to free memory. Its behavior has varied across C versions and implementations. If the desired operation is to release the allocation, call `free` explicitly and reset the owning pointer.

```c
free(values);
values = NULL;
capacity = 0;
```

Only reset the count and capacity when the corresponding allocation has been released or when the object is intentionally empty.

## Do not keep stale interior pointers

If code stores `int *first = &values[0]`, a successful `realloc` can move the allocation. Recompute interior pointers from the new base pointer after resizing.

```c
int *first = values;
int *grown = realloc(values, larger_size);
if (grown != NULL) {
    values = grown;
    first = values; /* Recompute after success. */
}
```

Do not use the old `first` after a successful resize unless it has been recomputed.

## Solved review questions

1. **Can `realloc` move a block?** Yes. Always use the pointer it returns after success.
2. **What happens to the original nonzero-sized allocation if `realloc` fails?** It remains allocated and unchanged, so its original pointer must still be retained.
3. **Why store the result in a temporary pointer?** To preserve the original pointer if the request fails.
4. **Are newly added bytes initialized?** No. Initialize them before reading.
5. **What should code use to release an allocation?** `free(pointer)`, rather than relying on a zero-sized `realloc` request.

## Solved exercises

1. **Grow a four-integer allocation to eight safely.** `int *tmp = realloc(items, 8 * sizeof *items); if (tmp != NULL) { items = tmp; }` Also guard the multiplication when the size comes from user input.
2. **What capacity should be recorded after resize failure?** Keep the old capacity because the old block still exists.
3. **Can an element pointer into a block be reused after successful `realloc`?** No. Recompute it from the returned base pointer.
4. **How do you empty and release a dynamic array?** `free(items); items = NULL; length = 0; capacity = 0;` when those variables describe that allocation.

## Solved coding challenge

Write a helper that attempts to grow an integer array while preserving its old contents and metadata if it fails.

```c
#include <stdint.h>
#include <stdlib.h>

int grow_ints(int **items, size_t *capacity, size_t new_capacity)
{
    if (items == NULL || capacity == NULL || new_capacity <= *capacity ||
        new_capacity > SIZE_MAX / sizeof **items) {
        return 0;
    }

    int *grown = realloc(*items, new_capacity * sizeof **items);
    if (grown == NULL) {
        return 0;
    }

    *items = grown;
    *capacity = new_capacity;
    return 1;
}
```

The caller must pass a valid pointer-to-pointer and capacity pointer. On failure neither metadata value is changed and the original allocation remains owned by the caller. On success the caller must initialize any new elements before reading them.

| [Previous: Access Allocated Memory Safely](090-access-allocated-memory-safely.md) | [All chapters](../README.md) | [Next: Release Memory When Finished](092-release-memory-when-finished.md) |
| --- | :---: | --- |

## References

- [realloc](https://en.cppreference.com/w/c/memory/realloc)
