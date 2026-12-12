# 061 - Store and Use an Address with a Pointer

**Course section:** C memory and pointers

**Prerequisites:** Chapter 060 - Inspect a Value's Memory Address

**Core idea:** A pointer is an object that stores the address of another object or function. Use the pointer's type to describe what it points to, and dereference it only while it refers to a valid object.

| [Previous: Inspect a Value's Memory Address](060-inspect-a-values-memory-address.md) | [All chapters](../README.md) | [Next: Connect Pointers to Array Elements](062-connect-pointers-to-array-elements.md) |
| --- | :---: | ---: |

## Declare a pointer

```c
int score = 95;
int *score_pointer = &score;
```

`score_pointer` has type `int *`, meaning it can point to an `int`. The `&score` expression obtains the address of `score`.

The `*` in a declaration indicates a pointer type. It does not perform dereferencing there.

## Dereference a valid pointer

The unary `*` operator accesses the object a pointer points to:

```c
int current_score = *score_pointer;
```

`current_score` becomes 95. Dereferencing is valid only when the pointer points to a live object of a compatible type and the object can be accessed in that way.

## Modify an object through a pointer

```c
*score_pointer = 100;
```

This assigns 100 to `score`. The pointer provides another way to refer to the same object.

## Initialize pointers before using them

An uninitialized pointer contains an indeterminate value. Do not dereference it. Initialize it to the address of a valid object or to a null pointer value such as `NULL` when it should point nowhere.

```c
int *not_assigned = NULL;
if (not_assigned != NULL) {
    printf("%d\n", *not_assigned);
}
```

The body is skipped. A null pointer must not be dereferenced.

## Use `const` to prevent writes through a pointer

```c
int score = 95;
const int *read_only_score = &score;
```

The pointer can read the integer, but cannot modify it through `read_only_score`. This is useful when a function should inspect a value without changing it.

## Pass an object to a function by address

A function can receive a pointer and update the caller's object:

```c
void add_bonus(int *score)
{
    if (score != NULL) {
        *score += 5;
    }
}
```

Call it with an object's address: `add_bonus(&player_score);`. This is often called passing by address; C still passes the pointer value to the function.

## Pointer lifetime and validity

A pointer becomes invalid for use when its target object's lifetime ends. Do not return the address of a local automatic variable from a function. Do not use a pointer after its allocated storage has been released. These topics are central to safe C programming.

## Solved review questions

1. **What does `int *p` declare?** A pointer to an `int`.
2. **What does `&value` do?** Produces the address of the object `value`.
3. **What does `*p` do in an expression?** Accesses the object that `p` points to, if the pointer is valid.
4. **Can `NULL` be dereferenced?** No.
5. **Why might a function accept `int *score`?** To inspect or modify the caller's integer object through its address.

## Solved exercises

1. **Declare a pointer to `double measurement`.** `double *measurement_pointer = &measurement;`.
2. **Read an integer through `value_pointer`.** `int copy = *value_pointer;` when it points to a valid integer.
3. **Set the pointed-to value to 7.** `*value_pointer = 7;` when the pointer is valid and writable.
4. **How should a pointer that currently points nowhere be represented?** Initialize it to `NULL`.
5. **Why is returning `&local_value` unsafe for a local automatic variable?** Its lifetime ends when the function returns, so the pointer no longer refers to a live object.

## Solved coding challenge: swap two integer values

Write a function that exchanges two caller-provided integers through their addresses.

```c
#include <stdio.h>

void swap_ints(int *left, int *right)
{
    if (left == NULL || right == NULL) {
        return;
    }

    int temporary = *left;
    *left = *right;
    *right = temporary;
}

int main(void)
{
    int first = 12;
    int second = 34;
    swap_ints(&first, &second);
    printf("First: %d, second: %d\n", first, second);
    return 0;
}
```

The output is `First: 34, second: 12`. The function checks for null pointers before dereferencing them.

| [Previous: Inspect a Value's Memory Address](060-inspect-a-values-memory-address.md) | [All chapters](../README.md) | [Next: Connect Pointers to Array Elements](062-connect-pointers-to-array-elements.md) |
| --- | :---: | ---: |

## References

- [Pointer declaration](https://en.cppreference.com/w/c/language/pointer)
