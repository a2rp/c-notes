# 131 - Avoid Undefined Behavior and Unsequenced Operations

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 022 - Convert Between C Types, 025 - Calculate with Arithmetic Operators, 130 - Understand Integer Promotions and Conversions

**Core idea:** Undefined behavior means the C standard imposes no requirements on what happens. Avoid it by keeping operations in range, respecting object lifetimes and bounds, and writing expressions whose evaluation order is clear.

| [Previous: Understand Integer Promotions and Conversions](130-understand-integer-promotions-and-conversions.md) | [All chapters](../README.md) | [Next: Inspect Bit-fields and Object Alignment](132-inspect-bit-fields-and-object-alignment.md) |
| --- | :---: | --- |

## Sequencing and side effects

An expression can read or change an object. If two unsequenced operations modify the same scalar object, the behavior is undefined.

```c
int value = 4;
int result = value++ + value++; /* undefined behavior */
```

Do not try to predict which increment happens first. Split the operations:

```c
int value = 4;
int first = value;
value++;
int second = value;
value++;
int result = first + second; /* result is 9, value is now 6 */
```

The logical operators `&&` and `||` sequence their left operand before the right and may skip the right operand. The comma operator also sequences its left operand before its right, but commas used to separate function arguments are not the comma operator.

## Common undefined behavior

- Signed integer overflow.
- Reading an uninitialized automatic object.
- Accessing an array outside its bounds.
- Dereferencing a null, dangling, or otherwise invalid pointer.
- Modifying an object through an incompatible pointer type.
- Using a pointer after the object's lifetime has ended.
- Violating a `restrict` access promise.

Undefined behavior can appear to work in one build and fail under another optimization level. A compiler is allowed to optimize under the assumption that a well-defined program does not execute undefined behavior.

## Defined behavior is not always portable behavior

Some implementation-defined behavior is valid but chosen by the compiler or platform, such as whether plain `char` is signed. Unspecified behavior permits one of several valid outcomes without requiring the implementation to document which one it chooses. These differ from undefined behavior, where the standard sets no requirements.

When portability matters, read the specification, use documented limits, and test across supported compilers. A sanitizer can help find certain bugs, but it cannot prove the program has no undefined behavior.

## Solved review questions

1. **What should you expect from `x++ + x++`?** Nothing portable. It modifies `x` twice without a sequencing relationship, so the behavior is undefined.
2. **Does a successful test run prove code is free of undefined behavior?** No. The problem may only appear under another input, compiler, or optimization level.
3. **How does implementation-defined behavior differ from undefined behavior?** Implementation-defined behavior must be documented by the implementation; undefined behavior has no standard requirements.

## Solved exercises

1. **Rewrite `total = i++ + i++;` clearly.** Save the old value, increment, save the next value, increment again, then add the saved values. Starting at 3 gives `3 + 4`, and `i` ends at 5.
2. **Fix a possible out-of-bounds access.** Before `items[index]`, check `index < length`; if the index is signed, first reject negative values.

## Solved coding challenge: checked average

Compute an average without overflowing an integer sum and reject an empty input.

```c
#include <stddef.h>

int average_values(const int values[], size_t count, double *average)
{
    if (values == NULL || average == NULL || count == 0) return 0;
    double total = 0.0;
    for (size_t i = 0; i < count; i++) total += (double)values[i];
    *average = total / (double)count;
    return 1;
}
```

For `{2, 4, 7}`, it returns 1 and stores about `4.333333`. Converting each item before summing avoids signed integer sum overflow for values representable as `double`. The caller still needs to provide a valid array for the stated count.

## References

- [Undefined behavior](https://en.cppreference.com/w/c/language/behavior)
