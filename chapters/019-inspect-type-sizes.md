# 019 - Inspect Type Sizes

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 017 - Work with Whole Numbers

**Core idea:** The `sizeof` operator reports the size of an object or type in C bytes on the current implementation. Use `sizeof` when a program needs an actual size, and never assume a byte or type has a universal width unless the language guarantees it.

| [Previous: Store Decimal Measurements](018-store-decimal-measurements.md) | [All chapters](../README.md) | [Next: Match Types to Real Values](020-match-types-to-real-values.md) |
| --- | :---: | ---: |

## Ask for the size of a type

`sizeof` is an operator. The result has the unsigned integer type `size_t`, declared by standard headers such as `<stdio.h>` or `<stddef.h>`. Print it with `%zu`.

```c
#include <stdio.h>

int main(void)
{
    printf("char: %zu C byte(s)\n", sizeof(char));
    printf("int: %zu C byte(s)\n", sizeof(int));
    printf("float: %zu C byte(s)\n", sizeof(float));
    printf("double: %zu C byte(s)\n", sizeof(double));
    return 0;
}
```

The printed sizes describe the compiler and platform that built this program. Results may differ on another implementation.

## Ask for the size of an object

The operator can use either a type name in parentheses or an expression:

```c
int score = 90;
size_t type_size = sizeof(int);
size_t object_size = sizeof score;
```

For most ordinary objects, `sizeof score` gives the size of the object's type. Parentheses are required around a type name, as in `sizeof(int)`, and optional around an expression, as in `sizeof score`.

## Count elements in an array

For an actual array in the same scope, divide the array's total size by one element's size:

```c
#include <stdio.h>

int main(void)
{
    int scores[] = {84, 91, 77, 96};
    size_t count = sizeof scores / sizeof scores[0];

    printf("Score count: %zu\n", count);
    return 0;
}
```

The result is 4. This technique works while `scores` is still an array. When an array is passed to a function, it is adjusted to a pointer parameter, so `sizeof parameter` gives the pointer size instead of the original array size. Pass the element count separately to such a function.

## A C byte is not necessarily eight bits

In C, `sizeof` counts bytes as defined by the implementation. A C byte is the size of a `char` and is at least eight bits, but it is not required to be exactly eight bits. Use `<limits.h>` and `CHAR_BIT` to inspect the number of bits in one byte on the current implementation.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("Bits per C byte: %d\n", CHAR_BIT);
    return 0;
}
```

For a protocol or file format defined in eight-bit octets, handle that requirement explicitly. Do not equate `sizeof(object)` directly with a count of network bits.

## Check array storage carefully

The following example reports both the element count and total storage for an array of `double`:

```c
#include <stdio.h>

int main(void)
{
    double measurements[] = {1.2, 2.4, 3.6};
    size_t element_count = sizeof measurements / sizeof measurements[0];
    size_t total_bytes = sizeof measurements;

    printf("Elements: %zu\n", element_count);
    printf("Storage: %zu C byte(s)\n", total_bytes);
    return 0;
}
```

The size in bytes depends on the implementation. The element count remains 3 because it comes from the array initializer and division by the element size.

## Do not use `sizeof` as a value range check

Knowing a type's size does not by itself tell you its range on every system. Use `<limits.h>` for integer limits and `<float.h>` for floating-point characteristics.

```c
#include <float.h>
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("int max: %d\n", INT_MAX);
    printf("double decimal digits: %d\n", DBL_DIG);
    return 0;
}
```

The values are properties of the implementation. Check the appropriate limits instead of inferring them from bytes.

## Solved review questions

1. **What does `sizeof(char)` return?** It is always `1`, because a C byte is defined as the size of a `char`.
2. **What does the number from `sizeof` count?** C bytes, not necessarily eight-bit units.
3. **How do you print a `size_t` value with `printf`?** Use `%zu`.
4. **How do you count elements in a local array?** Divide `sizeof array` by `sizeof array[0]`.
5. **Why does that array-count expression fail inside a function receiving a pointer parameter?** The parameter is a pointer, so its `sizeof` reports pointer size rather than the caller's array size.
6. **Does `sizeof(int)` tell you the maximum value of an `int`?** No. Use `INT_MAX` from `<limits.h>`.

## Solved exercises

1. **Print the size of `long long`.** `printf("%zu\n", sizeof(long long));`.
2. **Count elements in `int values[] = {2, 4, 6};`.** `sizeof values / sizeof values[0]` evaluates to 3.
3. **Name the macro for bits per C byte.** `CHAR_BIT` from `<limits.h>`.
4. **How should a function know the number of array elements passed to it?** Receive the element count as a separate parameter.
5. **Which header supplies floating-point limits such as `DBL_MAX`?** `<float.h>`.

## Solved coding challenge: report array dimensions

Create a small report that prints the count and storage size of a local integer array.

```c
#include <stdio.h>

int main(void)
{
    int temperatures[] = {18, 20, 19, 23, 21};
    size_t count = sizeof temperatures / sizeof temperatures[0];
    size_t bytes = sizeof temperatures;

    printf("Readings: %zu\n", count);
    printf("Array storage: %zu C byte(s)\n", bytes);
    return 0;
}
```

The first output is `Readings: 5`. The second output is the implementation's storage size for five `int` objects. The program does not assume how large each `int` is.

| [Previous: Store Decimal Measurements](018-store-decimal-measurements.md) | [All chapters](../README.md) | [Next: Match Types to Real Values](020-match-types-to-real-values.md) |
| --- | :---: | ---: |

## References

- [sizeof operator](https://en.cppreference.com/w/c/language/sizeof)
