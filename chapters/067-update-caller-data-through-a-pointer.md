# 067 - Update Caller Data Through a Pointer

**Course section:** C functions

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 066 - Pass Information to a Function

**Core idea:** C passes pointer values by value too, but a copied pointer can still point to the caller's object. Dereferencing it lets a function read or update that object.

| [Previous: Pass Information to a Function](066-pass-information-to-a-function.md) | [All chapters](../README.md) | [Next: Keep Data in the Right Scope](068-keep-data-in-the-right-scope.md) |
| --- | :---: | --- |

## Why a pointer parameter is useful

An ordinary parameter is a separate copy. To update a caller's variable, pass its address and accept a pointer parameter.

```c
void set_to_zero(int *number)
{
    if (number != NULL) {
        *number = 0;
    }
}

int score = 85;
set_to_zero(&score);
```

After the call, `score` is zero. The argument `&score` is an address; `number` receives a copy of that address; `*number` accesses the caller's integer.

## Return a value or write through an output pointer

For one result, returning a value is usually the clearest choice. A pointer parameter is useful when a function needs to produce more than one result or update caller-owned data.

```c
void split_minutes(int total, int *hours, int *minutes)
{
    if (hours == NULL || minutes == NULL) {
        return;
    }

    *hours = total / 60;
    *minutes = total % 60;
}
```

Call it with valid output addresses:

```c
int hours;
int minutes;
split_minutes(135, &hours, &minutes);
```

The results are `2` hours and `15` minutes. The null checks prevent dereferencing a null pointer, but callers still must supply pointers to writable, live `int` objects.

## Update two objects with a swap function

```c
void swap_ints(int *first, int *second)
{
    if (first == NULL || second == NULL) {
        return;
    }

    int temporary = *first;
    *first = *second;
    *second = temporary;
}
```

Given `int left = 4; int right = 9;`, `swap_ints(&left, &right);` leaves `left` as `9` and `right` as `4`.

## Pointer is still passed by value

The function does not receive a magical reference parameter. It receives its own pointer variable containing an address value. Dereferencing that address reaches the caller's object.

```c
void change_pointer_copy(int *pointer)
{
    int local = 12;
    pointer = &local;
}
```

Changing `pointer` itself does not change the caller's pointer. Also, `local` stops existing when the function returns, so returning or storing its address would create a dangling pointer.

## Respect `const` when only reading

If a function reads an object but should not modify it, make the pointed-to value `const`:

```c
int larger_value(const int *left, const int *right)
{
    return (*left > *right) ? *left : *right;
}
```

The function promises not to modify the integers through these pointers. Both pointers must still be valid when used.

## Solved review questions

1. **How can a function set a caller's integer to zero?** Accept an `int *` and assign through it, after validating it if null is allowed.
2. **Why does `set_to_zero(&score)` update `score`?** The function dereferences the address of the caller's object.
3. **Are pointer arguments passed by reference in C?** No. The pointer value is copied; the copied pointer can access the pointed-to object.
4. **When is returning a normal value simpler?** When a function produces one result and does not need to mutate caller-owned data.
5. **Why must a function not expose the address of its ordinary local variable?** That object's lifetime ends when the function returns.

## Solved exercises

1. **Write a function that doubles an integer in place.** `void double_in_place(int *value) { if (value != NULL) { *value *= 2; } }`.
2. **What are the results of `split_minutes(61, &h, &m)`?** `h` is `1` and `m` is `1`.
3. **What does `swap_ints(&x, &x)` do with the shown implementation?** It leaves the object unchanged; both pointers refer to the same integer and the temporary restores the same value.
4. **How can a function indicate output should only be read?** Use a pointer to a const-qualified type, such as `const int *value`.

## Solved coding challenge

Write a function that calculates a rectangle's area and perimeter through output parameters.

```c
#include <stddef.h>

void rectangle_metrics(double width, double height,
                       double *area, double *perimeter)
{
    if (area == NULL || perimeter == NULL) {
        return;
    }
    *area = width * height;
    *perimeter = 2.0 * (width + height);
}
```

For `rectangle_metrics(3.0, 5.0, &area, &perimeter)`, the outputs become `15.0` and `16.0`. The caller must provide two valid output objects. In a production function, invalid dimensions could also be rejected or reported through a status return value.

| [Previous: Pass Information to a Function](066-pass-information-to-a-function.md) | [All chapters](../README.md) | [Next: Keep Data in the Right Scope](068-keep-data-in-the-right-scope.md) |
| --- | :---: | --- |

## References

- [Pointer parameters](https://en.cppreference.com/w/c/language/pointer)
