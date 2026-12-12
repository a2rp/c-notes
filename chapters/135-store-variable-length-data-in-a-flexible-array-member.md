# 135 - Store Variable-Length Data in a Flexible Array Member

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 079 - Model Related Data with a Structure, 088 - Manage Memory During a Program, 090 - Access Allocated Memory Safely

**Core idea:** A flexible array member lets a structure header and a variable number of trailing elements live in one allocation. The program must calculate the total allocation size safely and keep the structure's lifetime under control.

| [Previous: Initialize Objects with Designators and Compound Literals](134-initialize-objects-with-designators-and-compound-literals.md) | [All chapters](../README.md) | [Next: Coordinate Shared Values with C Atomics](136-coordinate-shared-values-with-c-atomics.md) |
| --- | :---: | --- |

## Declare a flexible array member

A flexible array member is an incomplete array and must be the last member of a structure. The structure must have at least one other named member.

```c
#include <stddef.h>

struct Message {
    size_t length;
    unsigned char bytes[];
};
```

`sizeof(struct Message)` does not include any elements of `bytes`. The array length belongs to the allocation and is recorded separately, here in `length`.

## Calculate allocation size safely

Allocate the structure size plus space for the extra elements. Check multiplication and addition before doing them.

```c
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>

struct Message *message_create(size_t length)
{
    if (length > (SIZE_MAX - sizeof(struct Message)) /
                     sizeof(((struct Message *)0)->bytes[0])) {
        return NULL;
    }
    size_t total = sizeof(struct Message) + length * sizeof(unsigned char);
    struct Message *message = malloc(total);
    if (message == NULL) return NULL;
    message->length = length;
    return message;
}
```

The pointer expression used for the element size appears only in `sizeof`, so it is not evaluated. Since the element is `unsigned char`, its size is 1. A simpler spelling is `sizeof(unsigned char)`.

Use and release the allocation as one object:

```c
struct Message *message = message_create(3);
if (message != NULL) {
    message->bytes[0] = 'C';
    message->bytes[1] = '1';
    message->bytes[2] = '7';
    free(message);
}
```

Do not use `sizeof message->bytes` to find its runtime length. Use the stored `length` field. A structure assignment copies the fixed structure portion, not the flexible array's trailing elements; copy those bytes separately when needed.

## Solved review questions

1. **Where must a flexible array member appear?** As the final member of a structure.
2. **How do you find its runtime number of elements?** Store that count in another member or pass it separately; `sizeof` cannot determine it.

## Solved exercises

1. **Allocate a record for 12 bytes.** Check the size calculation, allocate `sizeof(struct Message) + 12`, set `length` to 12, and free it once.
2. **Can you place `int checksum;` after `bytes[]`?** No. The flexible array member must be last.

## Solved coding challenge: create and fill a byte packet

```c
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>

struct Packet {
    size_t count;
    unsigned char data[];
};

struct Packet *packet_from(const unsigned char source[], size_t count)
{
    if (source == NULL && count != 0) return NULL;
    if (count > (SIZE_MAX - sizeof(struct Packet)) / sizeof(unsigned char)) {
        return NULL;
    }
    struct Packet *packet = malloc(sizeof(struct Packet) + count);
    if (packet == NULL) return NULL;
    packet->count = count;
    for (size_t i = 0; i < count; i++) packet->data[i] = source[i];
    return packet;
}
```

For a three-byte source `{ 2, 4, 8 }`, the returned packet stores count 3 and copies all values. The caller owns the allocation and must call `free(packet)`. Include `<stddef.h>` for `NULL`; `SIZE_MAX` is supplied by `<stdint.h>` where available.

## References

- [Flexible array members](https://en.cppreference.com/w/c/language/struct)
