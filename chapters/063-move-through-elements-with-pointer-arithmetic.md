# 063 - Move Through Elements with Pointer Arithmetic

**Course section:** C memory and pointers

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 062 - Connect Pointers to Array Elements

**Core idea:** Pointer arithmetic advances by elements of the pointed-to type, not by individual bytes. Such arithmetic is valid only within one array object or to its one-past position, and the one-past pointer must never be dereferenced.

| [Previous: Connect Pointers to Array Elements](062-connect-pointers-to-array-elements.md) | [All chapters](../README.md) | [Next: Point to a Pointer](064-point-to-a-pointer.md) |
| --- | :---: | ---: |

## Add an offset to a pointer

```c
int values[] = {10, 20, 30, 40};
int *first = values;
int *third = first + 2;
```

`third` points to `values[2]`, which contains 30. The offset is counted in `int` elements, not bytes.

## Dereference an offset pointer

```c
int second_value = *(values + 1);
```

This accesses the same element as `values[1]`. Array indexing is usually easier to read, but understanding the relationship helps when working with pointer-based functions.

## Advance a pointer through an array

```c
#include <stdio.h>

int main(void)
{
    int values[] = {5, 10, 15};
    int *current = values;
    int *end = values + 3;

    while (current < end) {
        printf("%d\n", *current);
        current++;
    }
    return 0;
}
```

`current++` advances to the next `int`, not the next byte. `end` points one past the last element and is used only for comparison.

## Subtract pointers into the same array

Subtracting two pointers into the same array, or one past it, gives the number of elements between them. The result type is `ptrdiff_t` from `<stddef.h>`.

```c
#include <stddef.h>
#include <stdio.h>

int values[] = {2, 4, 6, 8, 10};
int *begin = values;
int *finish = values + 5;
ptrdiff_t count = finish - begin;
printf("Elements: %td\n", count);
```

The result is 5. `%td` is the `printf` conversion for `ptrdiff_t`.

## Stay within one array

Pointer addition and subtraction are constrained. A pointer may refer to an element or one past the final element of the same array. Forming a pointer before the first element or beyond one past the end is undefined behavior. Dereferencing a one-past pointer is also undefined behavior.

Subtracting pointers that do not refer into the same array object is undefined behavior. Compare unrelated pointers with caution; relational pointer comparisons are not a general way to order arbitrary objects.

## Pointer arithmetic is not byte arithmetic

For an `int *p`, `p + 1` advances by one `int`. For a `char *p`, `p + 1` advances by one `char`, which is one C byte. To inspect object representation as bytes, use an `unsigned char *` and stay within the object's representation size.

## Solved review questions

1. **What does `pointer + 1` mean for an `int *`?** A pointer to the next `int` element.
2. **How should the one-past pointer be used?** It may be compared or used as an end marker, but never dereferenced.
3. **What type results from subtracting pointers into one array?** `ptrdiff_t`.
4. **May you subtract pointers into two unrelated arrays?** No. That operation is undefined behavior.
5. **Does pointer increment always move one byte?** No. It moves by the size of the pointed-to type.

## Solved exercises

1. **Point to the fourth element of `int data[6]` using a base pointer.** `int *fourth = data + 3;`.
2. **How many elements separate `data` and `data + 6`?** Six, if `data` is an array with at least six elements.
3. **Can `*(data + 6)` be read from a six-element array?** No. `data + 6` is one past the end and cannot be dereferenced.
4. **What does `char *next = text + 1` advance past?** One `char`, which is one C byte.
5. **How do you print a `ptrdiff_t` with `printf`?** Use `%td`.

## Solved coding challenge: sum values with a pointer walk

Sum the elements of an integer array by advancing a pointer from its first element to one past its end.

```c
#include <stdio.h>

int main(void)
{
    int readings[] = {7, 11, 13, 19};
    int *current = readings;
    int *end = readings + sizeof readings / sizeof readings[0];
    int total = 0;

    while (current < end) {
        total += *current;
        current++;
    }

    printf("Total: %d\n", total);
    return 0;
}
```

The total is 50. The loop compares against the one-past pointer and dereferences only pointers to actual array elements.

| [Previous: Connect Pointers to Array Elements](062-connect-pointers-to-array-elements.md) | [All chapters](../README.md) | [Next: Point to a Pointer](064-point-to-a-pointer.md) |
| --- | :---: | ---: |

## References

- [Pointer arithmetic](https://en.cppreference.com/w/c/language/operator_arithmetic)
