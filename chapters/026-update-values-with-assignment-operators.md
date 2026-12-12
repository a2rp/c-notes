# 026 - Update Values with Assignment Operators

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 011 - Update a Variable's Value, Chapter 024 - Use Operators to Build Expressions, Chapter 025 - Calculate with Arithmetic Operators

**Core idea:** Assignment operators store a value in a modifiable object. Compound assignment operators combine an operation with assignment, which is useful for updating counters and totals.

| [Previous: Calculate with Arithmetic Operators](025-calculate-with-arithmetic-operators.md) | [All chapters](../README.md) | [Next: Compare Values](027-compare-values.md) |
| --- | :---: | ---: |

## Use simple assignment

The `=` operator assigns the value of the right-hand expression to the modifiable object on the left.

```c
int score = 20;
score = 35;
```

After the second line, `score` is 35. The left side must be a modifiable object, such as a non-const variable.

## Add and subtract from a value

The compound operators `+=` and `-=` add or subtract from an existing value:

```c
int points = 10;
points += 4;  /* points is now 14 */
points -= 3;  /* points is now 11 */
```

`points += 4` is a concise form of `points = points + 4`.

## Multiply, divide, and take a remainder

Other compound assignment operators include `*=`, `/=`, and `%=`:

```c
int value = 12;
value *= 3;  /* 36 */
value /= 4;  /* 9 */
value %= 7;  /* 2 */
```

The right operand of `%=` must be an integer, and the divisor must not be zero. Integer `/=` follows integer division rules.

## Use bitwise compound assignment

C also has `&=`, `|=`, `^=`, `<<=`, and `>>=` for bitwise operations on integer types. These operators manipulate integer bits, and should not be confused with logical `&&` and `||`.

```c
unsigned int permission_flags = 0U;
permission_flags |= 1U; /* Set the bit represented by 1U. */
```

Bitwise operators are most useful when a program is intentionally working with masks, flags, or low-level data formats.

## Compound assignment evaluates its left operand once

For a simple variable, the shorthand is easy to read. It also differs from blindly repeating a complex left expression because the left operand is evaluated only once.

```c
int totals[3] = {0, 0, 0};
int index = 1;
totals[index++] += 5;
```

The array element at the original index 1 becomes 5, then `index` advances to 2. Keep side effects simple and separate when they make the statement hard to follow.

## Watch for type conversion and overflow

Compound assignment converts the result back to the left operand's type. A narrowing conversion can lose information, and signed integer overflow is undefined behavior.

```c
int count = 7;
count += 2.9; /* The result is converted back to int. */
```

The computed value is converted to `int`, producing 9 for this example. Enable compiler warnings and avoid mixing types unintentionally.

## Solved review questions

1. **What does `count += 3` mean?** Add 3 to the current `count` value and store the result in `count`.
2. **What is `value` after `value = 8; value *= 2; value -= 5;`?** 11.
3. **What does `/=` do with integer operands?** It performs integer division and stores the integer result.
4. **Can `%=` use a floating-point divisor?** No, it requires integer operands.
5. **Why check whether `x += amount` can overflow?** Signed overflow is undefined behavior.

## Solved exercises

1. **Increase a counter by one using compound assignment.** `counter += 1;`.
2. **Reduce a balance by 25.** `balance -= 25;`.
3. **Triple a multiplier using compound assignment.** `multiplier *= 3;`.
4. **What is `total` after `int total = 17; total %= 5;`?** 2.
5. **Name the compound operator used to set a bit in an unsigned flags value.** `|=`.

## Solved coding challenge: maintain a points total

Update a player's score through a sequence of earned and lost points.

```c
#include <stdio.h>

int main(void)
{
    int score = 40;
    score += 15;
    score -= 6;
    score *= 2;

    printf("Final score: %d\n", score);
    return 0;
}
```

The score becomes 98. Each operation clearly updates the existing value. A real scoring system would define whether negative scores or exceeding a maximum are allowed.

| [Previous: Calculate with Arithmetic Operators](025-calculate-with-arithmetic-operators.md) | [All chapters](../README.md) | [Next: Compare Values](027-compare-values.md) |
| --- | :---: | ---: |

## References

- [Assignment operators](https://en.cppreference.com/w/c/language/operator_assignment)
