# 118 - Process Items with a First-In, First-Out Queue

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 047 - Store Related Values in an Array, Chapter 117 - Build a Last-In, First-Out Stack

**Core idea:** A queue processes items in the order they arrive. A circular buffer stores a bounded queue in an array while reusing earlier slots after items are removed.

| [Previous: Build a Last-In, First-Out Stack](117-build-a-last-in-first-out-stack.md) | [All chapters](../README.md) | [Next: Connect Data with a Linked List](119-connect-data-with-a-linked-list.md) |
| --- | :---: | --- |

## Queue vocabulary

- **Enqueue** adds an item at the rear.
- **Dequeue** removes the item at the front.
- **Front** identifies the next item to remove.
- **Count** records how many items are currently stored.

A queue is first in, first out: enqueue A, B, then C, and the first dequeue returns A.

## Model a circular buffer

```c
#define QUEUE_CAPACITY 5
struct IntQueue {
    int items[QUEUE_CAPACITY];
    size_t front;
    size_t count;
};
```

The next rear index is `(front + count) % QUEUE_CAPACITY`. The modulo operation wraps the index to the start of the array when it reaches its end.

## Enqueue

Reject a full queue before writing. Otherwise, compute the rear position, store the item, then increase the count.

```c
int queue_add(struct IntQueue *queue, int value)
{
    if (queue == NULL || queue->count >= QUEUE_CAPACITY) return 0;
    size_t rear = (queue->front + queue->count) % QUEUE_CAPACITY;
    queue->items[rear] = value;
    queue->count++;
    return 1;
}
```

## Dequeue

Reject an empty queue. On success, read the front value, move the front index forward with wraparound, and decrease the count.

```c
int queue_remove(struct IntQueue *queue, int *value)
{
    if (queue == NULL || value == NULL || queue->count == 0) return 0;
    *value = queue->items[queue->front];
    queue->front = (queue->front + 1) % QUEUE_CAPACITY;
    queue->count--;
    return 1;
}
```

When the queue becomes empty, `front` may point to any valid slot; the next enqueue formula still works. Initialize both `front` and `count` to zero.

## Compare queue implementations

A naive array queue that shifts all remaining items after each removal is easy to understand but can make removal take time proportional to the number of items. A circular buffer avoids shifting and makes enqueue and dequeue constant-time operations while it is not full or empty.

## Solved review questions

1. **What order does a queue use?** First in, first out.
2. **Where does enqueue place a new item?** At the rear, after the current logical items.
3. **What happens when a circular index reaches capacity?** Modulo wraps it back to a valid slot.
4. **Why track both `front` and `count`?** They locate the next removal and distinguish the logical range and empty/full state.
5. **What must happen before writing to a full queue?** Reject the operation or report failure.

## Solved exercises

1. **Enqueue 4, then 7. Which value is removed first?** 4.
2. **How do you detect an empty queue in this representation?** `count == 0`.
3. **How do you detect a full queue?** `count == QUEUE_CAPACITY`.
4. **Why use a circular buffer instead of shifting after removal?** It reuses array positions without moving every remaining item.

## Solved coding challenge

Implement a peek function that reports the next item without removing it.

```c
int queue_peek(const struct IntQueue *queue, int *value)
{
    if (queue == NULL || value == NULL || queue->count == 0) return 0;
    *value = queue->items[queue->front];
    return 1;
}
```

Include `<stddef.h>`. Test the empty queue, one item, wraparound after several remove/add operations, and the full queue condition.

| [Previous: Build a Last-In, First-Out Stack](117-build-a-last-in-first-out-stack.md) | [All chapters](../README.md) | [Next: Connect Data with a Linked List](119-connect-data-with-a-linked-list.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
