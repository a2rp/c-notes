# 073 - Solve Problems with Recursion

**Course section:** C functions

**Prerequisites:** Chapter 043 - Repeat a Counted Task with `for`, Chapter 065 - Give a Task a Reusable Function

**Core idea:** Recursion is when a function calls itself with a smaller or simpler problem. Every recursive path needs a base case that stops the calls.

| [Previous: Give Small Functions an Inline Hint](072-give-small-functions-an-inline-hint.md) | [All chapters](../README.md) | [Next: Pass Functions with Function Pointers](074-pass-functions-with-function-pointers.md) |
| --- | :---: | --- |

## Identify the base case and recursive case

A recursive solution needs two parts:

1. A base case with a direct answer.
2. A recursive case that moves toward that base case.

```c
void count_down(int number)
{
    if (number <= 0) {
        puts("Go!");
        return;
    }

    printf("%d\n", number);
    count_down(number - 1);
}
```

Calling `count_down(3)` prints `3`, `2`, `1`, then `Go!`. Each call receives a smaller number, so it reaches the stopping condition.

## Calculate a factorial recursively

For a nonnegative integer `n`, factorial is `n * (n - 1) * ... * 1`, and `0!` is `1`.

```c
unsigned long long factorial(unsigned int number)
{
    if (number == 0) {
        return 1;
    }
    return number * factorial(number - 1);
}
```

For `factorial(4)`, the calls resolve as `4 * 3 * 2 * 1`, giving `24`. This version is for small inputs only. The result eventually exceeds the range of `unsigned long long`; unsigned overflow wraps modulo its range and does not report a mathematical factorial.

## Understand the call stack

Every active call has its own parameters and local variables. As recursion deepens, those call frames use stack space. A missing base case or a recursive step that does not progress can continue until the program exhausts resources.

```c
int sum_to(int number)
{
    if (number <= 0) {
        return 0;
    }
    return number + sum_to(number - 1);
}
```

`sum_to(4)` becomes `4 + 3 + 2 + 1 + 0`, which is `10`. A loop is often more memory-efficient for simple repetition.

## Guard public inputs

The previous example defines values at or below zero to have a sum of zero. For a function whose input range has a different meaning, state and enforce the precondition.

```c
int sum_positive(int number)
{
    if (number <= 0) {
        return 0;
    }
    return number + sum_positive(number - 1);
}
```

For sufficiently large values, the `int` sum can overflow. A robust program chooses a type and input limit that fit its intended range.

## Recursion and iteration

Recursion can mirror a naturally nested structure, such as traversing a tree. For a simple count or sum, an iterative loop often makes memory use and stopping behavior more explicit. Choose based on clarity, limits, and the problem's structure.

## Solved review questions

1. **What is a base case?** A case that returns an answer without making another recursive call.
2. **What must a recursive step do?** It must make progress toward a base case.
3. **What is `factorial(4)`?** `24`.
4. **Why can deep recursion fail?** Each active call uses resources, commonly stack space.
5. **Should recursion be used for every loop?** No. Iteration is often clearer and avoids accumulating recursive call frames.

## Solved exercises

1. **What does `sum_to(5)` return?** `15`.
2. **What does `factorial(0)` return?** `1`, the defined base case.
3. **What is wrong if `count_down` calls itself with the same number?** It never approaches the base case and eventually exhausts resources.
4. **Why document factorial's input limit?** Its result grows quickly and eventually exceeds the return type's representable range.

## Solved coding challenge

Write a recursive function that counts how many times a nonnegative number can be divided by two before reaching zero. For zero, return zero.

```c
unsigned int count_halvings(unsigned int value)
{
    if (value == 0) {
        return 0;
    }
    return 1 + count_halvings(value / 2);
}
```

For `count_halvings(20)`, the values are `20`, `10`, `5`, `2`, `1`, then `0`; the function returns `5`. Each call reduces a positive integer, and zero is the base case.

| [Previous: Give Small Functions an Inline Hint](072-give-small-functions-an-inline-hint.md) | [All chapters](../README.md) | [Next: Pass Functions with Function Pointers](074-pass-functions-with-function-pointers.md) |
| --- | :---: | --- |

## References

- [Recursion](https://en.cppreference.com/w/c/language/function)
