# 071 - Calculate with Standard Math Functions

**Course section:** C functions

**Prerequisites:** Chapter 018 - Store Decimal Measurements, Chapter 065 - Give a Task a Reusable Function

**Core idea:** The standard library's `math.h` provides common mathematical functions. Choose a function whose input domain and result type fit the calculation.

| [Previous: Solve Function Design Challenges](070-solve-function-design-challenges.md) | [All chapters](../README.md) | [Next: Give Small Functions an Inline Hint](072-give-small-functions-an-inline-hint.md) |
| --- | :---: | --- |

## Include the math header

Declare the standard math functions by including `<math.h>`:

```c
#include <math.h>
#include <stdio.h>

int main(void)
{
    double diagonal = sqrt(3.0 * 3.0 + 4.0 * 4.0);
    printf("Diagonal: %.1f\n", diagonal);
    return 0;
}
```

The result is `5.0`. Depending on the compiler and platform, a command-line build may require linking the math library, for example `cc main.c -lm`. Follow the toolchain's instructions when it reports unresolved math symbols.

## Calculate powers and roots

`pow(base, exponent)` calculates a power and `sqrt(value)` calculates a square root for nonnegative real values.

```c
double area = 4.0 * 4.0;
double cube = pow(3.0, 3.0);
double root = sqrt(81.0);
```

The values are `16.0`, `27.0`, and `9.0`. For a simple integer square such as `number * number`, direct multiplication can be clearer than `pow`.

## Round values deliberately

`ceil` rounds toward positive infinity, `floor` toward negative infinity, `round` to the nearest integer with halfway cases away from zero, and `fabs` gives a floating-point absolute value.

```c
double up = ceil(4.2);       /* 5.0 */
double down = floor(4.8);    /* 4.0 */
double nearest = round(4.5); /* 5.0 */
double distance = fabs(-2.75); /* 2.75 */
```

These return floating-point values. If an integer is required, check its range before converting.

## Check domains and errors

Mathematical functions may have restricted domains. A square root of a negative real value does not produce a real result. Floating-point functions can report exceptional conditions using values such as NaN or infinity and may set floating-point error indicators. Validate expected inputs when the program requires real finite results.

```c
#include <math.h>

double safe_root(double value)
{
    if (value < 0.0) {
        return NAN;
    }
    return sqrt(value);
}
```

`NAN` is provided by `<math.h>`. A production interface may prefer a success status plus an output parameter rather than using a special value.

## Use math in your own function

```c
double circle_area(double radius)
{
    const double pi = 3.141592653589793;
    if (radius < 0.0) {
        return NAN;
    }
    return pi * radius * radius;
}
```

This function rejects negative radii with NaN. If non-finite values must also be rejected, use `isfinite(radius)` from `<math.h>`.

## Solved review questions

1. **Which header declares `sqrt` and `pow`?** `<math.h>`.
2. **What does `floor(-2.3)` return?** `-3.0`, because floor moves toward negative infinity.
3. **What does `ceil(-2.3)` return?** `-2.0`, because ceil moves toward positive infinity.
4. **What does `fabs(-7.5)` return?** `7.5`.
5. **Why might a build need `-lm`?** Some toolchains keep the math library separate and require it to be linked explicitly.

## Solved exercises

1. **Calculate the hypotenuse for legs 5 and 12.** `sqrt(5.0 * 5.0 + 12.0 * 12.0)` returns `13.0`.
2. **What do `round(2.5)` and `round(-2.5)` produce?** `3.0` and `-3.0`.
3. **Which function rounds 6.01 down to 6.0?** `floor(6.01)`.
4. **Why validate a value before converting a large floating-point result to an integer?** An out-of-range conversion cannot safely represent the mathematical result in the target integer type.

## Solved coding challenge

Write a function to calculate the distance between two points using the distance formula.

```c
#include <math.h>

double point_distance(double x1, double y1, double x2, double y2)
{
    double dx = x2 - x1;
    double dy = y2 - y1;
    return sqrt(dx * dx + dy * dy);
}
```

For points `(1, 2)` and `(4, 6)`, the function returns `5.0`. The input differences form the legs of a right triangle, and `sqrt` supplies its hypotenuse.

| [Previous: Solve Function Design Challenges](070-solve-function-design-challenges.md) | [All chapters](../README.md) | [Next: Give Small Functions an Inline Hint](072-give-small-functions-an-inline-hint.md) |
| --- | :---: | --- |

## References

- [<math.h> library](https://en.cppreference.com/w/c/numeric/math)
