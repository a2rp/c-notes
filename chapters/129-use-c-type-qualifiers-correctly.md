# 129 - Use C Type Qualifiers Correctly

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 061 - Store and Use an Address with a Pointer, 067 - Update Caller Data Through a Pointer

**Core idea:** `const`, `volatile`, and `restrict` add specific rules to a type. They communicate how an object may be accessed, but they do not make unsafe operations safe by themselves.

| [Previous: Share Interfaces with Headers and Linkage](128-share-interfaces-with-headers-and-linkage.md) | [All chapters](../README.md) | [Next: Understand Integer Promotions and Conversions](130-understand-integer-promotions-and-conversions.md) |
| --- | :---: | --- |

## `const`: do not modify through this name

`const` prevents modification through a particular expression or pointer. It is useful for function parameters that should be read only.

```c
int sum_values(const int values[], size_t count)
{
    int total = 0;
    for (size_t i = 0; i < count; i++) total += values[i];
    return total;
}
```

For pointers, read from right to left:

```c
const int *read_only_value; /* may move pointer, cannot modify *pointer */
int *const fixed_address = NULL; /* cannot assign another address to pointer */
const int *const fixed_read_only = NULL; /* neither pointer nor target via it */
```

These declarations do not necessarily make the original object immutable through every alias. Do not cast away `const` and modify an object that was defined as const.

## `volatile`: accesses have observable importance

`volatile` tells the implementation that accesses through the volatile-qualified lvalue are significant and should not be removed as ordinary redundant accesses. It is sometimes used for hardware registers or values changed by special execution environments.

```c
volatile unsigned int *device_status = device_register_address;
unsigned int status = *device_status;
```

`volatile` does not provide thread synchronization, atomicity, or a memory barrier. Use C atomics for communication between threads. Hardware interfaces also require platform-specific rules.

## `restrict`: a pointer access promise

`restrict` is an optimization-related promise about how an object is accessed during a block execution. It is not a runtime check. Violating the promise can make behavior undefined.

```c
void add_arrays(size_t count,
                const float *restrict left,
                const float *restrict right,
                float *restrict result)
{
    for (size_t i = 0; i < count; i++) {
        result[i] = left[i] + right[i];
    }
}
```

Call this only when the accessed ranges obey the non-aliasing contract. If `result` overlaps input data in a way that violates that contract, do not use this interface.

## Solved review questions

1. **Does `const int *p` make the pointer itself constant?** No. It prevents changing the `int` through `p`; `p` can point elsewhere.
2. **Does `volatile` make an increment thread-safe?** No. It does not make the operation atomic or establish synchronization.

## Solved exercises

1. **Declare a read-only string parameter.** Use `void show_name(const char *name);`. The function should not write through `name`.
2. **Explain `int *const p`.** The pointer cannot be reassigned after initialization, but the pointed-to integer may be modified through `p`.

## Solved coding challenge: read-only maximum

```c
#include <stddef.h>

int find_maximum(const int values[], size_t count, int *maximum)
{
    if (values == NULL || maximum == NULL || count == 0) return 0;
    int best = values[0];
    for (size_t i = 1; i < count; i++) {
        if (values[i] > best) best = values[i];
    }
    *maximum = best;
    return 1;
}
```

The input array is read-only through `values`; the result is written through `maximum`. For `{4, 9, 2}`, the function returns 1 and stores 9. Add `<stddef.h>` as shown for `size_t` and `NULL`.

## References

- [Type qualifiers](https://en.cppreference.com/w/c/language/qualifiers)
