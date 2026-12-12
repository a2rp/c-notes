# 024 - Use Operators to Build Expressions

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 011 - Update a Variable's Value, Chapter 017 - Work with Whole Numbers, Chapter 022 - Convert Between C Types, Chapter 023 - Keep Program Values Constant

**Core idea:** Operators combine values into expressions. C has arithmetic, assignment, comparison, and logical operators, and precedence rules decide how an expression is grouped.

| [Previous: Keep Program Values Constant](023-keep-program-values-constant.md) | [All chapters](../README.md) | [Next: Calculate with Arithmetic Operators](025-calculate-with-arithmetic-operators.md) |
| --- | :---: | ---: |

## What an operator does

An operator is a symbol that performs an operation on one or more operands. In `total = price * count;`, `=` and `*` are operators; `price` and `count` are operands.

```c
int price = 12;
int count = 3;
int total = price * count;
```

The expression `price * count` evaluates to 36, then assignment stores that result in `total`.

## Main operator groups

| Group | Examples | Typical purpose |
| --- | --- | --- |
| Arithmetic | `+`, `-`, `*`, `/`, `%` | Calculate numeric results |
| Assignment | `=`, `+=`, `-=`, `*=`, `/=` | Store or update a value |
| Comparison | `==`, `!=`, `<`, `>`, `<=`, `>=` | Compare values and produce a truth result |
| Logical | `&&`, `||`, `!` | Combine or invert truth conditions |
| Increment/decrement | `++`, `--` | Add or subtract one |
| Bitwise | `&`, `|`, `^`, `~`, `<<`, `>>` | Operate on integer bits |

This chapter introduces the groups; the next chapters practice arithmetic, assignment, comparison, and logical operators separately.

## Expressions produce values

An expression combines literals, variables, and operators and evaluates to a value.

```c
int subtotal = 80;
int shipping = 10;
int order_total = subtotal + shipping;
```

The expression `subtotal + shipping` produces 90. An expression can also appear directly in a function call:

```c
printf("Total: %d\n", subtotal + shipping);
```

## Assignment stores a value

The assignment operator `=` stores the right-hand value in the modifiable left-hand object.

```c
int score = 50;
score = score + 5;
```

After the second statement, `score` is 55. `=` means assignment, not mathematical equality. Use `==` to compare two values.

## Precedence and parentheses

When an expression has multiple operators, precedence determines which operation is grouped first. For example, multiplication groups before addition:

```c
int result = 2 + 3 * 4;
```

The result is 14. Parentheses can make the intended grouping explicit:

```c
int grouped_result = (2 + 3) * 4;
```

This result is 20. Parentheses improve readability even when you already know the rules.

## Avoid changing a value multiple times in one expression

Do not increment or modify the same scalar more than once in a single expression when the operations are unsequenced. The result can be undefined or difficult to reason about.

```c
int index = 0;
index++;
int next_index = index + 1;
```

Separate statements make the order clear and are easier to debug.

## Make operator intent readable

Compare values directly and use parentheses for multi-part conditions:

```c
int age = 20;
int has_ticket = 1;
int can_enter = (age >= 18) && (has_ticket == 1);
```

`can_enter` becomes true as an integer truth value because both comparisons are true. Later chapters use `bool` and conditions to make this pattern clearer.

## Solved review questions

1. **What are the operands in `price * count`?** `price` and `count`.
2. **Does `=` test equality?** No. It assigns a value. `==` compares values.
3. **What is the result of `2 + 3 * 4`?** 14, because multiplication groups before addition.
4. **How can you force addition before multiplication?** Add parentheses: `(2 + 3) * 4`.
5. **Why separate multiple updates to one variable into statements?** It makes evaluation order clear and avoids unsequenced side-effect problems.

## Solved exercises

1. **Calculate the total for 6 items at 9 each.** `int total = 6 * 9;` gives 54.
2. **What does `10 - 2 * 3` evaluate to?** 4.
3. **Write an expression that assigns `score + 10` back to `score`.** `score = score + 10;`.
4. **How do you compare two values for equality?** Use `left == right`.
5. **Group addition before division in `(a + b) / 2`.** The parentheses already ensure that grouping.

## Solved coding challenge: calculate a cart total

Calculate a cart total with a quantity, unit cost, and delivery fee. Use parentheses to make the business formula easy to read.

```c
#include <stdio.h>

int main(void)
{
    int unit_cost_cents = 450;
    int item_count = 3;
    int delivery_cents = 250;
    int cart_total_cents = (unit_cost_cents * item_count) + delivery_cents;

    printf("Cart total: %d cents\n", cart_total_cents);
    return 0;
}
```

The total is 1,600 cents. The parentheses show that the item subtotal is calculated before delivery is added.

| [Previous: Keep Program Values Constant](023-keep-program-values-constant.md) | [All chapters](../README.md) | [Next: Calculate with Arithmetic Operators](025-calculate-with-arithmetic-operators.md) |
| --- | :---: | ---: |

## References

- [Expressions](https://en.cppreference.com/w/c/language/expressions)
