# 098 - Use Null Pointers Intentionally

**Course section:** Errors and debugging

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 097 - Debug a C Program Step by Step

**Core idea:** A null pointer is a pointer value that intentionally points to no object. Use it to represent absence or failure, compare it before dereferencing, and distinguish it from a null character or empty string.

| [Previous: Debug a C Program Step by Step](097-debug-a-c-program-step-by-step.md) | [All chapters](../README.md) | [Next: Report and Handle C Errors](099-report-and-handle-c-errors.md) |
| --- | :---: | --- |

## What `NULL` means

`NULL` is a macro for a null pointer constant, available from standard headers such as `<stddef.h>`. A null pointer does not designate a valid object.

```c
#include <stddef.h>

int *current = NULL;
```

The pointer can later receive the address of a compatible integer object. Until then, do not read or write through it.

## Check before dereferencing

Test a pointer for `NULL` before using `*pointer` or `pointer->member` when absence is possible.

```c
void print_value(const int *value)
{
    if (value == NULL) {
        puts("No value supplied");
        return;
    }
    printf("%d\n", *value);
}
```

This function needs `<stdio.h>`. The caller must still ensure a non-null pointer points to a live, correctly typed object.

## Use `NULL` as a failure or absence result

A function returning a pointer can use `NULL` to indicate that no object could be produced.

```c
int *find_score(int *scores, size_t count, int target)
{
    for (size_t i = 0; i < count; i++) {
        if (scores[i] == target) return &scores[i];
    }
    return NULL;
}
```

The returned pointer borrows an element from the input array. It is valid only while that array remains alive and unmoved. The caller must not free it.

## `NULL`, `\0`, and an empty string are different

- `NULL` is used as a pointer value meaning no object is designated.
- `\0` is a character value that terminates a C string.
- `""` is a string literal containing one null terminator and no visible characters.

```c
const char *missing = NULL;
const char *empty = "";
char terminator = '\0';
```

Do not pass a null pointer to a function that expects a valid string unless that function explicitly documents that `NULL` is allowed.

## Null checks do not prove all pointer safety

A pointer may be non-null but still invalid: it may be uninitialized, dangling, misaligned, or point outside an object. A null check only detects one specific condition.

```c
int *item = malloc(sizeof *item);
if (item != NULL) {
    *item = 9;
    free(item);
    item = NULL;
}
```

The program must also respect type, bounds, initialization, and lifetime rules.

## Solved review questions

1. **Can a null pointer be dereferenced?** No; it does not designate an object.
2. **Does `pointer != NULL` prove the pointer is safe?** No. It may still be dangling, uninitialized, or out of bounds.
3. **Is `NULL` the same as `\0`?** No. One is a null pointer constant; the other is a character value.
4. **Is `""` a null pointer?** No. It points to a valid string containing only its terminator.
5. **Should a caller free a pointer into an input array?** No. It borrows that element and must not free it.

## Solved exercises

1. **How should a possibly absent `int *p` be checked?** `if (p == NULL) { /* handle absence */ }` before dereferencing it.
2. **What does a failed `malloc` return?** `NULL`.
3. **Can `strlen(NULL)` be assumed safe?** No. `strlen` expects a valid null-terminated string.
4. **What does an empty string contain?** A string terminator at index zero.

## Solved coding challenge

Write a safe helper that writes a value only when the output pointer is present and returns whether it succeeded.

```c
int store_result(int *output, int value)
{
    if (output == NULL) {
        return 0;
    }
    *output = value;
    return 1;
}
```

The caller can pass a valid integer's address to receive the result. Passing `NULL` reports failure without dereferencing it.

| [Previous: Debug a C Program Step by Step](097-debug-a-c-program-step-by-step.md) | [All chapters](../README.md) | [Next: Report and Handle C Errors](099-report-and-handle-c-errors.md) |
| --- | :---: | --- |

## References

- [Null pointer constant](https://en.cppreference.com/w/c/language/nullptr)
