# 110 - Understand C Storage Classes

**Course section:** C tools and language features

**Prerequisites:** Chapter 065 - Create Reusable C Functions, Chapter 109 - Organize a C Program into Source Files

**Core idea:** Storage duration describes how long an object exists, scope describes where its name is visible, and linkage describes whether declarations refer to the same entity. Storage-class specifiers influence these properties.

| [Previous: Organize a C Program into Source Files](109-organize-a-c-program-into-source-files.md) | [All chapters](../README.md) | [Next: Use Bitwise Operators on Integer Bits](111-use-bitwise-operators-on-integer-bits.md) |
| --- | :---: | --- |

## Automatic local objects

Block-scope objects normally have automatic storage duration: they exist while execution is within their block. The `auto` keyword is rarely needed because this is the default for ordinary local variables.

```c
void show_total(void)
{
    int total = 0; /* Automatic duration. */
    total++;
}
```

The object stops existing when the block ends. Returning its address would produce a pointer to an object whose lifetime has ended.

## Static storage duration

An object declared with `static` inside a function retains its value between calls. A file-scope object also has static storage duration.

```c
unsigned next_id(void)
{
    static unsigned id = 0;
    return ++id;
}
```

The local name `id` is visible only in the function, even though its storage lasts for the whole program execution.

## File-scope linkage

A file-scope name normally has external linkage unless declared `static`. `static` at file scope makes the name private to that source file.

```c
static int internal_limit = 100;
```

Use a separate `extern` declaration in another file to refer to a compatible externally linked object. Global mutable state should be limited because it makes dependencies less visible.

```c
/* settings.c */
int app_mode = 1;
```

```c
/* another source file */
extern int app_mode;
```

Prefer a module function interface when practical instead of sharing writable globals.

## `register` and thread-local storage

`register` is an old hint that an object may be frequently used. Modern compilers choose register allocation themselves; the keyword is rarely useful and historically restricted taking the object's address in some language versions.

C11 provides `_Thread_local` for per-thread objects. It is an advanced feature: each thread receives its own instance. Use it only when the program's threading design requires per-thread state.

## Do not confuse scope and lifetime

A local static variable has block scope but static storage duration. A block local variable has block scope and automatic storage duration. These are different properties.

## Solved review questions

1. **What does scope answer?** Where a name can be used in source code.
2. **What does storage duration answer?** How long an object exists during program execution.
3. **What does linkage answer?** Whether declarations in different scopes or files can refer to the same entity.
4. **What changes when a local variable is declared `static`?** Its storage persists across function calls, while its block scope remains.
5. **What does file-scope `static` do?** Gives the name internal linkage limited to the source file.

## Solved exercises

1. **A normal local `int count` is declared inside a function. What duration does it normally have?** Automatic storage duration.
2. **Why does a local static counter keep its value?** Its object persists for the program's execution rather than being recreated on each call.
3. **Can another source file refer to a file-scope `static` variable by declaring it `extern`?** No; its linkage is internal to its defining translation unit.
4. **Is `register` needed for a fast loop variable?** Usually not; modern compilers make register allocation decisions.

## Solved coding challenge

Implement a function that issues increasing identifiers while keeping the counter private to the function.

```c
unsigned issue_id(void)
{
    static unsigned next = 1;
    return next++;
}
```

Successive calls return 1, then 2, then 3. For a long-running application, define how unsigned wraparound should be handled instead of allowing identifiers to repeat unexpectedly.

| [Previous: Organize a C Program into Source Files](109-organize-a-c-program-into-source-files.md) | [All chapters](../README.md) | [Next: Use Bitwise Operators on Integer Bits](111-use-bitwise-operators-on-integer-bits.md) |
| --- | :---: | --- |

## References

- [Storage-class specifiers](https://en.cppreference.com/w/c/language/storage_duration)
