# 017 - Work with Whole Numbers

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 016 - Store One Character at a Time

**Core idea:** C provides several integer types with different minimum ranges. Use signed integers when values may be negative and unsigned integers only when the domain is nonnegative and wraparound behavior is understood.

| [Previous: Store One Character at a Time](016-store-one-character-at-a-time.md) | [All chapters](../README.md) | [Next: Store Decimal Measurements](018-store-decimal-measurements.md) |
| --- | :---: | ---: |

## Declare whole-number values

An integer stores a whole-number value. `int` is a useful default for everyday counts and values that fit its range.

```c
#include <stdio.h>

int main(void)
{
    int floors = 18;
    int temperature_change = -4;
    printf("Floors: %d\n", floors);
    printf("Temperature change: %d degrees\n", temperature_change);
    return 0;
}
```

`%d` is the usual `printf` conversion for an `int`. Use matching conversion specifiers for other integer types and avoid assuming their sizes.

## Signed and unsigned values

Signed integer types can represent negative and positive values. Unsigned integer types represent zero and positive values only.

```c
int balance_change = -25;
unsigned int completed_tasks = 25U;
```

The `U` suffix marks an unsigned integer constant. Unsigned arithmetic is performed modulo one more than the maximum representable value. This means subtracting one from an unsigned zero does not produce `-1`; it wraps to a large unsigned value. Use unsigned types because the domain truly excludes negative values, not merely to get a larger-looking number.

## Integer types and their ranges

C has `short`, `int`, `long`, and `long long` integer types, each optionally `signed` or `unsigned`. The standard guarantees minimum ranges, but the exact widths depend on the implementation. The types are ordered by minimum range, not by a universal byte count.

```c
short small_count = 120;
int room_number = 204;
long population_estimate = 1200000L;
long long distance_millimeters = 9000000000LL;
```

These sample values fit on common implementations, but code with strict range needs should verify the limits or use `<stdint.h>` types such as `int64_t` where available.

## Check limits with standard headers

Use `<limits.h>` to inspect integer limits for the current implementation:

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    printf("int range: %d through %d\n", INT_MIN, INT_MAX);
    printf("unsigned int maximum: %u\n", UINT_MAX);
    printf("long long maximum: %lld\n", LLONG_MAX);
    return 0;
}
```

The values shown depend on the implementation. This is more reliable than memorizing a byte count.

## Use fixed-width types when width matters

Include `<stdint.h>` for optional exact-width types. An exact-width type is provided only when the implementation supports that exact width.

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    int32_t protocol_code = 1200;
    printf("Code: %" PRId32 "\n", protocol_code);
    return 0;
}
```

The `PRI...` macros from `<inttypes.h>` provide suitable format fragments for fixed-width integer types. They avoid assuming that a type always corresponds to `%d` or `%ld`.

## Avoid overflowing signed integers

Signed integer overflow is undefined behavior in C. Check a value's range before performing a calculation if the input could be large.

```c
#include <limits.h>

int can_add_positive(int value, int amount)
{
    return amount >= 0 && value <= INT_MAX - amount;
}
```

This small helper checks a nonnegative addition. More complex input validation should also consider negative amounts and the lower bound. Do not rely on overflow wrapping for signed integers.

## Match constants and format strings to the type

Integer literal suffixes help express a constant's intended type: `U` for unsigned, `L` for long, and `LL` for long long. When using `printf`, the argument type and conversion must match after the default argument promotions.

```c
unsigned int visitors = 250U;
long long bytes_sent = 5000000LL;
printf("Visitors: %u\n", visitors);
printf("Bytes: %lld\n", bytes_sent);
```

The `printf` family does not automatically discover the argument type. A mismatch can cause undefined behavior.

## Solved review questions

1. **Can a signed `int` represent negative values?** Yes, within its implementation-defined range.
2. **Can an unsigned integer represent `-1` as a negative value?** No. Converting or calculating with a negative value follows unsigned conversion rules and does not create a negative unsigned value.
3. **Are `int` and `long` guaranteed to have specific byte sizes?** No. The standard defines minimum ranges and ordering relationships; implementations choose exact sizes.
4. **What happens when a signed addition exceeds its representable range?** Signed overflow is undefined behavior.
5. **How can code print a `int32_t` portably?** Use the corresponding `PRId32` macro from `<inttypes.h>` in the format string.

## Solved exercises

1. **Store a temperature change of negative six degrees.** `int change = -6;`.
2. **Store a count of 300 using an unsigned type.** `unsigned int count = 300U;` if that range is sufficient.
3. **Print an `unsigned int count`.** `printf("%u\n", count);`.
4. **Where do you find the current `int` maximum?** Include `<limits.h>` and inspect `INT_MAX`.
5. **Can you assume `long long` is exactly 64 bits?** No. Use an exact-width type when available and verify the target requirements.

## Solved coding challenge: calculate a safe inventory total

Combine two nonnegative `int` stock counts only when the addition will fit.

```c
#include <limits.h>
#include <stdio.h>

int main(void)
{
    int shelf_a = 120;
    int shelf_b = 85;

    if (shelf_a < 0 || shelf_b < 0 || shelf_a > INT_MAX - shelf_b) {
        puts("The inventory total is outside the supported range.");
        return 1;
    }

    int total = shelf_a + shelf_b;
    printf("Total items: %d\n", total);
    return 0;
}
```

For the supplied values, the program prints `Total items: 205`. The range check occurs before the addition, so the program never relies on signed overflow.

| [Previous: Store One Character at a Time](016-store-one-character-at-a-time.md) | [All chapters](../README.md) | [Next: Store Decimal Measurements](018-store-decimal-measurements.md) |
| --- | :---: | ---: |

## References

- [Integer types](https://en.cppreference.com/w/c/language/arithmetic_types#Integer_types)
