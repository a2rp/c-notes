# 084 - Share Storage with a Union

**Course section:** C structures and related types

**Prerequisites:** Chapter 079 - Model Related Data with a Structure

**Core idea:** A union gives several members the same starting storage. It can hold a value through one member at a time, so programs need a clear way to track which member is active.

| [Previous: Access a Structure Through a Pointer](083-access-a-structure-through-a-pointer.md) | [All chapters](../README.md) | [Next: Give Types a Clear Alias with `typedef`](085-give-types-a-clear-alias-with-typedef.md) |
| --- | :---: | --- |

## Define a union

```c
union Measurement {
    int whole_number;
    double decimal_number;
    char label[16];
};
```

Each member begins at the same storage location. The union's size is enough for its largest member and may include padding to satisfy alignment.

## Set and read a member

```c
union Measurement reading;
reading.decimal_number = 21.75;
printf("Reading: %.2f\n", reading.decimal_number);
```

Use the member that currently holds the value. Assigning a different member reuses the same storage, so it replaces the previous value representation.

```c
reading.whole_number = 22;
printf("Whole: %d\n", reading.whole_number);
```

After the assignment, `whole_number` is the active member. Do not expect the old decimal value to remain available.

## A union does not record its active member

The union itself has no built-in tag. An enum can record which member the program stored:

```c
enum ValueKind { VALUE_INTEGER, VALUE_DECIMAL };

struct TaggedValue {
    enum ValueKind kind;
    union {
        int integer;
        double decimal;
    } data;
};
```

The structure stores the tag alongside the shared storage. Keep them consistent whenever updating the value.

```c
struct TaggedValue value = {
    .kind = VALUE_DECIMAL,
    .data.decimal = 3.5
};
```

Check the tag before selecting the corresponding member:

```c
if (value.kind == VALUE_DECIMAL) {
    printf("%.1f\n", value.data.decimal);
}
```

This tagged-union pattern is safer and easier to understand than guessing which member was written.

## Compare a union with a structure

A structure stores all its members as separate parts of one object. A union overlays the members on shared storage. Use a structure when fields must exist together. Use a union when a value represents one of several alternatives and the program tracks which one is active.

## Use a named union as a member

```c
struct Packet {
    int type;
    union {
        int count;
        double ratio;
    } body;
};
```

Members are accessed with both selectors, for example `packet.body.count`. The `type` field should say which body member is meaningful.

## Solved review questions

1. **Do union members have separate storage?** No. They share the same storage region.
2. **What happens when a different union member is assigned?** That member's value is stored in the shared region, replacing the previous member's value.
3. **Does a union automatically remember which member was last assigned?** No.
4. **How can a program track the active alternative?** Store a tag, often an `enum`, next to the union.
5. **When is a structure a better fit?** When all fields must hold their values at the same time.

## Solved exercises

1. **Which member should be read after `reading.whole_number = 22;`?** `whole_number`.
2. **If a record has a `kind` tag and a union member, what must an update do?** Set the union value and the tag consistently.
3. **Do all union members contribute separate storage to `sizeof`?** No. The size covers the largest member plus any required padding.
4. **Would a `Person` with always-present `name` and `age` usually be a union?** No. A structure should hold both fields at once.

## Solved coding challenge

Build a tagged value that can hold either an integer count or a decimal ratio, then print it according to its tag.

```c
#include <stdio.h>

enum ValueKind { VALUE_COUNT, VALUE_RATIO };

struct TaggedValue {
    enum ValueKind kind;
    union {
        int count;
        double ratio;
    } data;
};

void print_value(const struct TaggedValue *value)
{
    if (value == NULL) {
        return;
    }
    switch (value->kind) {
        case VALUE_COUNT:
            printf("Count: %d\n", value->data.count);
            break;
        case VALUE_RATIO:
            printf("Ratio: %.2f\n", value->data.ratio);
            break;
    }
}
```

For `{.kind = VALUE_RATIO, .data.ratio = 0.625}`, the function prints `Ratio: 0.62`. The tag tells the function which union member to read.

| [Previous: Access a Structure Through a Pointer](083-access-a-structure-through-a-pointer.md) | [All chapters](../README.md) | [Next: Give Types a Clear Alias with `typedef`](085-give-types-a-clear-alias-with-typedef.md) |
| --- | :---: | --- |

## References

- [Union types](https://en.cppreference.com/w/c/language/union)
