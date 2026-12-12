# 094 - Use Dynamic Memory in a Practical Example

**Course section:** C memory management

**Prerequisites:** Chapter 090 - Access Allocated Memory Safely, Chapter 091 - Resize an Allocation Carefully, Chapter 093 - Store Structures in Dynamic Memory

**Core idea:** A dynamic list keeps a separate length and capacity. It grows only when full, checks each size calculation, initializes new entries, and has one cleanup operation.

| [Previous: Store Structures in Dynamic Memory](093-store-structures-in-dynamic-memory.md) | [All chapters](../README.md) | [Next: Avoid Common Memory Mistakes](095-avoid-common-memory-mistakes.md) |
| --- | :---: | --- |

## Model a growable list

The `length` tells how many elements contain valid data. The `capacity` tells how many elements fit before another allocation is needed.

```c
struct Scores {
    int *items;
    size_t length;
    size_t capacity;
};
```

An empty list can start with `items == NULL`, `length == 0`, and `capacity == 0`. The invariant is `length <= capacity`; when capacity is zero, no array has been allocated.

## Initialize and destroy the list

Initializing the fields gives cleanup a predictable state. The destroy function frees the owned block and resets the fields so the object no longer advertises stale storage.

```c
void scores_init(struct Scores *scores)
{
    scores->items = NULL;
    scores->length = 0;
    scores->capacity = 0;
}

void scores_destroy(struct Scores *scores)
{
    free(scores->items);
    scores->items = NULL;
    scores->length = 0;
    scores->capacity = 0;
}
```

The caller must pass a valid pointer to a `Scores` object. Initialize it before calling destroy, and do not copy an owning `Scores` structure by assignment.

## Grow only when the list is full

Doubling capacity reduces how often growth is needed. Always check both the doubling and byte-count bounds before calling `realloc`.

```c
int scores_reserve_one_more(struct Scores *scores)
{
    if (scores->length < scores->capacity) {
        return 1;
    }

    size_t next = scores->capacity == 0 ? 4 : scores->capacity * 2;
    if (next < scores->capacity || next > SIZE_MAX / sizeof *scores->items) {
        return 0;
    }

    int *grown = realloc(scores->items, next * sizeof *scores->items);
    if (grown == NULL) {
        return 0;
    }

    scores->items = grown;
    scores->capacity = next;
    return 1;
}
```

The `next < capacity` check detects unsigned wrap after doubling. If allocation fails, the original pointer and metadata stay unchanged.

## Append and read values

After capacity is available, assign the new item and increment the length. Increment only after the write succeeds.

```c
int scores_append(struct Scores *scores, int value)
{
    if (!scores_reserve_one_more(scores)) {
        return 0;
    }
    scores->items[scores->length] = value;
    scores->length++;
    return 1;
}
```

Reading should respect `length`, not `capacity`. The unused part of the allocation is not a list of valid scores.

```c
for (size_t i = 0; i < scores.length; i++) {
    printf("%d\n", scores.items[i]);
}
```

This design is a small example, not a complete container library. Add validation for null input pointers if public callers can pass invalid arguments.

## Solved review questions

1. **What does `length` describe?** The number of initialized, logically present elements.
2. **What does `capacity` describe?** The number of elements the current allocation can hold.
3. **Why grow by more than one element at a time?** It avoids reallocating on every append and usually gives better total growth cost.
4. **What must stay true after an allocation failure?** The prior pointer, length, and capacity still describe the original list.
5. **Why should the list not be copied with plain structure assignment?** Both copies would own the same allocation and could use or free it incorrectly.

## Solved exercises

1. **A list has length 3 and capacity 8. Can it append without allocation?** Yes, it can write at index 3 and then set length to 4.
2. **A list has length equal to capacity. Where is the next item written?** Only after successful growth, at index equal to the old length.
3. **After destroying an initialized list, what are its fields?** `items == NULL`, `length == 0`, and `capacity == 0`.
4. **If `realloc` fails during growth, what should append report?** Failure, without changing list metadata or losing its existing items.

## Solved coding challenge

Use the list to store three scores, print their average, and release all storage. Averages use `double` to retain a fractional result.

```c
int main(void)
{
    struct Scores scores;
    scores_init(&scores);

    if (!scores_append(&scores, 72) ||
        !scores_append(&scores, 85) ||
        !scores_append(&scores, 91)) {
        scores_destroy(&scores);
        return 1;
    }

    double total = 0.0;
    for (size_t i = 0; i < scores.length; i++) {
        total += scores.items[i];
    }
    printf("Average: %.2f\n", total / scores.length);
    scores_destroy(&scores);
    return 0;
}
```

Include the type and helper definitions from this chapter, plus `<stdio.h>`, `<stdlib.h>`, `<stddef.h>`, and `<stdint.h>`. Every failure after initialization destroys the list before returning.

| [Previous: Store Structures in Dynamic Memory](093-store-structures-in-dynamic-memory.md) | [All chapters](../README.md) | [Next: Avoid Common Memory Mistakes](095-avoid-common-memory-mistakes.md) |
| --- | :---: | --- |

## References

- [Dynamic memory management](https://en.cppreference.com/w/c/memory)
