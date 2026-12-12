# 005 - Organize Instructions as C Statements

**Course section:** C foundations

**Prerequisites:** Chapter 004 - Read and Write Basic C Syntax

**Core idea:** Statements perform actions or control execution. Declarations introduce names and types. A function body combines declarations and statements inside a compound block.

| [Previous: Read and Write Basic C Syntax](004-read-and-write-basic-c-syntax.md) | [All chapters](../README.md) | [Next: Print Program Output](006-print-program-output.md) |
| --- | :---: | ---: |

## Declaration and statement are different

A declaration introduces an identifier and its type:

```c
int score = 0;
```

An expression statement evaluates an expression for its effect. This assignment changes the value of `score`:

```c
score = score + 5;
```

In C terminology, declarations and statements are different kinds of block items. Both can appear in a function body.

## Statements run in sequence

Unless control flow changes, statements run from top to bottom:

```c
int start = 4;
int bonus = 3;
int total = start + bonus;
printf("Total: %d\n", total);
```

The first two lines declare values. The third computes and stores another value. The function call prints the result.

## Blocks group work

A compound statement, also called a block, is a pair of braces containing declarations and statements:

```c
{
    int subtotal = 12;
    subtotal = subtotal + 3;
    printf("Subtotal: %d\n", subtotal);
}
```

The block groups those instructions. Later chapters show blocks controlled by conditions and loops.

## An empty statement is still a statement

A lone semicolon is a null statement. It performs no action:

```c
;
```

It is valid syntax, but an accidental semicolon after a control statement can change program behavior. Avoid writing one unless a construct specifically needs an empty body.

## C has statement categories

As the course progresses, you will meet several statement forms:

- Expression statements, such as `count = count + 1;`.
- Compound statements, written with `{` and `}`.
- Selection statements, such as `if` and `switch`.
- Iteration statements, such as `while`, `do`, and `for`.
- Jump statements, such as `break`, `continue`, and `return`.

You do not need to memorize the categories yet. Recognize that statements can either perform an action or control which statement runs next.

## Solved review questions

1. **Does `int count = 0;` declare a variable or perform an assignment statement?** It is a declaration with an initializer.
2. **What does `count = count + 1;` do?** It evaluates an expression and stores the resulting value in `count`.
3. **What is a compound statement?** A block of declarations and statements enclosed in braces.
4. **What does a null statement do?** Nothing. It is written as a semicolon by itself.
5. **Name one statement that can control which code runs next.** `if`, `switch`, a loop, `break`, `continue`, or `return` are examples.

## Solved exercises

1. **Identify the declaration:** `double rate = 1.5;`. It declares `rate` as a `double` and initializes it.
2. **Identify the expression statement:** `rate = rate * 2.0;`. It updates the existing variable.
3. **What does `{ int value = 4; value++; }` group?** A declaration and a statement in one compound block.
4. **Why can `if (ready);` be a bug?** The semicolon becomes the controlled empty statement, so a following statement is not controlled by that `if`.

## Solved coding challenge: describe a three-step calculation

Write declarations and statements that calculate the cost of three identical items:

```c
#include <stdio.h>

int main(void)
{
    int price_cents = 275;
    int quantity = 3;
    int total_cents = price_cents * quantity;

    printf("Price per item: %d cents\n", price_cents);
    printf("Quantity: %d\n", quantity);
    printf("Total: %d cents\n", total_cents);
    return 0;
}
```

The first two block items are declarations. The `printf` calls and `return` are statements. The output reports a total of `825` cents.

| [Previous: Read and Write Basic C Syntax](004-read-and-write-basic-c-syntax.md) | [All chapters](../README.md) | [Next: Print Program Output](006-print-program-output.md) |
| --- | :---: | ---: |

## References

- [Statements](https://en.cppreference.com/w/c/language/statements)
