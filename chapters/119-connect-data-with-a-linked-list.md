# 119 - Connect Data with a Linked List

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 079 - Model Related Data with a Structure, Chapter 092 - Release Memory When Finished

**Core idea:** A singly linked list stores values in separately allocated nodes. Each node points to the next one, and the list's head pointer identifies its first node.

| [Previous: Process Items with a First-In, First-Out Queue](118-process-items-with-a-first-in-first-out-queue.md) | [All chapters](../README.md) | [Next: Insert, Search, and Remove Linked List Nodes](120-insert-search-and-remove-linked-list-nodes.md) |
| --- | :---: | --- |

## Define a node

A self-referential structure can contain a pointer to another object of the same structure type.

```c
struct Node {
    int value;
    struct Node *next;
};
```

For the final node, `next` is `NULL`. The list is empty when its head pointer is `NULL`.

## Traverse from the head

Start at the head and follow `next` until reaching `NULL`.

```c
void print_list(const struct Node *head)
{
    for (const struct Node *current = head;
         current != NULL;
         current = current->next) {
        printf("%d\n", current->value);
    }
}
```

The traversal does not change the list. Include `<stdio.h>` for `printf`.

## Add a node at the front

Allocate the node, set its value, point it to the former head, then update the head.

```c
int push_front(struct Node **head, int value)
{
    if (head == NULL) return 0;
    struct Node *node = malloc(sizeof *node);
    if (node == NULL) return 0;
    node->value = value;
    node->next = *head;
    *head = node;
    return 1;
}
```

The function needs `<stdlib.h>`. A pointer to the head pointer allows the function to change the caller's head.

## Release the full list

Save the next pointer before freeing the current node. After freeing a node, its `next` member can no longer be read.

```c
void destroy_list(struct Node *head)
{
    while (head != NULL) {
        struct Node *next = head->next;
        free(head);
        head = next;
    }
}
```

After destroying it, the caller should set its head variable to `NULL` so it no longer keeps a dangling value.

## Compare lists and arrays

A linked list can insert at its head without shifting later elements, but reaching the item at index 20 requires following links. Each node also stores a pointer and is separately allocated, which adds memory and allocation overhead.

## Solved review questions

1. **What marks the end of a singly linked list?** A node whose `next` is `NULL`.
2. **How is an empty list represented?** Its head pointer is `NULL`.
3. **Why does `push_front` accept `struct Node **`?** It needs to update the caller's head pointer.
4. **Why save `next` before freeing the current node?** The freed node must not be read to discover the next one.
5. **Can a linked list access an arbitrary index as directly as an array?** No. It must traverse from a known node.

## Solved exercises

1. **Starting with an empty list, push 3 then 8 at the front. What is the order?** 8, then 3.
2. **What is the final node's `next` value?** `NULL`.
3. **What does traversal do when head is `NULL`?** It performs zero iterations.
4. **What is a cost of one separately allocated node per item?** Allocation overhead and one pointer field per node.

## Solved coding challenge

Write a function that counts the nodes without changing the list.

```c
size_t list_length(const struct Node *head)
{
    size_t count = 0;
    for (const struct Node *current = head;
         current != NULL;
         current = current->next) {
        count++;
    }
    return count;
}
```

Include `<stddef.h>`. The count increases once for each reachable node. This assumes the list has no cycle; a cyclic list would never reach `NULL`.

| [Previous: Process Items with a First-In, First-Out Queue](118-process-items-with-a-first-in-first-out-queue.md) | [All chapters](../README.md) | [Next: Insert, Search, and Remove Linked List Nodes](120-insert-search-and-remove-linked-list-nodes.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
