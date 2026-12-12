# 030 - Represent True and False

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 027 - Compare Values, Chapter 028 - Combine Conditions with Logical Operators

**Core idea:** C conditions treat zero as false and nonzero as true. Include `<stdbool.h>` to use the clear `bool`, `true`, and `false` names for values that represent state.

| [Previous: Read Operator Precedence Clearly](029-read-operator-precedence-clearly.md) | [All chapters](../README.md) | [Next: Use Boolean Values in Everyday Logic](031-use-boolean-values-in-everyday-logic.md) |
| --- | :---: | ---: |

## Include the Boolean definitions

The `<stdbool.h>` header defines `bool` as a convenient Boolean type name and provides `true` and `false` constants.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    bool is_connected = true;
    bool has_message = false;

    printf("Connected: %d\n", is_connected);
    printf("Has message: %d\n", has_message);
    return 0;
}
```

Printing the values as integers displays 1 for true and 0 for false. If you want words, use a conditional expression or an `if` statement.

## C truth values

In a condition, integer zero is false and any nonzero value is true. Comparisons and logical operators produce an `int` value of 0 or 1.

```c
int retry_count = 3;
if (retry_count) {
    puts("A retry is available.");
}
```

This is valid C, but an explicit comparison can make the meaning clearer when the variable is not Boolean by intent:

```c
if (retry_count > 0) {
    puts("A retry is available.");
}
```

## Store the result of a comparison

A comparison can initialize a Boolean variable:

```c
#include <stdbool.h>

int temperature = 24;
bool is_warm = temperature >= 20;
```

The comparison result is converted to `bool`, making `is_warm` true.

## Display a Boolean as a word

The conditional operator can select readable output:

```c
printf("Door: %s\n", is_locked ? "locked" : "unlocked");
```

The expression before `?` is checked. If true, the first string is selected; otherwise the second string is selected.

## Use Boolean names that describe a state

Names such as `is_ready`, `has_access`, and `can_continue` make conditions easier to read. Avoid names whose meaning is unclear, such as `flag1`.

```c
bool has_permission = true;
bool session_expired = false;
bool can_edit = has_permission && !session_expired;
```

The final value is true because permission exists and the session has not expired.

## Solved review questions

1. **Which header provides `bool`, `true`, and `false`?** `<stdbool.h>`.
2. **What truth value does integer zero represent in a condition?** False.
3. **What truth value does integer `-2` represent in a condition?** True, because any nonzero scalar value is true.
4. **What integer values do `true` and `false` commonly produce when printed with `%d`?** 1 and 0.
5. **Why are descriptive Boolean variable names useful?** They let the condition read like a statement of intent.

## Solved exercises

1. **Declare that a printer is ready.** `bool printer_is_ready = true;` after including `<stdbool.h>`.
2. **Store whether `score` is at least 60.** `bool passed = score >= 60;`.
3. **Print the word `yes` or `no` for `has_key`.** `printf("%s\n", has_key ? "yes" : "no");`.
4. **Is integer `-1` false in an `if` condition?** No. It is nonzero and therefore true.
5. **Make `can_submit` true only if `form_valid` and `user_signed_in` are both true.** `bool can_submit = form_valid && user_signed_in;`.

## Solved coding challenge: determine whether a task can start

Use named Boolean state values and print a readable result.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    bool connection_ready = true;
    bool has_required_data = true;
    bool maintenance_mode = false;
    bool can_start = connection_ready && has_required_data && !maintenance_mode;

    printf("Task can start: %s\n", can_start ? "yes" : "no");
    return 0;
}
```

The output is `Task can start: yes`. Each state has a descriptive name, and `!maintenance_mode` clearly excludes maintenance mode.

| [Previous: Read Operator Precedence Clearly](029-read-operator-precedence-clearly.md) | [All chapters](../README.md) | [Next: Use Boolean Values in Everyday Logic](031-use-boolean-values-in-everyday-logic.md) |
| --- | :---: | ---: |

## References

- [Boolean type](https://en.cppreference.com/w/c/language/arithmetic_types#Boolean_type)
