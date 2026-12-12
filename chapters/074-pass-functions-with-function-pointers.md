# 074 - Pass Functions with Function Pointers

**Course section:** C functions

**Prerequisites:** Chapter 065 - Give a Task a Reusable Function, Chapter 069 - Declare a Function Before Calling It

**Core idea:** A function pointer stores the address of a function with a particular signature. Calling through it lets a program choose behavior at runtime.

| [Previous: Solve Problems with Recursion](073-solve-problems-with-recursion.md) | [All chapters](../README.md) | [Next: Build Callbacks with Function Pointers](075-build-callbacks-with-function-pointers.md) |
| --- | :---: | --- |

## A function pointer must match a signature

A function pointer type describes the return type and parameter types of a compatible function.

```c
int add(int left, int right)
{
    return left + right;
}

int (*operation)(int, int) = add;
```

`operation` points to a function taking two `int` values and returning `int`. The function name converts to a pointer in this initialization.

## Call through the pointer

```c
int result = operation(4, 6);
```

`result` is `10`. The equivalent explicit spelling `(*operation)(4, 6)` is valid but usually unnecessary.

## Use a typedef for readability

```c
typedef int (*BinaryOperation)(int, int);

int apply(BinaryOperation function, int first, int second)
{
    if (function == NULL) {
        return 0;
    }
    return function(first, second);
}
```

`BinaryOperation` names the pointer type. Include `<stddef.h>` when using `NULL`. A real interface should decide whether returning zero is a suitable null-pointer fallback or whether it should return a status separately.

## Select behavior at runtime

```c
int subtract(int left, int right)
{
    return left - right;
}

BinaryOperation selected = add;
if (use_difference) {
    selected = subtract;
}
```

The same variable can point to either function because their signatures match. A pointer must not be called when it is null or points to an incompatible function type.

## Arrays of function pointers

An array can store several operations that share one signature:

```c
BinaryOperation operations[] = {add, subtract};
int answer = operations[1](10, 3); /* 7 */
```

This can support a small dispatch table. Keep the table's index within its valid bounds.

## Function pointers are different from object pointers

A function pointer points to executable behavior. It is not an `int *` or `void *` object pointer. Do not assume these pointer categories can be freely converted or have identical representations.

## Solved review questions

1. **What does `int (*operation)(int, int)` point to?** A function returning `int` and accepting two `int` parameters.
2. **Why must signatures match?** The call must pass arguments and use the returned value according to the function's actual type.
3. **What does `operation(4, 6)` do when `operation` points to `add`?** It returns `10`.
4. **What should be checked before calling a pointer that may be null?** Check that it is not `NULL`.
5. **Is a function pointer an ordinary object pointer?** No. It belongs to a distinct pointer category.

## Solved exercises

1. **Declare a pointer to a function taking a `double` and returning `double`.** `double (*transform)(double);`.
2. **Can a pointer of type `int (*)(int)` safely point to a function returning `double`?** No. The function types are incompatible.
3. **What is `operations[0](2, 5)` when the table is `{add, subtract}`?** `7`.
4. **Why use a typedef for a function pointer?** It makes declarations and parameters easier to read.

## Solved coding challenge

Create a function that applies a selected integer operation. Use a status return so a null operation is distinguishable from a valid result of zero.

```c
#include <stddef.h>

typedef int (*BinaryOperation)(int, int);

int apply_operation(BinaryOperation operation, int left, int right,
                    int *result)
{
    if (operation == NULL || result == NULL) {
        return 0;
    }
    *result = operation(left, right);
    return 1;
}
```

With `add`, inputs `7` and `5`, and a valid result pointer, it writes `12` and returns `1`. With a null operation, it returns `0` without writing a result.

| [Previous: Solve Problems with Recursion](073-solve-problems-with-recursion.md) | [All chapters](../README.md) | [Next: Build Callbacks with Function Pointers](075-build-callbacks-with-function-pointers.md) |
| --- | :---: | --- |

## References

- [Function pointers](https://en.cppreference.com/w/c/language/pointer)
