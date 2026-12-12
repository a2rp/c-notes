# 075 - Build Callbacks with Function Pointers

**Course section:** C functions

**Prerequisites:** Chapter 067 - Update Caller Data Through a Pointer, Chapter 074 - Pass Functions with Function Pointers

**Core idea:** A callback is a function a program passes to another function so that it can be called later at a chosen point in that process.

| [Previous: Pass Functions with Function Pointers](074-pass-functions-with-function-pointers.md) | [All chapters](../README.md) | [Next: Open and Close Files Safely](076-open-and-close-files-safely.md) |
| --- | :---: | --- |

## A callback lets a caller choose behavior

The receiving function controls when each callback call happens. The caller supplies what to do.

```c
typedef void (*ValueCallback)(int value);

void visit_values(const int values[], size_t count, ValueCallback callback)
{
    if (values == NULL || callback == NULL) {
        return;
    }

    for (size_t index = 0; index < count; ++index) {
        callback(values[index]);
    }
}
```

Add `#include <stddef.h>` for `size_t` and `NULL`. `visit_values` chooses the timing and order of calls; it delegates the action for each number to the callback.

## Supply a callback function

```c
#include <stdio.h>

void print_value(int value)
{
    printf("Value: %d\n", value);
}
```

Use it with an array:

```c
int readings[] = {12, 18, 15};
visit_values(readings, 3, print_value);
```

The callback prints one line for each array element. Its signature must match `ValueCallback`.

## Carry callback state with a context pointer

A callback often needs state, such as a running total. C has no automatic closure that captures local variables, so a common pattern is to pass a `void *` context pointer.

```c
typedef void (*ValueAction)(int value, void *context);

void visit_with_context(const int values[], size_t count,
                        ValueAction action, void *context)
{
    if (values == NULL || action == NULL) {
        return;
    }

    for (size_t index = 0; index < count; ++index) {
        action(values[index], context);
    }
}
```

The callback and the caller must agree on what type of object `context` points to. The context object must remain alive for every callback call.

```c
void add_to_total(int value, void *context)
{
    int *total = context;
    *total += value;
}

int values[] = {3, 4, 5};
int total = 0;
visit_with_context(values, 3, add_to_total, &total);
```

After the call, `total` is `12`. In a robust API, document the context type and whether a null context is accepted.

## Callback contracts should be clear

Document when the callback runs, what its arguments mean, whether it can modify data, and what happens if it is null. This example silently returns for a null callback; another interface could report failure. If callbacks may change the visited collection, specify whether that is allowed because it can invalidate traversal assumptions.

## Callbacks appear in C library APIs

Standard functions such as `qsort` accept a comparison function pointer. The library controls the sorting process and calls the supplied comparator to compare elements. Comparator requirements are strict: it must return negative, zero, or positive consistently, and it must not violate ordering rules. Learn the exact function contract before passing a callback to a library API.

## Solved review questions

1. **What is a callback?** A function supplied to another function so that the receiving function can call it later.
2. **Who decides when the callback runs?** The function that received the callback controls when it calls it.
3. **What must be true of a callback's type?** Its signature must be compatible with the function pointer type expected by the receiver.
4. **How can C callbacks receive caller-owned state?** Pass a context pointer such as `void *`, with a documented type and lifetime.
5. **How long must a context object remain alive?** At least until the receiver has finished all callback invocations that use it.

## Solved exercises

1. **What total does the context example produce?** `12`.
2. **Can `print_value` be passed as `ValueCallback`?** Yes. It accepts one `int` and returns `void`, matching the callback type.
3. **What happens if an array has three elements and a valid callback?** The visitor calls the callback three times in index order.
4. **Why document the context type?** The callback converts the generic `void *` back to a specific pointer type and must interpret it correctly.

## Solved coding challenge

Create a callback-based visitor that counts even values. Pass the counter through a context pointer.

```c
#include <stddef.h>

typedef void (*IntegerAction)(int value, void *context);

void visit_integers(const int values[], size_t count,
                    IntegerAction action, void *context)
{
    if (values == NULL || action == NULL) {
        return;
    }
    for (size_t index = 0; index < count; ++index) {
        action(values[index], context);
    }
}

void count_even(int value, void *context)
{
    size_t *count = context;
    if (value % 2 == 0) {
        ++*count;
    }
}
```

For `{2, 7, 8, 9, 10}`, start a `size_t even_count` at zero and call `visit_integers(values, 5, count_even, &even_count)`. The solved count is `3`. The caller keeps the counter alive until traversal completes.

| [Previous: Pass Functions with Function Pointers](074-pass-functions-with-function-pointers.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## References

- [Function pointers](https://en.cppreference.com/w/c/language/pointer)
