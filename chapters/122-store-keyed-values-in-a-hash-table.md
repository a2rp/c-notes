# 122 - Store Keyed Values in a Hash Table

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 114 - Understand Data Structures and Algorithms, Chapter 121 - Organize Values in a Binary Search Tree

**Core idea:** A hash table maps a key to an array position using a hash function. Collisions need a strategy, and performance depends on table capacity, hash distribution, and load factor.

| [Previous: Organize Values in a Binary Search Tree](121-organize-values-in-a-binary-search-tree.md) | [All chapters](../README.md) | [Next: Compare Algorithm Costs with Big O](123-compare-algorithm-costs-with-big-o.md) |
| --- | :---: | --- |

## Hash a key to a slot

For small nonnegative integer keys, a simple hash is the remainder after dividing by table capacity.

```c
size_t slot = (size_t)key % TABLE_CAPACITY;
```

Different keys can map to the same slot. This is called a collision. A hash table must resolve collisions and detect when it has no free space.

## Resolve collisions with linear probing

Linear probing checks the next slot, wrapping around, until it finds the key or an available position. This example supports nonnegative integer keys and uses a fixed capacity.

```c
#define TABLE_CAPACITY 11
enum SlotState { SLOT_EMPTY, SLOT_USED };
struct Entry { int key; int value; enum SlotState state; };
struct IntTable { struct Entry entries[TABLE_CAPACITY]; size_t count; };
```

Initialize the table with `struct IntTable table = {0};`; the first enum value `SLOT_EMPTY` is zero, so every slot begins empty.

```c
int table_put(struct IntTable *table, int key, int value)
{
    if (table == NULL || key < 0) return 0;
    size_t start = (size_t)key % TABLE_CAPACITY;
    for (size_t step = 0; step < TABLE_CAPACITY; step++) {
        size_t index = (start + step) % TABLE_CAPACITY;
        struct Entry *entry = &table->entries[index];
        if (entry->state == SLOT_USED && entry->key == key) {
            entry->value = value;
            return 1;
        }
        if (entry->state == SLOT_EMPTY) {
            entry->key = key;
            entry->value = value;
            entry->state = SLOT_USED;
            table->count++;
            return 1;
        }
    }
    return 0;
}
```

This table does not implement deletion. If deletion is added, simply changing a slot back to empty can break searches for keys placed later in that probe sequence. A deleted marker, called a tombstone, or a rehash is needed.

## Search for a key

Search begins at the key's initial slot and probes until finding the key or reaching a truly empty slot. It must stop after at most one full table scan.

```c
int table_get(const struct IntTable *table, int key, int *value)
{
    if (table == NULL || value == NULL || key < 0) return 0;
    size_t start = (size_t)key % TABLE_CAPACITY;
    for (size_t step = 0; step < TABLE_CAPACITY; step++) {
        size_t index = (start + step) % TABLE_CAPACITY;
        const struct Entry *entry = &table->entries[index];
        if (entry->state == SLOT_EMPTY) return 0;
        if (entry->key == key) {
            *value = entry->value;
            return 1;
        }
    }
    return 0;
}
```

The table's fields must be initialized before lookup. The output is written only if the key exists.

## Understand load factor and expected performance

Load factor is the number of stored entries divided by the number of slots. As the table fills, collisions become more frequent. A resizable table typically grows and reinserts entries when a chosen load threshold is reached.

Hash lookup is often expected to take constant time with a suitable hash and capacity, but worst-case lookup can visit every slot. It is not a guarantee of constant time.

## Solved review questions

1. **What is a collision?** Two different keys map to the same starting slot.
2. **What does linear probing do?** Checks later slots in order, wrapping around, until a match or available slot is found.
3. **Why limit probing to table capacity steps?** It guarantees the loop terminates even when the table has no empty slot.
4. **Why can deletion not simply mark a slot empty?** A later key in the same probe chain might become unreachable during search.
5. **What happens as load factor rises?** Collisions and probe lengths generally increase.

## Solved exercises

1. **With capacity 11, where does key 25 start?** Slot 3, because `25 % 11` is 3.
2. **Where might key 36 go if slot 3 is occupied?** Linear probing checks slot 4, then later slots with wraparound.
3. **What does `table_get` do when it finds an empty slot before the key?** Reports not found because insertion would have stopped at that slot.
4. **Is constant-time lookup guaranteed for every hash table input?** No. It is an expected behavior under suitable distribution and table management.

## Solved coding challenge

Write a helper that computes load factor for an initialized table.

```c
double load_factor(const struct IntTable *table)
{
    if (table == NULL) return 0.0;
    return (double)table->count / TABLE_CAPACITY;
}
```

The function converts the count to `double` so division is not integer division. An empty table returns 0.0; a full table returns 1.0.

| [Previous: Organize Values in a Binary Search Tree](121-organize-values-in-a-binary-search-tree.md) | [All chapters](../README.md) | [Next: Compare Algorithm Costs with Big O](123-compare-algorithm-costs-with-big-o.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
