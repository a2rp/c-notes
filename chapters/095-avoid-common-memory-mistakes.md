# 095 - Avoid Common Memory Mistakes

**Course section:** C memory management

**Prerequisites:** Chapter 088 - Manage Memory During a Program, Chapter 091 - Resize an Allocation Carefully, Chapter 094 - Use Dynamic Memory in a Practical Example

**Core idea:** Memory bugs often come from losing track of bounds, initialization, ownership, or lifetime. A small set of repeatable checks prevents leaks, invalid writes, double frees, and use-after-free errors.

| [Previous: Use Dynamic Memory in a Practical Example](094-use-dynamic-memory-in-a-practical-example.md) | [All chapters](../README.md) | [Next: Recognize Common C Program Errors](096-recognize-common-c-program-errors.md) |
| --- | :---: | --- |

## Memory leaks

A leak occurs when an allocation is still live but the program loses every way to release it. Release resources on every path or transfer ownership clearly.

```c
int *value = malloc(sizeof *value);
if (value == NULL) {
    return 1;
}
*value = 10;
free(value);
```

Returning before the `free` in a larger function can leak. Review early-return paths and use one cleanup block when several paths own resources.

## Out-of-bounds access

An array allocation does not enforce its own bounds. Keep a count, use a strict `< count` loop condition, and validate indexes received from input.

```c
for (size_t i = 0; i < count; i++) {
    items[i] = 0;
}
```

The condition `i <= count` runs one step too far. If the count is zero, do not access index zero.

## Use-after-free and double free

After releasing a block, its old pointers are invalid. Do not read, write, or release the same block again through another alias.

```c
free(items);
items = NULL;
```

Resetting this one owner variable helps, but aliases elsewhere still need to be removed or kept from use. Clear ownership rules are more reliable than trying to repair every pointer after the fact.

## Uninitialized data

`malloc` does not set object values. Reading an element before assigning it can produce an indeterminate value and undefined behavior for many types.

```c
int *items = malloc(2 * sizeof *items);
if (items != NULL) {
    items[0] = 3;
    items[1] = 6;
    int total = items[0] + items[1];
    free(items);
}
```

Initialize every element that the program may read. Track a used length when only some entries have been filled.

## Incorrect `realloc` handling

Do not overwrite the only owner pointer before checking the result.

```c
int *grown = realloc(items, new_count * sizeof *items);
if (grown == NULL) {
    /* items still owns the old allocation. */
} else {
    items = grown;
}
```

Also guard the multiplication and do not use interior pointers after a successful resize unless they are recomputed.

## Shallow copies of owning pointers

Copying an owning struct by assignment duplicates pointer values, not allocations. Decide whether the copy borrows, shares, or deep-copies its resources.

```c
struct Record second = first; /* Pointer members are copied as addresses. */
```

If both records call a destructor that frees the same member, the program double-frees. Either define a deep-copy function or prevent ownership from being duplicated.

## A practical review checklist

- Is every allocation result checked before access?
- Is the allocation size multiplication safe?
- Is every element initialized before reading?
- Are indexes within the current length or capacity as appropriate?
- Does each allocation have one documented owner?
- Does every owned block get released exactly once?
- After `realloc`, does the code use the returned pointer and update metadata only on success?
- Can a pointer outlive the object it points into?

## Solved review questions

1. **What mistake can an early return create after allocation?** A memory leak if the function does not release or transfer the allocation first.
2. **Why is `i <= count` incorrect for array traversal?** It attempts to access index `count`, one past the final valid index.
3. **Does nulling one pointer clear aliases?** No. Aliases need their own lifetime and ownership treatment.
4. **What is safer than `items = realloc(items, size)`?** Assign to a temporary pointer, check it, then replace `items` on success.
5. **Why can copying a struct with an owning pointer be dangerous?** Both copies may release or access the same underlying allocation.

## Solved exercises

1. **Find the off-by-one bug:** `for (size_t i = 0; i <= length; i++) print(items[i]);` Change `<=` to `<`.
2. **Fix the leak:** If a helper allocates then reports an error, release the allocation before returning or transfer it to a documented owner.
3. **What should happen to newly grown array elements?** Initialize them before reading.
4. **How can a shallow-copy ownership bug be prevented?** Use a documented borrow, implement a deep copy, or avoid copying the owning object.

## Solved coding challenge

Review and repair this append function, which has both an out-of-bounds write and unsafe resize handling.

```c
int append_value(int **items, size_t *length, size_t *capacity, int value)
{
    if (items == NULL || length == NULL || capacity == NULL) {
        return 0;
    }

    if (*length == *capacity) {
        if (*capacity > SIZE_MAX / 2) return 0;
        size_t next = *capacity == 0 ? 4 : *capacity * 2;
        if (next > SIZE_MAX / sizeof **items) return 0;
        int *grown = realloc(*items, next * sizeof **items);
        if (grown == NULL) return 0;
        *items = grown;
        *capacity = next;
    }

    (*items)[*length] = value;
    (*length)++;
    return 1;
}
```

Include `<stddef.h>`, `<stdint.h>`, and `<stdlib.h>`. The function preserves the original pointer on allocation failure, checks capacity growth, writes at the first unused index, and increases the logical length only after the new value is stored. The caller remains responsible for freeing the array.

| [Previous: Use Dynamic Memory in a Practical Example](094-use-dynamic-memory-in-a-practical-example.md) | [All chapters](../README.md) | [Next: Recognize Common C Program Errors](096-recognize-common-c-program-errors.md) |
| --- | :---: | --- |

## References

- [CERT C dynamic memory rules](https://wiki.sei.cmu.edu/confluence/display/c/MEM31-C.+Free+dynamically+allocated+memory+when+no+longer+needed)
