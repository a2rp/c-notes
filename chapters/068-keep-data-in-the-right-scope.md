# 068 - Keep Data in the Right Scope

**Course section:** C functions

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 065 - Give a Task a Reusable Function

**Core idea:** Scope determines where an identifier can be used. Keep variables close to the work that needs them, and use shared state only when there is a clear reason.

| [Previous: Update Caller Data Through a Pointer](067-update-caller-data-through-a-pointer.md) | [All chapters](../README.md) | [Next: Declare a Function Before Calling It](069-declare-a-function-before-calling-it.md) |
| --- | :---: | --- |

## Block scope for local variables

A variable declared inside a function body or a nested block has block scope. It can be named only from its declaration to the end of that block.

```c
int main(void)
{
    int total = 0;
    {
        int points = 5;
        total += points;
    }
    /* points is out of scope here */
    return total;
}
```

The inner `points` is not accessible after its braces. `total` remains accessible through the rest of `main`.

## Parameters are local to a function

Function parameters have block scope within the function body. Two functions may use the same parameter name without sharing a variable:

```c
int add_one(int value)
{
    return value + 1;
}

int triple(int value)
{
    return value * 3;
}
```

Each function has its own `value` parameter object.

## A nested block can shadow a name

An inner declaration can hide an outer identifier with the same name. This is legal in an inner block, but often makes code harder to follow.

```c
int count = 10;
{
    int count = 3;
    printf("Inner count: %d\n", count);
}
printf("Outer count: %d\n", count);
```

The two lines print `3` and then `10`. Prefer distinct names when the values represent different things.

## File scope and global variables

A declaration outside every function has file scope from its declaration to the end of that source file. A file-scope object may be shared across functions in that file.

```c
static int completed_jobs;

void record_job(void)
{
    ++completed_jobs;
}
```

At file scope, `static` gives the object internal linkage, so other source files cannot refer to it by that name. Mutable globals can make behavior depend on hidden state. Prefer passing data through parameters and return values when practical.

## A static local keeps its value between calls

A block-scope variable declared `static` has block scope but static storage duration. It is initialized once and retains its value between calls.

```c
int next_ticket(void)
{
    static int ticket = 1;
    return ticket++;
}
```

Calls return `1`, then `2`, then `3`. The name `ticket` remains visible only inside `next_ticket`.

## Scope is different from lifetime

Scope is about where source code can use a name. Lifetime is how long the object exists. A normal local has block scope and automatic storage duration. A static local has block scope and exists for the whole program execution.

```c
int *unsafe_pointer(void)
{
    int temporary = 4;
    return &temporary; /* invalid: the object stops existing after return */
}
```

Do not return a pointer to an ordinary local object. The name and object are no longer usable after the function returns.

## Function scope is a special C term

In C terminology, function scope applies to labels used with `goto`. Ordinary variables do not have function scope; they have block scope. Most beginner code should avoid `goto` and use structured loops and decisions.

## Solved review questions

1. **Where can a block-scope variable be used?** From its declaration through the end of its enclosing block, subject to nested declarations that may shadow it.
2. **Do two functions' parameters named `value` refer to one shared object?** No. Each call has its own parameter object.
3. **What does a static local remember?** Its stored value persists between function calls.
4. **What is the difference between scope and lifetime?** Scope controls where a name is visible; lifetime controls when its object exists.
5. **Do ordinary C local variables have function scope?** No. They have block scope. Function scope is a special rule for labels.

## Solved exercises

1. **Can `inner` be used after this block: `{ int inner = 4; }`?** No. Its block has ended.
2. **What does the second call to `next_ticket` return?** `2`, because the static local retained the incremented value.
3. **Should a function return `&local` for a non-static local?** No. The object's lifetime ends at function return.
4. **How can two functions both use a local named `index` safely?** Each function has an independent block scope, though clear names still help readers.

## Solved coding challenge

Write a function that returns an increasing call number without exposing its counter to the rest of the file.

```c
int next_visit_number(void)
{
    static int visit_number = 0;
    ++visit_number;
    return visit_number;
}
```

The first three calls return `1`, `2`, and `3`. The static object's lifetime spans the program, while its identifier is visible only inside the function.

| [Previous: Update Caller Data Through a Pointer](067-update-caller-data-through-a-pointer.md) | [All chapters](../README.md) | [Next: Declare a Function Before Calling It](069-declare-a-function-before-calling-it.md) |
| --- | :---: | --- |

## References

- [Scope](https://en.cppreference.com/w/c/language/scope)
