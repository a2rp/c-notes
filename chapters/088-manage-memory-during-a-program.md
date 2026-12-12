# 088 - Manage Memory During a Program

**Course section:** C memory management

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 079 - Model Related Data with a Structure

**Core idea:** Dynamic memory lets a program request storage while it runs. The program must check each request, stay within the allocated region, and release storage when its ownership ends.

| [Previous: Name Program Choices with an Enumeration](087-name-program-choices-with-an-enumeration.md) | [All chapters](../README.md) | [Next: Allocate Memory for Runtime Data](089-allocate-memory-for-runtime-data.md) |
| --- | :---: | --- |

## Fixed-size and dynamic storage

An array such as `int scores[20]` has a size chosen in its declaration. Sometimes the number of values is not known until input arrives. Dynamic allocation requests enough storage at runtime.

```c
size_t count = 5;
int *scores = malloc(count * sizeof *scores);
```

This example needs `<stdlib.h>` for `malloc` and `<stddef.h>` for `size_t`. Always check the result before using the memory. Chapter 089 explains allocation in detail.

## Understand object lifetime

Automatic local objects exist for their enclosing block's execution. Static objects exist for the program's lifetime. Allocated storage remains reserved until it is released with `free`.

```c
int *create_number(void)
{
    int *number = malloc(sizeof *number);
    if (number == NULL) {
        return NULL;
    }
    *number = 42;
    return number;
}
```

The returned pointer refers to allocated storage, not a local variable. The caller now has responsibility to use and eventually release it.

## Track ownership explicitly

Ownership answers who must release an allocation. A simple rule is: the function that receives an allocated pointer becomes responsible for calling `free`, or it transfers that responsibility to another documented owner.

```c
int *value = create_number();
if (value != NULL) {
    printf("%d\n", *value);
    free(value);
    value = NULL;
}
```

Setting the pointer to `NULL` after freeing helps prevent accidental reuse through that variable. It does not update other aliases that might point to the same storage.

## Common storage mistakes

- Accessing beyond the requested number of bytes is out of bounds.
- Reading an uninitialized allocation returned by `malloc` uses an indeterminate value.
- Losing the only pointer before freeing creates a memory leak.
- Freeing the same allocation twice or using it after `free` is invalid.
- Returning an address to an ordinary local variable leaves a dangling pointer.

## Physical stack and heap are implementation details

People often describe local storage as the stack and dynamic allocation as the heap. These names are useful mental models for common systems, but C code should rely on object lifetime and allocation rules rather than assuming a specific physical layout.

## Solved review questions

1. **When does dynamically allocated storage remain usable?** From a successful allocation until it is released or the program ends.
2. **What must be checked after `malloc`?** Whether its return value is `NULL` before dereferencing it.
3. **Who should free a dynamically allocated object?** Its documented owner, which may be the allocating function or a caller to whom ownership was transferred.
4. **Does setting one freed pointer to `NULL` clear all aliases?** No. Other pointer variables remain unchanged and must not be used.
5. **Does C require every automatic object to live on a physical stack?** No. Stack is a common implementation model, not a portable guarantee.

## Solved exercises

1. **How many integers fit in an allocation for `count` integers?** `count`, provided the size multiplication is valid and allocation succeeds.
2. **What should happen if an allocation fails?** Do not use the result; report or handle the failure and follow the program's cleanup path.
3. **Why is returning `&local_value` unsafe?** The local object's lifetime ends when the function returns.
4. **What is a memory leak?** Allocated storage that is no longer reachable by the program and therefore cannot be released.

## Solved coding challenge

Write a function that creates a dynamically allocated integer, initializes it, and returns ownership to the caller.

```c
#include <stdlib.h>

int *make_score(int initial_score)
{
    int *score = malloc(sizeof *score);
    if (score == NULL) {
        return NULL;
    }
    *score = initial_score;
    return score;
}
```

The caller checks for `NULL`, uses `*score`, and calls `free(score)` exactly once. The example illustrates ownership transfer: the returned allocation belongs to the caller.

| [Previous: Name Program Choices with an Enumeration](087-name-program-choices-with-an-enumeration.md) | [All chapters](../README.md) | [Next: Allocate Memory for Runtime Data](089-allocate-memory-for-runtime-data.md) |
| --- | :---: | --- |

## References

- [Dynamic memory management](https://en.cppreference.com/w/c/memory)
