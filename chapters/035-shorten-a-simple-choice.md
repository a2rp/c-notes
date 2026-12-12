# 035 - Shorten a Simple Choice

**Course section:** C decisions

**Prerequisites:** Chapter 032 - Make a Decision with `if`, Chapter 033 - Add an Alternative with `else`

**Core idea:** The conditional operator `?:` selects one of two expressions based on a condition. It can shorten a simple value choice, but regular `if` and `else` blocks are clearer for multi-step actions.

| [Previous: Choose Among Ranges with `else if`](034-choose-among-ranges-with-else-if.md) | [All chapters](../README.md) | [Next: Check a Decision Inside Another Decision](036-check-a-decision-inside-another-decision.md) |
| --- | :---: | ---: |

## The conditional operator form

The conditional operator has three parts:

```c
condition ? value_when_true : value_when_false
```

For a score message:

```c
int score = 72;
const char *result = score >= 60 ? "Pass" : "Try again";
printf("%s\n", result);
```

The expression selects `"Pass"` because the condition is true.

## Choose between numeric values

The operator can choose a value to assign:

```c
int first = 14;
int second = 9;
int larger = first > second ? first : second;
```

`larger` becomes 14. For complex logic, a helper function may be easier to understand than a nested conditional expression.

## Use `if` for actions

The conditional operator is an expression. It is best for choosing between values. Use `if`/`else` when each outcome needs several statements:

```c
if (is_ready) {
    initialize_device();
    puts("Ready");
} else {
    show_error();
    puts("Not ready");
}
```

This is clearer than placing side-effecting function calls inside a conditional expression.

## Avoid nested conditional expressions

Nested `?:` operators can be difficult to scan:

```c
const char *label = score >= 90 ? "A" : score >= 80 ? "B" : "Other";
```

Although valid, an `if`/`else if` chain is often clearer, especially when there are three or more outcomes.

## Conditional expressions and types

The second and third operands must have compatible types. String literals convert to pointers to their first characters in this context, so choosing between two string literals is a common use.

```c
const char *status = online ? "online" : "offline";
```

Use `const char *` for pointers to string literals because modifying a string literal is not allowed.

## Solved review questions

1. **What are the three parts of `?:`?** A condition, the true expression, and the false expression.
2. **What does `ready ? 1 : 0` return when `ready` is false?** 0.
3. **Should the conditional operator usually replace a multi-step `if`/`else`?** No. Use statement blocks for multiple actions.
4. **Why can nested `?:` expressions be hard to read?** Several branches and conditions are compressed into one line.
5. **What type can hold one of two string literal choices?** `const char *`.

## Solved exercises

1. **Choose `"yes"` when `is_valid`, otherwise `"no"`.** `const char *answer = is_valid ? "yes" : "no";`.
2. **Choose the smaller of `a` and `b`.** `int smaller = a < b ? a : b;`.
3. **Select 100 when `is_premium`, otherwise 50.** `int points = is_premium ? 100 : 50;`.
4. **When should you use `if` instead?** When a branch performs multiple statements or the conditional expression becomes hard to understand.
5. **What does `score >= 60 ? 1 : 0` return for score 59?** 0.

## Solved coding challenge: choose a fee label

Select a readable fee label and value based on whether the customer has a membership.

```c
#include <stdio.h>

int main(void)
{
    int is_member = 1;
    const char *fee_label = is_member ? "Member fee" : "Standard fee";
    int fee_cents = is_member ? 300 : 500;

    printf("%s: %d cents\n", fee_label, fee_cents);
    return 0;
}
```

The output is `Member fee: 300 cents`. Each conditional expression chooses one value, keeping the decision small and readable.

| [Previous: Choose Among Ranges with `else if`](034-choose-among-ranges-with-else-if.md) | [All chapters](../README.md) | [Next: Check a Decision Inside Another Decision](036-check-a-decision-inside-another-decision.md) |
| --- | :---: | ---: |

## References

- [Conditional operator](https://en.cppreference.com/w/c/language/operator_other)
