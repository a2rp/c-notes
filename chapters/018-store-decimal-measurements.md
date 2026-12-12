# 018 - Store Decimal Measurements

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 017 - Work with Whole Numbers

**Core idea:** C uses `float`, `double`, and `long double` for floating-point values. These types can represent a wide range of magnitudes, but most decimal fractions are approximations, so precision and rounding must be considered.

| [Previous: Work with Whole Numbers](017-work-with-whole-numbers.md) | [All chapters](../README.md) | [Next: Inspect Type Sizes](019-inspect-type-sizes.md) |
| --- | :---: | ---: |

## Write floating-point values

A decimal constant such as `2.75` has type `double` by default. Add `f` or `F` to make a `float` constant.

```c
double room_width = 4.25;
float battery_level = 82.5f;
long double large_calculation = 12.75L;
```

`float`, `double`, and `long double` have increasing minimum precision requirements, but their exact precision and representation depend on the implementation. A larger type is not always exactly twice as precise.

## Use `double` for typical decimal calculations

`double` is a practical default for many beginner measurement and average examples.

```c
#include <stdio.h>

int main(void)
{
    double distance_km = 12.6;
    double time_hours = 0.5;
    double speed_kmh = distance_km / time_hours;

    printf("Speed: %.2f km/h\n", speed_kmh);
    return 0;
}
```

The result is `25.20 km/h`. `%.2f` requests two digits after the decimal point for display. It does not change the value's internal precision.

## Understand approximation

Binary floating-point cannot exactly represent many decimal fractions. A calculation that looks simple in decimal may be stored as a nearby representable value.

```c
#include <stdio.h>

int main(void)
{
    double value = 0.1 + 0.2;
    printf("To one decimal: %.1f\n", value);
    printf("With more digits: %.17g\n", value);
    return 0;
}
```

The first line displays `0.3`; the second may reveal a nearby binary approximation such as `0.30000000000000004`. The exact printed detail can vary. Avoid comparing computed floating-point values for exact equality when a tolerance-based comparison is more appropriate.

```c
#include <math.h>

int nearly_equal(double left, double right, double tolerance)
{
    return fabs(left - right) <= tolerance;
}
```

Choose a tolerance that makes sense for the scale and rules of the problem. The function requires `<math.h>` and may require linking the math library on some toolchains.

## Format floating-point output

`printf` supports useful conversions for floating-point output:

```c
double ratio = 0.875;
printf("Default style: %f\n", ratio);
printf("Three decimals: %.3f\n", ratio);
printf("Compact style: %g\n", ratio);
printf("Scientific style: %e\n", ratio);
```

`%f` uses fixed-point notation, `%g` chooses a compact general representation, and `%e` uses scientific notation. Precision in a `printf` format controls displayed digits, not the declared type.

## Store values with a wide range

Scientific notation is convenient for very large or very small values:

```c
double distance_meters = 1.496e11;
double tiny_fraction = 2.5e-8;
```

`1.496e11` means `1.496` multiplied by ten to the eleventh power. Floating-point types can represent very large and small magnitudes, but they have finite limits and finite precision.

## Do not use binary floating-point as an automatic money solution

For simple fixed minor-unit practice, an integer count such as cents can avoid binary fraction issues:

```c
int item_price_cents = 199;
int quantity = 3;
int total_cents = item_price_cents * quantity;
```

The result is 597 cents. Real financial software must follow the currency's precision and business rounding rules, check integer range, and handle taxes and rates deliberately.

## Solved review questions

1. **What is the default type of `3.5`?** `double`.
2. **How do you write a `float` constant for 3.5?** `3.5f`.
3. **What does `%.2f` control?** It requests two digits after the decimal point in formatted output.
4. **Does printing two decimal places mean a value is stored to exactly two decimal places?** No. It only controls the display format.
5. **Why can `0.1 + 0.2` display extra digits with high precision?** Binary floating-point represents the decimal fractions as nearby approximations.
6. **Should all currency values be stored as `double`?** No. Choose a representation that follows currency precision and rounding requirements.

## Solved exercises

1. **Declare a height of 1.72 meters.** `double height_m = 1.72;`.
2. **Declare a float constant for a 6.5 reading.** `float reading = 6.5f;`.
3. **Print a ratio with four digits after the decimal.** Use `printf("%.4f\n", ratio);`.
4. **Write 0.000004 in scientific notation.** `4.0e-6`.
5. **Why not compare two computed measurements with `left == right` automatically?** Rounding in floating-point operations can make mathematically equivalent results differ slightly; use an appropriate tolerance if exact equality is not required.

## Solved coding challenge: summarize a travel measurement

Calculate a travel distance and average pace from a speed and duration, then format the values for a readable report.

```c
#include <stdio.h>

int main(void)
{
    double speed_kmh = 18.4;
    double duration_hours = 1.25;
    double distance_km = speed_kmh * duration_hours;
    double pace_minutes_per_km = 60.0 / speed_kmh;

    printf("Distance: %.2f km\n", distance_km);
    printf("Pace: %.2f minutes per km\n", pace_minutes_per_km);
    return 0;
}
```

The distance is 23.00 km and the pace is about 3.26 minutes per kilometer. A production program would also reject a speed of zero before dividing.

| [Previous: Work with Whole Numbers](017-work-with-whole-numbers.md) | [All chapters](../README.md) | [Next: Inspect Type Sizes](019-inspect-type-sizes.md) |
| --- | :---: | ---: |

## References

- [Floating-point types](https://en.cppreference.com/w/c/language/arithmetic_types#Floating-point_types)
