# 022 - Convert Between C Types

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 017 - Work with Whole Numbers, Chapter 018 - Store Decimal Measurements

**Core idea:** C converts values automatically in many expressions, but an explicit cast can request a conversion. Conversions may lose a fractional part, change a value's range, or affect signedness, so understand the result before relying on it.

| [Previous: Explore Additional C Types](021-explore-additional-c-types.md) | [All chapters](../README.md) | [Next: Keep Program Values Constant](023-keep-program-values-constant.md) |
| --- | :---: | ---: |

## Convert explicitly with a cast

A cast has the form `(type) expression`:

```c
double measurement = 8.9;
int whole_part = (int)measurement;
```

For a finite value within the `int` range, converting a floating-point value to an integer discards the fractional part toward zero. Here `whole_part` becomes 8. It does not round to the nearest integer.

```c
double negative_measurement = -8.9;
int negative_whole_part = (int)negative_measurement;
```

The result is -8, not -9. Converting a floating-point value outside the range of the destination integer type does not provide a portable result; check the value before converting.

## Avoid integer division when you need a fraction

When both operands are integers, division produces an integer quotient.

```c
int total_points = 7;
int players = 2;
double average_wrong = total_points / players;
double average_right = (double)total_points / players;
```

`average_wrong` becomes 3.0 because `7 / 2` is evaluated as integer division before assignment. `average_right` becomes 3.5 because casting one operand makes the division floating-point.

## Convert deliberately for output and calculations

An assignment can convert one arithmetic type to another, but an explicit cast can make the intent visible:

```c
int completed = 3;
int total = 8;
double fraction = (double)completed / total;
```

The result is 0.375. A cast is not a substitute for validating ranges or choosing a suitable type.

## Understand implicit conversions

C applies conversions in expressions. For example, a `char` and a `short` are usually promoted to `int` before arithmetic. When an integer and a floating-point operand are combined, the integer is converted to floating point for that operation.

```c
int count = 4;
double unit_weight = 1.25;
double total_weight = count * unit_weight;
```

`count` is converted for the multiplication, and the result is `5.0`. The original `count` variable remains an integer.

## Narrowing can lose information

Converting a wider integer to a narrower integer type can produce an implementation-defined result or an implementation-defined signal if the value cannot be represented. Converting to an unsigned integer follows modulo rules. Avoid depending on a result that does not fit.

```c
long large_value = 100000L;
/* Do not assume this value fits every implementation's short type. */
```

Before narrowing, compare against the destination type's limits using `<limits.h>` or choose a type whose range is sufficient.

## Signed and unsigned arithmetic need care

When signed and unsigned integers are mixed, the usual arithmetic conversions may convert the signed operand to unsigned. A negative value can then become a large positive value for the calculation.

```c
int signed_count = -1;
unsigned int capacity = 10U;
/* Comparing these directly can convert -1 to an unsigned value. */
```

Validate that a signed input is nonnegative before converting it to an unsigned count. Compiler warnings often help identify accidental mixing.

## Use `printf` conversions that match the argument type

A cast can also make the intended output type explicit:

```c
double rate = 6.75;
printf("Whole part: %d\n", (int)rate);
printf("Full value: %.2f\n", rate);
```

Do not pass an `int` to `%f` or a `double` to `%d`. The format string must match the argument after default promotions. Mismatched conversions can cause undefined behavior.

## Convert text with checked functions

Do not use a cast to convert text into a number. A cast changes a value that already has a numeric type; it does not parse digits in a character array. Later input topics will cover validated parsing functions such as `strtol`.

## Solved review questions

1. **What does `(int)8.9` produce?** 8, because the fractional part is discarded toward zero.
2. **Why does `7 / 2` assigned to a `double` still produce 3.0?** The integer division happens before assignment.
3. **How do you make `7 / 2` produce 3.5?** Convert at least one operand to floating point before division, such as `(double)7 / 2`.
4. **Does a cast validate that a value fits the destination type?** No. The program must check the range when the conversion could lose information or be invalid.
5. **What can happen when a negative signed value is mixed with an unsigned value?** The negative value can be converted to a large unsigned value in the expression.

## Solved exercises

1. **Convert `double price = 4.75` to an integer by truncation.** `int whole = (int)price;`, giving 4.
2. **Compute 5 divided by 2 as a fraction.** `double result = (double)5 / 2;`, giving 2.5.
3. **Does `(int)-3.9` round down to -4?** No. It discards the fractional part toward zero and produces -3.
4. **A `long` value may exceed `short` range. What should you do before converting?** Check the value against the destination limits or keep a wider type.
5. **Does `(int)"42"` parse the text?** No. A cast is not a text parser.

## Solved coding challenge: calculate a percentage correctly

Compute a completion percentage without accidentally performing integer division.

```c
#include <stdio.h>

int main(void)
{
    int tasks_done = 7;
    int tasks_total = 12;

    if (tasks_total <= 0 || tasks_done < 0 || tasks_done > tasks_total) {
        puts("Invalid task counts.");
        return 1;
    }

    double percentage = (double)tasks_done * 100.0 / tasks_total;
    printf("Completion: %.1f%%\n", percentage);
    return 0;
}
```

The output is `Completion: 58.3%`. Casting before the division preserves the fractional result, and the input checks prevent division by zero and impossible counts.

| [Previous: Explore Additional C Types](021-explore-additional-c-types.md) | [All chapters](../README.md) | [Next: Keep Program Values Constant](023-keep-program-values-constant.md) |
| --- | :---: | ---: |

## References

- [Explicit type conversion](https://en.cppreference.com/w/c/language/cast)
