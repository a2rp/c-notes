# 112 - Choose Fixed-Width Integer Types

**Course section:** C tools and language features

**Prerequisites:** Chapter 015 - Choose the Right C Data Type, Chapter 111 - Use Bitwise Operators on Integer Bits

**Core idea:** `<stdint.h>` provides integer types with specified widths when the implementation supports them. Choose a type based on required range and portability, and use the matching format macros when printing.

| [Previous: Use Bitwise Operators on Integer Bits](111-use-bitwise-operators-on-integer-bits.md) | [All chapters](../README.md) | [Next: Read Command-Line Arguments](113-read-command-line-arguments.md) |
| --- | :---: | --- |

## Exact-width types are optional

Types such as `int32_t` and `uint32_t` have exactly the named width when the implementation provides them. C implementations are not required to provide every exact-width type, because some hardware may not support that representation efficiently or at all.

```c
#include <stdint.h>

uint32_t packet_length = 1200;
int32_t temperature_offset = -3;
```

Use exact-width types when the external format or protocol requires a specific number of bits. Do not assume `int` is always 32 bits.

## Least and fast types

`int_least32_t` is the smallest supported signed integer type with at least 32 bits. `int_fast32_t` is a type of at least 32 bits selected for speed by the implementation.

```c
int_least32_t stored_count = 500;
int_fast32_t working_total = 0;
```

Use a least type when minimum size matters and a fast type when suitable performance matters. If no external width is required, ordinary `int`, `long`, and `size_t` may be clearer.

## Match constants to fixed-width types

The header provides constant macros such as `INT32_C` and `UINT32_C` for constants intended to work with corresponding types.

```c
int32_t adjustment = INT32_C(-1200);
uint32_t mask = UINT32_C(0x00FF);
```

For masks, use unsigned types. Be careful with values outside the destination type's range; conversion does not make an unrepresentable signed value safe.

## Print with `<inttypes.h>` macros

The exact-width type's compatible underlying type can vary. Use format macros such as `PRId32` and `PRIu32` from `<inttypes.h>` instead of assuming `%d` or `%u` matches.

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

int32_t difference = -17;
printf("difference=%" PRId32 "\n", difference);
```

The adjacent string literals form one format string. The macro includes the conversion specifier appropriate for the implementation.

## Choose types for the problem

- Use `size_t` for object sizes and array indexes.
- Use unsigned fixed-width types for binary fields when a specified width is required.
- Use signed fixed-width types when the external data format specifies signed values.
- Check before converting values between types with different ranges.

## Solved review questions

1. **Must every C implementation provide `int32_t`?** No. Exact-width types are optional.
2. **What does `uint32_t` represent when available?** An unsigned integer type exactly 32 bits wide.
3. **What is the purpose of `int_least32_t`?** It represents at least 32 bits using the smallest suitable supported type.
4. **Why use `PRId32` for printing an `int32_t`?** The underlying type can differ by implementation, and the macro provides a matching format specifier.
5. **Which type is appropriate for an array length?** `size_t`.

## Solved exercises

1. **A file format requires an unsigned 16-bit field. Which type is appropriate when available?** `uint16_t`; also validate that values fit if the implementation lacks it or a conversion is involved.
2. **Why not assume `%d` matches `int32_t`?** The exact-width type may use a different compatible integer type.
3. **What is useful for a signed value of at least 64 bits?** `int_least64_t`, if supplied, or another type whose documented range meets the requirement.
4. **What does `size_t` express?** The type used for sizes and object-related counts.

## Solved coding challenge

Store and print a 32-bit signed measurement using a matching format macro.

```c
#include <inttypes.h>
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    int32_t measurement = INT32_C(-245);
    printf("measurement=%" PRId32 "\n", measurement);
    return 0;
}
```

This program requires an implementation that provides `int32_t`. If the type is unavailable, choose another type and serialization strategy based on the actual range required.

| [Previous: Use Bitwise Operators on Integer Bits](111-use-bitwise-operators-on-integer-bits.md) | [All chapters](../README.md) | [Next: Read Command-Line Arguments](113-read-command-line-arguments.md) |
| --- | :---: | --- |

## References

- [<stdint.h> fixed-width types](https://en.cppreference.com/w/c/types/integer)
