# 031 - Use Boolean Values in Everyday Logic

**Course section:** C operators and Boolean logic

**Prerequisites:** Chapter 028 - Combine Conditions with Logical Operators, Chapter 030 - Represent True and False

**Core idea:** Boolean values model yes-or-no facts in a program. Clear Boolean names and carefully grouped conditions turn everyday rules into code that is easier to test and maintain.

| [Previous: Represent True and False](030-represent-true-and-false.md) | [All chapters](../README.md) | [Next: Make a Decision with `if`](032-make-a-decision-with-if.md) |
| --- | :---: | ---: |

## Model eligibility as named facts

Suppose a person can borrow an item only when their account is active and they have no overdue items.

```c
#include <stdbool.h>

bool account_is_active = true;
bool has_overdue_items = false;
bool can_borrow = account_is_active && !has_overdue_items;
```

`can_borrow` is true. Named facts make the rule easier to understand than a collection of unexplained numeric flags.

## Model more than one valid path

A package may qualify for free delivery if its cost reaches a threshold or the customer has a membership.

```c
double order_total = 42.50;
bool is_member = false;
bool qualifies_for_free_delivery = (order_total >= 40.0) || is_member;
```

The result is true because the order total meets the threshold. Parentheses show the intended comparison.

## Combine state and numeric checks

An appointment can be booked when the time slot is open and the requested party size is valid.

```c
#include <stdbool.h>

bool slot_is_open = true;
int party_size = 4;
int maximum_party_size = 6;
bool can_book = slot_is_open &&
                party_size > 0 &&
                party_size <= maximum_party_size;
```

The expression only becomes true if all requirements are satisfied.

## Turn a Boolean into readable output

Boolean values are often displayed as words for people:

```c
printf("Booking status: %s\n", can_book ? "available" : "unavailable");
```

This prints `available` when `can_book` is true and `unavailable` otherwise.

## Check edge cases deliberately

Rules often have boundaries. If a discount applies to orders of at least 40, then an order of exactly 40 qualifies. If an age limit excludes people younger than 18, then age 18 qualifies.

```c
bool gets_discount = order_total >= 40.0;
bool is_adult = age >= 18;
```

Write the rule in plain language first. Then choose inclusive or exclusive comparisons that match it.

## Prefer named intermediate results for complex rules

Instead of one long expression, name meaningful parts:

```c
bool is_old_enough = age >= 18;
bool has_valid_pass = pass_is_valid && !pass_is_expired;
bool may_enter = is_old_enough && has_valid_pass;
```

This makes each part independently reviewable and easier to print during debugging.

## Solved review questions

1. **What does `active && !suspended` mean?** The item is active and is not suspended.
2. **When does `amount >= 40 || member` become true?** When either the amount reaches 40 or membership is true, or both.
3. **Why name intermediate Boolean values?** It explains the policy and helps isolate errors.
4. **Does `>= 40` include exactly 40?** Yes.
5. **How can a Boolean be shown as a word?** Use a conditional expression such as `condition ? "yes" : "no"`.

## Solved exercises

1. **A user may edit when signed in and an editor.** `bool can_edit = is_signed_in && is_editor;`.
2. **A visitor may proceed if verified or staff.** `bool may_proceed = is_verified || is_staff;`.
3. **A machine may run when powered and not in maintenance.** `bool may_run = is_powered && !is_in_maintenance;`.
4. **A free item is available when stock is positive.** `bool is_available = stock > 0;`.
5. **What should you clarify before coding an age cutoff?** Whether the boundary age is included, then use `>=` or `>` to match the rule.

## Solved coding challenge: decide whether a learner can submit

A learner can submit when they are signed in, all required questions are answered, and either the deadline has not passed or an extension is active.

```c
#include <stdbool.h>
#include <stdio.h>

int main(void)
{
    bool signed_in = true;
    bool answers_complete = true;
    bool deadline_passed = true;
    bool extension_active = true;

    bool time_allowed = !deadline_passed || extension_active;
    bool can_submit = signed_in && answers_complete && time_allowed;

    printf("Can submit: %s\n", can_submit ? "yes" : "no");
    return 0;
}
```

The learner can submit because the active extension allows the late submission, and the other requirements are satisfied.

| [Previous: Represent True and False](030-represent-true-and-false.md) | [All chapters](../README.md) | [Next: Make a Decision with `if`](032-make-a-decision-with-if.md) |
| --- | :---: | ---: |

## References

- [Boolean type](https://en.cppreference.com/w/c/language/arithmetic_types#Boolean_type)
