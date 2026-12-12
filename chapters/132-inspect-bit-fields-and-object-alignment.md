# 132 - Inspect Bit-fields and Object Alignment

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 079 - Model Related Data with a Structure, 086 - Understand Structure Memory Padding

**Core idea:** Bit-fields can express small integer fields inside a structure, while alignment controls where objects may be stored. Their exact layout is implementation-defined, so do not treat a structure's memory bytes as a portable file format.

| [Previous: Avoid Undefined Behavior and Unsequenced Operations](131-avoid-undefined-behavior-and-unsequenced-operations.md) | [All chapters](../README.md) | [Next: Accept a Variable Number of Arguments](133-accept-a-variable-number-of-arguments.md) |
| --- | :---: | --- |

## Declare and use bit-fields

A bit-field has an integer type and a nonnegative width. Its width limits the number of bits available for the field.

```c
struct Permissions {
    unsigned int read : 1;
    unsigned int write : 1;
    unsigned int execute : 1;
};

struct Permissions user = { .read = 1, .write = 0, .execute = 1 };
```

The example expresses three small flags. Use named bit-fields to communicate the intended logical fields, but do not assume the compiler will pack them in a particular byte order or into exactly one byte. The order of allocation within a storage unit and whether fields can straddle units are implementation-defined.

Bit-fields are not addressable. You cannot use `&user.read`, and `offsetof` cannot be applied to a bit-field. If you need a portable binary representation, define masks and shifts for an explicit integer encoding instead.

## Alignment and padding

Object types may have alignment requirements. A structure can contain padding between members or at the end so that each member is properly aligned.

```c
#include <stddef.h>
#include <stdio.h>

struct Sample {
    char marker;
    double measurement;
};

int main(void)
{
    printf("size=%zu alignment=%zu offset=%zu\n",
           sizeof(struct Sample),
           _Alignof(struct Sample),
           offsetof(struct Sample, measurement));
    return 0;
}
```

`_Alignof` is available in C11 and later. The printed values depend on the implementation. Use `sizeof` to allocate enough storage for an object on the current implementation, not to define a network format.

## Solved review questions

1. **Can you take the address of a bit-field?** No. A bit-field is not an independently addressable object.
2. **Does `sizeof(struct Sample)` give a portable file record size?** No. Padding and alignment may differ across implementations.

## Solved exercises

1. **Represent three state flags.** Use three `unsigned int` bit-fields of width 1, then assign 0 or 1 to each. Treat this as in-memory state, not an external byte encoding.
2. **Find the offset of an ordinary member.** Include `<stddef.h>` and use `offsetof(struct Sample, measurement)`. The result describes this implementation's layout.

## Solved coding challenge: bounded 2-bit priority

```c
struct TaskFlags {
    unsigned int enabled : 1;
    unsigned int priority : 2;
};

int set_priority(struct TaskFlags *task, unsigned int priority)
{
    if (task == NULL || priority > 3) return 0;
    task->priority = priority;
    return 1;
}
```

Include `<stddef.h>` for `NULL`. A 2-bit unsigned field can represent 0 through 3. The function validates the input before assigning it; it does not promise a specific memory layout for `TaskFlags`.

## References

- [Bit-field declarations](https://en.cppreference.com/w/c/language/bit_field)
