# 036 - Check a Decision Inside Another Decision

**Course section:** C decisions

**Prerequisites:** Chapter 032 - Make a Decision with `if`, Chapter 033 - Add an Alternative with `else`, Chapter 028 - Combine Conditions with Logical Operators

**Core idea:** A nested `if` places one decision inside another decision's block. Nesting can express dependent checks, but combined conditions or early exits may be clearer when the logic grows.

| [Previous: Shorten a Simple Choice](035-shorten-a-simple-choice.md) | [All chapters](../README.md) | [Next: Combine Decision Rules with Logic](037-combine-decision-rules-with-logic.md) |
| --- | :---: | ---: |

## Write an `if` inside another `if`

```c
#include <stdio.h>

int main(void)
{
    int is_signed_in = 1;
    int is_admin = 1;

    if (is_signed_in) {
        if (is_admin) {
            puts("Admin tools are available.");
        }
    }

    return 0;
}
```

The inner check only runs when the outer condition is true. Indentation makes the relationship visible.

## Add an alternative to the inner decision

```c
if (is_signed_in) {
    if (is_admin) {
        puts("Admin view");
    } else {
        puts("Standard signed-in view");
    }
} else {
    puts("Please sign in");
}
```

Each `else` matches the nearest unmatched `if`. Braces and consistent indentation help prevent attaching an `else` to the wrong decision.

## Simplify dependent checks when possible

If the inner branch only needs to run when both conditions are true, a logical expression may be shorter:

```c
if (is_signed_in && is_admin) {
    puts("Admin tools are available.");
}
```

This is equivalent for this simple case. Use nesting when the outer decision has its own actions or when the inner step should only be considered after the outer step.

## Use early exits for validation

Functions sometimes return early when an outer requirement fails. This can avoid deeply nested blocks:

```c
int can_open_admin_panel(int is_signed_in, int is_admin)
{
    if (!is_signed_in) {
        return 0;
    }
    if (!is_admin) {
        return 0;
    }
    return 1;
}
```

Each rejection is handled before the success result. This style is often easier to extend with more validation checks.

## Keep nesting shallow

Too many nested levels make control flow hard to follow. Consider named helper functions, combined conditions, or early returns when indentation grows too deep.

```c
if (account_is_active && has_permission && !is_suspended) {
    perform_action();
}
```

For a very long condition, split it into named Boolean values so each rule can be read and tested independently.

## Solved review questions

1. **When does the inner `if` run?** Only when program control reaches it, which may depend on the outer branch.
2. **Which `if` does an `else` match?** The closest previous unmatched `if`.
3. **How can two simple nested checks be shortened?** Join their conditions with `&&` when the behavior is equivalent.
4. **What can replace excessive nesting in a function?** Helper functions, combined conditions, or early returns.
5. **Why indent nested blocks consistently?** It visually communicates which decision controls each statement.

## Solved exercises

1. **Check `is_open` and then `has_key`.** Place `if (has_key)` inside the block for `if (is_open)`.
2. **Combine those checks when only the innermost action matters.** `if (is_open && has_key) { ... }`.
3. **What should an outer `else` represent in a sign-in flow?** The outcome when the sign-in condition is false.
4. **Why use an early return for failed validation?** It keeps later success logic outside extra indentation.
5. **What is a sign that nesting should be simplified?** The code becomes difficult to scan or contains many indentation levels.

## Solved coding challenge: authorize a protected action

First check that the user is signed in, then check whether they have the required permission.

```c
#include <stdio.h>

int main(void)
{
    int is_signed_in = 1;
    int can_manage = 0;

    if (!is_signed_in) {
        puts("Sign in first.");
    } else if (can_manage) {
        puts("Action approved.");
    } else {
        puts("You do not have management access.");
    }

    return 0;
}
```

The program prints that management access is missing. The second permission decision is only reached after the sign-in check passes.

| [Previous: Shorten a Simple Choice](035-shorten-a-simple-choice.md) | [All chapters](../README.md) | [Next: Combine Decision Rules with Logic](037-combine-decision-rules-with-logic.md) |
| --- | :---: | ---: |

## References

- [if statement](https://en.cppreference.com/w/c/language/if)
