# 029 - Read Operator Precedence Clearly

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 024 - Use Operators to Build Expressions, Chapter 025 - Calculate with Arithmetic Operators, Chapter 027 - Compare Values, Chapter 028 - Combine Conditions with Logical Operators

**Core idea:** Operator precedence determines how an expression is grouped, and associativity determines grouping when operators share a precedence level. Parentheses are the clearest way to communicate the intended calculation.

| [Previous: Combine Conditions with Logical Operators](028-combine-conditions-with-logical-operators.md) | [All chapters](../README.md) | [Next: Represent True and False](030-represent-true-and-false.md) |
| --- | :---: | ---: |

## Precedence changes grouping

Multiplication has higher precedence than addition, so it groups first:

```c
int first = 4 + 5 * 2;      /* 14 */
int second = (4 + 5) * 2;   /* 18 */
```

The parentheses in `second` explicitly change the grouping.

## A useful precedence guide

The table below lists common operator groups from higher precedence to lower precedence. Operators on the same row share a precedence level. This is a learning guide, not a reason to write dense expressions.

| Operators | Group | Usual associativity |
| --- | --- | --- |
| `()`, `[]`, postfix `++`, postfix `--` | Function call, indexing, postfix | Left to right |
| Prefix `++`, prefix `--`, unary `+`, unary `-`, `!`, casts, `sizeof` | Unary | Right to left |
| `*`, `/`, `%` | Multiplication, division, remainder | Left to right |
| `+`, `-` | Addition, subtraction | Left to right |
| `<`, `<=`, `>`, `>=` | Relational comparison | Left to right |
| `==`, `!=` | Equality comparison | Left to right |
| `&&` | Logical AND | Left to right |
| `||` | Logical OR | Left to right |
| `?:` | Conditional | Right to left |
| `=`, `+=`, `-=`, `*=`, `/=`, `%=` | Assignment | Right to left |
| `,` | Comma | Left to right |

Bitwise operators have additional precedence levels between equality and logical operators. Parenthesize bitwise expressions when combining them with comparisons or logical conditions.

## Associativity is not evaluation order

Left associativity groups a chain such as subtraction from the left:

```c
int result = 20 - 5 - 3;
```

It groups as `(20 - 5) - 3`, giving 12. Associativity tells you how the operators are grouped; it does not generally specify the order in which all operands are evaluated. Avoid expressions with multiple unsequenced side effects.

Assignment associates from the right:

```c
int a;
int b;
int c;
a = b = c = 7;
```

All three variables become 7. Although valid, separate assignments can be easier for beginners to read.

## Use parentheses around compound conditions

Precedence makes `&&` group before `||`, but parentheses make policy rules explicit:

```c
int can_view = is_owner || (is_public && account_is_active);
```

This grants access to an owner, or to an active account when the item is public. The grouping should match the actual requirement.

## Avoid chained comparisons

Mathematical notation such as `1 < value < 10` does not mean what it means in ordinary algebra. C evaluates the first comparison to 0 or 1, then compares that result with 10.

```c
int value = 5;
int wrong = 1 < value < 10;
int correct = (value > 1) && (value < 10);
```

Use two comparisons joined by `&&` for a range check.

## Prefer simple expressions

Even when a precedence rule is familiar, parentheses reduce mental effort:

```c
int is_in_range = (value >= lower_bound) && (value <= upper_bound);
double average = (first + second) / 2.0;
```

Avoid clever expressions that depend on remembering many precedence levels. Clear code is easier to review and debug.

## Solved review questions

1. **What is `4 + 5 * 2`?** 14, because multiplication groups before addition.
2. **How does `20 - 5 - 3` group?** `(20 - 5) - 3`, because subtraction is left-associative.
3. **Which direction does assignment group?** Right to left.
4. **Does associativity tell you the evaluation order of every operand?** No. It describes grouping; evaluation order is a separate language rule.
5. **Why is `1 < value < 10` incorrect for a range test?** The first comparison produces 0 or 1, then that result is compared with 10.

## Solved exercises

1. **Add before multiplying 6 by a grouped sum of 2 and 3.** `6 * (2 + 3)` gives 30.
2. **How does `18 / 3 * 2` group?** `(18 / 3) * 2`, giving 12.
3. **Write a correct condition for `score` from 50 through 100 inclusive.** `(score >= 50) && (score <= 100)`.
4. **What is the value of `int x = 2 + 3 * 4;`?** 14.
5. **Make the intent clear in a condition that accepts a manager or an active member.** `is_manager || (is_member && is_active)`.

## Solved coding challenge: calculate eligibility with readable grouping

An applicant qualifies when they meet the age and score requirements, or when a mentor has approved an exception.

```c
#include <stdio.h>

int main(void)
{
    int age = 17;
    int score = 92;
    int mentor_approved = 1;
    int meets_standard = (age >= 18) && (score >= 70);
    int eligible = meets_standard || (mentor_approved != 0);

    printf("Eligible: %s\n", eligible ? "yes" : "no");
    return 0;
}
```

The applicant is eligible because the mentor approved the exception. Named intermediate values and parentheses make the rule straightforward to review.

| [Previous: Combine Conditions with Logical Operators](028-combine-conditions-with-logical-operators.md) | [All chapters](../README.md) | [Next: Represent True and False](030-represent-true-and-false.md) |
| --- | :---: | ---: |

## References

- [Operator precedence](https://en.cppreference.com/w/c/language/operator_precedence)
