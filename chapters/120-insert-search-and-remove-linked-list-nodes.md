# 120 - Insert, Search, and Remove Linked List Nodes

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 119 - Connect Data with a Linked List

**Core idea:** Linked-list operations update links rather than shifting an array. Handle the head node as a special boundary, and preserve the next link before freeing a node.

| [Previous: Connect Data with a Linked List](119-connect-data-with-a-linked-list.md) | [All chapters](../README.md) | [Next: Organize Values in a Binary Search Tree](121-organize-values-in-a-binary-search-tree.md) |
| --- | :---: | --- |

## Insert at the front

Prepending changes the head link and takes constant time when allocation succeeds.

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

The caller retains ownership of the list and must eventually destroy every node.

## Search for a value

Walk the links until a matching node is found or the list ends.

```c
struct Node *find_value(struct Node *head, int target)
{
    while (head != NULL) {
        if (head->value == target) return head;
        head = head->next;
    }
    return NULL;
}
```

The returned pointer is borrowed from the list. Do not free it separately, and do not use it after its node has been removed or the list destroyed.

## Remove the first matching value

Keep a pointer to the link that currently points at the node. This handles removing the head and an interior node with the same logic.

```c
int remove_first(struct Node **head, int target)
{
    if (head == NULL) return 0;
    struct Node **link = head;
    while (*link != NULL && (*link)->value != target) {
        link = &(*link)->next;
    }
    if (*link == NULL) return 0;

    struct Node *removed = *link;
    *link = removed->next;
    free(removed);
    return 1;
}
```

If the value does not exist, the list is unchanged and the function reports failure. A pointer-to-pointer lets the same link update work for the head link and any node's `next` field.

## Append to the end

Appending requires walking to the final node unless the list also stores a tail pointer. For an empty list, the new node becomes the head.

```c
int append_node(struct Node **head, int value)
{
    if (head == NULL) return 0;
    struct Node *node = malloc(sizeof *node);
    if (node == NULL) return 0;
    node->value = value;
    node->next = NULL;

    while (*head != NULL) head = &(*head)->next;
    *head = node;
    return 1;
}
```

This pointer-to-pointer traversal finds the final null link. Appending takes time proportional to list length in this version.

## Keep every link valid

Before removing a node, link its predecessor to its successor. Free only after the list no longer points to the removed node. Update or clear any borrowed pointers that referred to it.

## Solved review questions

1. **What does removing the head require?** Updating the caller's head pointer to the second node.
2. **Why does `remove_first` use `struct Node **link`?** It can update whichever link currently points to the target, including the head.
3. **What should search return when no value is found?** `NULL`.
4. **Who releases a node returned by search?** The list owner; the returned pointer is borrowed.
5. **How can append become constant time?** Store and maintain a tail pointer, while carefully updating it on removal and empty transitions.

## Solved exercises

1. **Remove the first value 4 from `4 -> 7 -> 4`. What remains?** `7 -> 4`.
2. **What happens when removing a value from an empty list?** The function returns failure and leaves the head as `NULL`.
3. **Why set a newly appended node's `next` to `NULL`?** It becomes the final node and should mark the end of the list.
4. **What must be updated when the only node is removed?** The head becomes `NULL`; a stored tail pointer must also become `NULL`.

## Solved coding challenge

Implement a function that inserts a new value after the first node with a given key.

```c
int insert_after(struct Node *head, int key, int value)
{
    while (head != NULL && head->value != key) {
        head = head->next;
    }
    if (head == NULL) return 0;

    struct Node *node = malloc(sizeof *node);
    if (node == NULL) return 0;
    node->value = value;
    node->next = head->next;
    head->next = node;
    return 1;
}
```

The caller owns the list and frees the inserted node later as part of list destruction. If the key is absent or allocation fails, the original list remains unchanged.

| [Previous: Connect Data with a Linked List](119-connect-data-with-a-linked-list.md) | [All chapters](../README.md) | [Next: Organize Values in a Binary Search Tree](121-organize-values-in-a-binary-search-tree.md) |
| --- | :---: | --- |

## References

- [Dynamic memory management](https://en.cppreference.com/w/c/memory)
