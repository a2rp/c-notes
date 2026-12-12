# 060 - Inspect a Value's Memory Address

**Course section:** C memory and pointers

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 059 - Read and Validate User Input

**Core idea:** Every object stored in memory has an address while it exists. The address-of operator `&` obtains an object's address, and `%p` prints a `void *` address representation for debugging.

| [Previous: Read and Validate User Input](059-read-and-validate-user-input.md) | [All chapters](../README.md) | [Next: Store and Use an Address with a Pointer](061-store-and-use-an-address-with-a-pointer.md) |
| --- | :---: | ---: |

## Get the address of an object

The unary `&` operator obtains the address of an object:

```c
int score = 95;
int *score_address = &score;
```

`score_address` stores the location of `score`. The pointer type `int *` indicates that it points to an `int` object.

## Print an address with `%p`

Use `%p` to print a pointer value. The conversion expects an argument of type `void *`, so cast an object pointer for this call.

```c
#include <stdio.h>

int main(void)
{
    int score = 95;
    printf("Address of score: %p\n", (void *)&score);
    return 0;
}
```

The format is implementation-defined. Do not expect a particular address or rely on the printed value as a stable identifier.

## Addresses depend on a program run

Addresses can differ between runs, builds, operating systems, and executions. Modern systems may randomize memory locations for security. An address is meaningful only within the program execution and object's lifetime where it is valid.

## Object address versus stored value

The integer `score` stores 95. Its address is a separate value that identifies where the object is located. Printing `score` with `%d` prints its integer value; printing `&score` with `%p` prints an address representation.

```c
printf("Value: %d\n", score);
printf("Location: %p\n", (void *)&score);
```

The first output is predictable from the initialization. The address output is not.

## Do not dereference an address as the wrong type

An address alone does not tell you that arbitrary memory is safe to access. A pointer must have the correct type, refer to a live object, and be used within its valid bounds. Pointer dereferencing is covered next.

## Solved review questions

1. **Which operator obtains an object's address?** Unary `&`.
2. **Which `printf` conversion prints a pointer representation?** `%p`.
3. **Why cast an `int *` to `void *` for `%p`?** The `%p` conversion expects an argument of type `void *`.
4. **Should a program depend on an address staying identical across runs?** No.
5. **Is an object's address the same as its stored value?** No. They are different kinds of information.

## Solved exercises

1. **Get the address of `double temperature`.** Use `&temperature`, whose type is pointer to `double`.
2. **Print the address of `count`.** `printf("%p\n", (void *)&count);`.
3. **What does `%d` print for `score`?** Its integer value, not its address.
4. **Can you safely read any memory location just because you know its address?** No. The pointer must refer to a valid live object and respect its type and bounds.
5. **Why can the same program print different addresses on separate runs?** Memory layout can vary, including due to operating-system security features.

## Solved coding challenge: display a value and its location

Print an integer's value and the address of the object that stores it.

```c
#include <stdio.h>

int main(void)
{
    int inventory_count = 24;
    printf("Inventory value: %d\n", inventory_count);
    printf("Inventory address: %p\n", (void *)&inventory_count);
    return 0;
}
```

The value line always prints 24. The address line prints a platform-specific representation that should be observed only as a debugging aid.

| [Previous: Read and Validate User Input](059-read-and-validate-user-input.md) | [All chapters](../README.md) | [Next: Store and Use an Address with a Pointer](061-store-and-use-an-address-with-a-pointer.md) |
| --- | :---: | ---: |

## References

- [Address-of operator](https://en.cppreference.com/w/c/language/operator_member_access)
