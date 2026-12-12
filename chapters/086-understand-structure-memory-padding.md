# 086 - Understand Structure Memory Padding

**Course section:** C structures and related types

**Prerequisites:** Chapter 019 - Inspect Type Sizes, Chapter 079 - Model Related Data with a Structure

**Core idea:** A structure may contain padding bytes between members or after its final member so each object can meet the implementation's alignment requirements.

| [Previous: Give Types a Clear Alias with `typedef`](085-give-types-a-clear-alias-with-typedef.md) | [All chapters](../README.md) | [Next: Name Program Choices with an Enumeration](087-name-program-choices-with-an-enumeration.md) |
| --- | :---: | --- |

## Members have size and alignment requirements

An object type has a size and an alignment requirement. A structure implementation places members in declaration order, but may insert padding so each member is correctly aligned.

```c
struct Sample {
    char marker;
    int count;
    char status;
};
```

On many systems, `int` has stricter alignment than `char`. The compiler may leave unused bytes between `marker` and `count`, and may add trailing padding so arrays of `struct Sample` keep each element aligned. Exact size and offsets depend on the implementation and its ABI.

## Inspect sizes without assuming exact values

Use `sizeof` to inspect the complete structure size and `offsetof` to inspect a member's byte offset:

```c
#include <stddef.h>
#include <stdio.h>

struct Sample {
    char marker;
    int count;
    char status;
};

int main(void)
{
    printf("Structure size: %zu\n", sizeof(struct Sample));
    printf("count offset: %zu\n", offsetof(struct Sample, count));
    return 0;
}
```

`offsetof` is defined in `<stddef.h>`. The output is valid for that compiler, target, and build configuration. It is not a universal fixed layout for all C programs.

## Member order can affect padding

Grouping members with stricter alignment before smaller-alignment members can reduce padding on some implementations:

```c
struct MixedOrder {
    char flag;
    double measurement;
    int count;
};

struct GroupedOrder {
    double measurement;
    int count;
    char flag;
};
```

The compiler still follows its alignment rules, and exact sizes remain implementation-dependent. Reorder only when it keeps the program clear and does not break an external layout contract. Never write code that assumes the two sizes or offsets have a particular relationship.

## Padding bytes are not meaningful member values

Padding is not an extra named field. Its byte values are not a reliable part of the structure's logical data. This is one reason whole-structure byte comparisons are unsafe:

```c
/* Avoid using memcmp(&left, &right, sizeof left) as general equality. */
```

Two structures can have equal member values but different padding bytes. Compare the members that define equality instead.

## Do not use raw structure memory as a portable file format

Writing `sizeof(struct Sample)` bytes directly can expose padding and depends on member sizes, byte order, alignment, and compiler ABI. A file made this way may not be readable by a different build or platform. For a portable format, encode each field explicitly with a documented representation and handle errors.

## Padding also affects unions and arrays

A union must be large and aligned enough for its members. A structure's trailing padding helps ensure every element in an array begins at a valid alignment. Thus `sizeof(struct Sample)` may be greater than the sum of the member sizes.

```c
struct Sample samples[4];
```

The address difference between consecutive elements is `sizeof(struct Sample)`, including any trailing padding.

## Solved review questions

1. **Why can a structure be larger than the sum of member sizes?** The implementation may add padding to satisfy alignment.
2. **Which header declares `offsetof`?** `<stddef.h>`.
3. **Are member offsets guaranteed to be the same on every machine?** No. They depend on implementation and ABI requirements.
4. **Why is `memcmp` not a safe general structure equality check?** Padding bytes may differ even when all logical members are equal.
5. **Why avoid saving a structure's raw bytes as a portable file format?** The byte layout can depend on padding, alignment, byte order, and type representation.

## Solved exercises

1. **If a structure has three `int` members, is its size guaranteed to equal three times `sizeof(int)`?** Not as a general cross-implementation guarantee. Implementations may have structure alignment and padding requirements.
2. **Does `offsetof(struct Sample, count)` count from the end of `marker`?** No. It counts bytes from the beginning of the structure object to the member.
3. **What is the distance in bytes between two adjacent elements of a structure array?** `sizeof` that structure type.
4. **Can code depend on `struct GroupedOrder` always being smaller than `struct MixedOrder`?** No. That is not guaranteed by the C language across implementations.

## Solved coding challenge

Write a diagnostic program that reports the size and member offsets for a record, without expecting particular numeric results.

```c
#include <stddef.h>
#include <stdio.h>

struct DeviceRecord {
    char active;
    double voltage;
    unsigned int sample_count;
};

int main(void)
{
    printf("DeviceRecord size: %zu\n", sizeof(struct DeviceRecord));
    printf("active offset: %zu\n",
           offsetof(struct DeviceRecord, active));
    printf("voltage offset: %zu\n",
           offsetof(struct DeviceRecord, voltage));
    printf("sample_count offset: %zu\n",
           offsetof(struct DeviceRecord, sample_count));
    return 0;
}
```

The program prints the layout chosen by the local implementation. A different platform may print different values, and both can be correct. The output helps inspect a build, but should not be used as a portable format specification.

| [Previous: Give Types a Clear Alias with `typedef`](085-give-types-a-clear-alias-with-typedef.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## References

- [Object representation](https://en.cppreference.com/w/c/language/object)
