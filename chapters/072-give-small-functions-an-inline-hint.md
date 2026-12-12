# 072 - Give Small Functions an Inline Hint

**Course section:** C functions

**Prerequisites:** Chapter 069 - Declare a Function Before Calling It

**Core idea:** The `inline` function specifier lets a programmer suggest that calls may be expanded at their call sites. It does not force a compiler to do so, and it does not automatically make code faster.

| [Previous: Calculate with Standard Math Functions](071-calculate-with-standard-math-functions.md) | [All chapters](../README.md) | [Next: Solve Problems with Recursion](073-solve-problems-with-recursion.md) |
| --- | :---: | --- |

## What an inline hint means

Normally a function call transfers control to a function body and returns afterward. A compiler may optimize a small call by substituting the body at the call site. The `inline` keyword communicates that such substitution may be useful, but the compiler decides based on optimization settings, target architecture, and its own analysis.

```c
static inline int clamp_low(int value, int minimum)
{
    return value < minimum ? minimum : value;
}
```

The function behaves like an ordinary function call in the language. `static` gives this definition internal linkage, a common pattern for small helper functions defined in a header included by multiple source files.

## Inline does not change how to call a function

```c
int safe_level = clamp_low(requested_level, 1);
```

The caller uses the function normally. The compiler may inline the call or keep it as a call. Program correctness must not depend on either choice.

## Prefer functions to macros for typed behavior

A function evaluates each argument once and checks types. A macro can substitute its argument text multiple times:

```c
#define SQUARE_TEXT(value) ((value) * (value))
```

Using `SQUARE_TEXT(index++)` increments `index` twice, which is a surprising side effect. A function avoids this problem:

```c
static inline int square_int(int value)
{
    return value * value;
}
```

The function receives the value once. As with any integer multiplication, ensure inputs stay within the representable range of `int`.

## Header use and linkage

A `static inline` helper in a header has internal linkage in each translation unit that includes it. Keep such helpers small and define them in the header. For externally linked functions shared across files, the usual beginner-friendly arrangement is a declaration in a header and one ordinary definition in a `.c` file. C's external `inline` rules are more nuanced, so do not add `inline` to an external function without understanding the selected language standard and linkage rules.

## Measure before optimizing

Compilers already inline many functions automatically. Inlining can increase executable size and instruction-cache pressure. First write a clear function, then measure a real performance problem before changing implementation details.

## Solved review questions

1. **Does `inline` force the compiler to expand a function at every call?** No. It is a suggestion; the compiler decides.
2. **Does an inline function need a special call syntax?** No. Call it like any other function.
3. **Why is a function often safer than a macro for a calculation?** Function arguments are evaluated once and types are checked.
4. **What does `static` do in `static inline` at file scope?** It gives the function internal linkage in that translation unit.
5. **Should correctness depend on whether the compiler inlines a call?** No.

## Solved exercises

1. **Write a `static inline` function that returns the smaller of two integers.** `static inline int smaller(int a, int b) { return a < b ? a : b; }`.
2. **Can the compiler ignore the inline hint?** Yes. It can emit a normal function call.
3. **Why can macro `SQUARE_TEXT(i++)` be problematic?** The text is substituted twice, so `i` may be incremented twice and the expression can have undefined behavior due to unsequenced modifications.
4. **Should every tiny function be marked inline?** No. Use it when it serves a clear interface or header-helper purpose, and measure before attempting performance tuning.

## Solved coding challenge

Create a header-safe helper that converts a negative quantity to zero while leaving nonnegative values unchanged.

```c
static inline int nonnegative(int quantity)
{
    return quantity < 0 ? 0 : quantity;
}
```

`nonnegative(-3)` returns `0`, `nonnegative(0)` returns `0`, and `nonnegative(8)` returns `8`. The output is defined by the function body regardless of compiler optimization.

| [Previous: Calculate with Standard Math Functions](071-calculate-with-standard-math-functions.md) | [All chapters](../README.md) | [Next: Solve Problems with Recursion](073-solve-problems-with-recursion.md) |
| --- | :---: | --- |

## References

- [inline specifier](https://en.cppreference.com/w/c/language/inline)
