# 117 - Build a Last-In, First-Out Stack

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 047 - Store Related Values in an Array, Chapter 079 - Model Related Data with a Structure

**Core idea:** A stack follows last in, first out order. Push adds at the top, pop removes from the top, and both operations must handle full or empty states.

| [Previous: Sort Values with Bubble Sort and `qsort`](116-sort-values-with-bubble-sort-and-qsort.md) | [All chapters](../README.md) | [Next: Process Items with a First-In, First-Out Queue](118-process-items-with-a-first-in-first-out-queue.md) |
| --- | :---: | --- |

## Model a bounded stack

A fixed-size array and a count are enough for a simple stack. The count is the number of active elements, so the top element is at `items[count - 1]` whenever count is nonzero.

```c
#define STACK_CAPACITY 8
struct IntStack {
    int items[STACK_CAPACITY];
    size_t count;
};
```

Initialize the stack with `count = 0`. Values beyond the count are not part of the logical stack.

## Push an item

Push fails when the stack is already full. Otherwise, store at the current count and then increase the count.

```c
int stack_push(struct IntStack *stack, int value)
{
    if (stack == NULL || stack->count >= STACK_CAPACITY) return 0;
    stack->items[stack->count] = value;
    stack->count++;
    return 1;
}
```

## Pop an item

Pop fails when the stack is empty. On success, decrease the count and copy the old top value to the caller's output location.

```c
int stack_pop(struct IntStack *stack, int *value)
{
    if (stack == NULL || value == NULL || stack->count == 0) return 0;
    stack->count--;
    *value = stack->items[stack->count];
    return 1;
}
```

The output parameter is written only when an element is available. Include `<stddef.h>` for `size_t` and `NULL`.

## Observe last-in, first-out behavior

If values 10, 20, and 30 are pushed in that order, the first pop returns 30, followed by 20, then 10. Popping again reports the empty condition.

## Applications and trade-offs

Stacks are useful for undo history, nested function calls, expression evaluation, and depth-first traversal. A fixed-size stack is simple but has a capacity limit; a dynamic stack needs allocation and cleanup rules.

## Solved review questions

1. **What order does a stack use?** Last in, first out.
2. **Where is the top in a count-based array stack?** At index `count - 1`, when `count > 0`.
3. **What should push do when full?** Report failure without writing beyond the array.
4. **What should pop do when empty?** Report failure and leave the output value unchanged.
5. **What does a count of zero mean?** The stack contains no elements.

## Solved exercises

1. **Push A, then B, then C. What does the first pop return?** C.
2. **What is the stack count after a successful push?** It increases by one.
3. **Why decrement before reading in `stack_pop`?** The old top index equals the new count after decrement.
4. **How can a caller detect a failed pop?** Check the function's status return before using the output value.

## Solved coding challenge

Add a `peek` operation that reads the top value but does not remove it.

```c
int stack_peek(const struct IntStack *stack, int *value)
{
    if (stack == NULL || value == NULL || stack->count == 0) return 0;
    *value = stack->items[stack->count - 1];
    return 1;
}
```

The pointer to the stack is `const` because peeking does not change it. Test an empty stack, one item, and a stack after multiple pushes and pops.

| [Previous: Sort Values with Bubble Sort and `qsort`](116-sort-values-with-bubble-sort-and-qsort.md) | [All chapters](../README.md) | [Next: Process Items with a First-In, First-Out Queue](118-process-items-with-a-first-in-first-out-queue.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
