# 130 - Understand Integer Promotions and Conversions

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 017 - Work with Whole Numbers, 022 - Convert Between C Types, 112 - Choose Fixed-Width Integer Types

**Core idea:** C converts integer operands before many operations. Promotions and signed/unsigned conversions can change a result, so make ranges and conversion points explicit.

| [Previous: Use C Type Qualifiers Correctly](129-use-c-type-qualifiers-correctly.md) | [All chapters](../README.md) | [Next: Avoid Undefined Behavior and Unsequenced Operations](131-avoid-undefined-behavior-and-unsequenced-operations.md) |
| --- | :---: | --- |

## Integer promotions

Types narrower than `int`, such as `char` and often `short`, are usually promoted to `int` or `unsigned int` before arithmetic. This is why small integer expressions do not necessarily stay in the small type.

```c
unsigned char a = 250;
unsigned char b = 10;
int total = a + b; /* operands promote, result is 260 on ordinary implementations */
```

Assigning that result back to a narrow unsigned type converts it to the representable range of that type, using unsigned modulo arithmetic. Avoid relying on narrow intermediates for calculations that may exceed their range.

## Signed and unsigned conversions

When signed and unsigned operands of the same rank are combined, the signed value may be converted to unsigned. A negative number can then compare as a very large unsigned value.

```c
#include <stdio.h>

int main(void)
{
    int temperature = -1;
    size_t index = 2;
    printf("%d\n", temperature < index); /* often prints 0 after conversion */
    return 0;
}
```

Do not compare a negative signed value directly with an unsigned size. Validate the sign first, then convert:

```c
if (signed_index >= 0 && (size_t)signed_index < count) {
    /* index is now known to be in range */
}
```

## Integer division and explicit conversions

Integer division truncates toward zero. Convert an operand before division when a fractional result is intended.

```c
int completed = 5;
int total = 8;
double fraction = (double)completed / total; /* 0.625 */
```

An explicit cast documents a conversion but does not make an out-of-range conversion meaningful. Check bounds before converting a floating-point result to an integer.

## Check arithmetic before it happens

Signed integer overflow is undefined behavior. For a positive addition, one safe approach is to compare against the maximum before adding:

```c
#include <limits.h>
#include <stddef.h>

int add_positive_ints(int left, int right, int *result)
{
    if (result == NULL || left < 0 || right < 0) return 0;
    if (left > INT_MAX - right) return 0;
    *result = left + right;
    return 1;
}
```

This particular helper accepts only nonnegative inputs. A general signed addition helper needs separate checks for positive and negative overflow.

## Solved review questions

1. **Why can `-1 < size_t_value` behave unexpectedly?** The signed operand can convert to an unsigned type, where its value is large.
2. **Does casting a result prevent overflow that already happened?** No. The operation occurs before the cast. Convert an operand or validate the operation first.

## Solved exercises

1. **Make 5 divided by 8 produce a fraction.** Use `double result = (double)5 / 8;`. The result is `0.625`.
2. **Safely test a signed index against an array length.** First test `index >= 0`, then compare `(size_t)index < length`.

## Solved coding challenge: checked nonnegative addition

```c
#include <limits.h>
#include <stddef.h>
#include <stddef.h>

int checked_add_nonnegative(int left, int right, int *sum)
{
    if (sum == NULL || left < 0 || right < 0) return 0;
    if (left > INT_MAX - right) return 0;
    *sum = left + right;
    return 1;
}
```

For `17` and `25`, it returns 1 and stores 42. For `INT_MAX` and 1, it returns 0 without evaluating an overflowing addition. A production API can use an enum result to distinguish invalid input from overflow.

## References

- [Implicit conversions](https://en.cppreference.com/w/c/language/conversion)
