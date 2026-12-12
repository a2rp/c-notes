# 064 - Point to a Pointer

**Course section:** C memory and pointers

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 062 - Connect Pointers to Array Elements, Chapter 063 - Move Through Elements with Pointer Arithmetic

**Core idea:** A pointer can point to another pointer. A declaration such as `int **pointer_to_pointer` describes a pointer to a pointer to an `int`, and each `*` used in an expression follows one level.

| [Previous: Move Through Elements with Pointer Arithmetic](063-move-through-elements-with-pointer-arithmetic.md) | [All chapters](../README.md) | [Next: Give a Task a Reusable Function](065-give-a-task-a-reusable-function.md) |
| --- | :---: | --- |

## Declare two pointer levels

```c
int score = 88;
int *score_pointer = &score;
int **pointer_to_score_pointer = &score_pointer;
```

`score_pointer` points to `score`. `pointer_to_score_pointer` points to the pointer object `score_pointer`.

## Follow each level with `*`

```c
int current_score = **pointer_to_score_pointer;
```

The first dereference reaches `score_pointer`. The second reaches the integer `score`, so `current_score` becomes 88.

## Modify the original object through two levels

```c
**pointer_to_score_pointer = 100;
```

The value of `score` becomes 100. Every pointer level must be initialized and valid before the expression is used.

## Use a pointer-to-pointer parameter to update a pointer

A function can receive the address of a pointer when it needs to change that pointer object in the caller:

```c
void point_to_value(int **destination, int *source)
{
    if (destination != NULL) {
        *destination = source;
    }
}
```

The function changes the caller's pointer through `destination`. The source pointer must refer to a live integer if the caller later dereferences it.

```c
int value = 42;
int *pointer = NULL;
point_to_value(&pointer, &value);
```

After the call, `pointer` points to `value`.

## Check every level before dereferencing

If `pointer_to_pointer` is null, evaluating `*pointer_to_pointer` is invalid. If it is non-null but points to a null pointer, evaluating `**pointer_to_pointer` is invalid.

```c
if (pointer_to_pointer != NULL && *pointer_to_pointer != NULL) {
    printf("Value: %d\n", **pointer_to_pointer);
}
```

The `&&` short-circuit ensures the second check is evaluated only when the first pointer is non-null.

## Pointer-to-pointer is not a two-dimensional array

An `int **` is a pointer to an `int *` object. It is not automatically the same layout as a two-dimensional array such as `int grid[3][4]`. The types, storage layout, and function parameter requirements differ.

## Solved review questions

1. **What does `int **p` mean?** `p` points to an object whose type is pointer to `int`.
2. **What does `*p` access?** The pointer object that `p` points to.
3. **What does `**p` access when both levels are valid?** The final `int` object.
4. **Why check both levels before evaluating `**p`?** Either pointer could be null.
5. **Is `int **` equivalent to `int grid[3][4]`?** No. They have different types and memory layouts.

## Solved exercises

1. **Declare an `int *` pointing to `value`, then an `int **` pointing to that pointer.** `int *p = &value; int **pp = &p;`.
2. **Read the integer through `pp`.** `int copy = **pp;` when both pointers are valid.
3. **Change the integer to 25 through `pp`.** `**pp = 25;`.
4. **What does `*pp = NULL` change?** It sets the pointer object that `pp` points to, not the final integer.
5. **Can a `double **` point to an `int *` object?** No. The pointed-to pointer type must be compatible.

## Solved coding challenge: initialize a caller's pointer

Write a helper that makes a pointer refer to an integer supplied by the caller, then safely print the value.

```c
#include <stdio.h>

void assign_pointer(int **destination, int *source)
{
    if (destination != NULL) {
        *destination = source;
    }
}

int main(void)
{
    int item_count = 17;
    int *selected = NULL;
    assign_pointer(&selected, &item_count);

    if (selected != NULL) {
        printf("Selected count: %d\n", *selected);
    }
    return 0;
}
```

The output is `Selected count: 17`. The address of the caller's pointer is passed so the helper can update that pointer object.

| [Previous: Move Through Elements with Pointer Arithmetic](063-move-through-elements-with-pointer-arithmetic.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | ---: |

## References

- [Pointer to pointer](https://en.cppreference.com/w/c/language/pointer)
