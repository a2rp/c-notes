# 111 - Use Bitwise Operators on Integer Bits

**Course section:** C tools and language features

**Prerequisites:** Chapter 024 - Use Arithmetic Operators, Chapter 025 - Update Values with Assignment Operators, Chapter 110 - Understand C Storage Classes

**Core idea:** Bitwise operators work on the individual bits of integer operands. They are useful for compact flags and masks when the value's representation and valid shift range are understood.

| [Previous: Understand C Storage Classes](110-understand-c-storage-classes.md) | [All chapters](../README.md) | [Next: Choose Fixed-Width Integer Types](112-choose-fixed-width-integer-types.md) |
| --- | :---: | --- |

## The bitwise operators

For integer values, C provides AND `&`, OR `|`, exclusive OR `^`, complement `~`, left shift `<<`, and right shift `>>`. These are distinct from logical `&&` and `||`, which produce truth values.

```c
unsigned flags = 0b0101;
unsigned mask = 0b0011;
unsigned common = flags & mask; /* 0001 */
unsigned combined = flags | mask; /* 0111 */
unsigned changed = flags ^ mask; /* 0110 */
```

Binary integer literals such as `0b0101` are supported in C23 and by many compilers as an extension. For strictly portable earlier C, write the same values in hexadecimal, such as `0x05`.

## Set, test, clear, and toggle a flag

Use an unsigned mask for one flag bit. The mask below represents bit 2.

```c
unsigned flags = 0;
unsigned selected = 1u << 2;

flags |= selected;                 /* Set the bit. */
int is_set = (flags & selected) != 0; /* Test the bit. */
flags &= ~selected;                /* Clear the bit. */
flags ^= selected;                 /* Toggle the bit. */
```

Make sure the shift count is less than the width of the promoted left operand. Shifting by a negative count or by the operand width or more is undefined behavior.

## Use masks to store options

Several independent Boolean options can be represented in one unsigned integer.

```c
enum { OPTION_VERBOSE = 1u << 0, OPTION_COLOR = 1u << 1 };
unsigned options = OPTION_VERBOSE;
if ((options & OPTION_VERBOSE) != 0) {
    puts("Verbose output enabled");
}
```

Named masks make code easier to read than unexplained numeric bit positions.

## Understand complement and signed values

`~value` flips every bit in the promoted integer representation, not only the bits you intended to use. Combine it with an explicit mask when you need a bounded result. Prefer unsigned values for bit manipulation because signed shifts have extra rules and can be implementation-defined or undefined depending on the operation and value.

## Solved review questions

1. **What is the difference between `&` and `&&`?** `&` combines integer bits; `&&` combines logical truth values and short-circuits.
2. **How do you test whether a flag bit is set?** Check `(flags & mask) != 0`.
3. **How do you clear a bit represented by `mask`?** `flags &= ~mask`.
4. **What must be true of a shift count?** It must be nonnegative and less than the width of the promoted left operand.
5. **Why prefer unsigned operands for bit masks?** Their bitwise behavior avoids many signed-representation and sign-shift complications.

## Solved exercises

1. **Set bit zero of `flags`.** `flags |= 1u`.
2. **Test whether bit three is set.** `(flags & (1u << 3)) != 0`, provided that bit position exists in the unsigned type.
3. **Toggle bit one.** `flags ^= 1u << 1`.
4. **Why is `1 << 40` unsafe on a common 32-bit `int`?** The shift count is at least the width of the left operand; use a sufficiently wide unsigned type and validate the bit position.

## Solved coding challenge

Implement helpers to set and test one flag in an `unsigned` value, rejecting bit indexes outside its width.

```c
#include <limits.h>

int set_flag(unsigned *flags, unsigned bit)
{
    if (flags == NULL || bit >= sizeof *flags * CHAR_BIT) return 0;
    *flags |= 1u << bit;
    return 1;
}

int flag_is_set(unsigned flags, unsigned bit)
{
    if (bit >= sizeof flags * CHAR_BIT) return 0;
    return (flags & (1u << bit)) != 0;
}
```

Include `<stddef.h>` for `NULL`. The bit index check prevents shifting by the type width or more. This simple API uses `unsigned` as its fixed mask type.

| [Previous: Understand C Storage Classes](110-understand-c-storage-classes.md) | [All chapters](../README.md) | [Next: Choose Fixed-Width Integer Types](112-choose-fixed-width-integer-types.md) |
| --- | :---: | --- |

## References

- [Bitwise operators](https://en.cppreference.com/w/c/language/operator_arithmetic)
