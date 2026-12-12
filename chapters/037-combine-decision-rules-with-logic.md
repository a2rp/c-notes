# 037 - Combine Decision Rules with Logic

**Course section:** C decisions

**Prerequisites:** Chapter 028 - Combine Conditions with Logical Operators, Chapter 032 - Make a Decision with `if`, Chapter 036 - Check a Decision Inside Another Decision

**Core idea:** Real decisions often depend on multiple rules. Combine comparisons with `&&`, `||`, and `!`, group alternatives with parentheses, and separate complex policy rules into named Boolean facts.

| [Previous: Check a Decision Inside Another Decision](036-check-a-decision-inside-another-decision.md) | [All chapters](../README.md) | [Next: Apply Decisions to Everyday Rules](038-apply-decisions-to-everyday-rules.md) |
| --- | :---: | ---: |

## Require all rules with `&&`

Use `&&` when every requirement must pass:

```c
int age = 22;
int has_id = 1;
int may_register = age >= 18 && has_id;
```

The person may register because they are old enough and have identification.

## Allow alternatives with `||`

Use `||` when any one valid route is enough:

```c
int is_staff = 0;
int has_guest_pass = 1;
int may_enter = is_staff || has_guest_pass;
```

The person may enter because they have a guest pass.

## Combine AND and OR with parentheses

Suppose a learner may access a lesson if they have an active subscription, or if the lesson is free and the account is active.

```c
int has_subscription = 0;
int lesson_is_free = 1;
int account_is_active = 1;
int may_access = has_subscription ||
                 (lesson_is_free && account_is_active);
```

Parentheses make the free-lesson rule explicit. Without them, `&&` still groups before `||`, but explicit grouping is easier to verify.

## Use `!` for an excluded state

Negation can express that a state must not be present:

```c
int is_suspended = 0;
int has_permission = 1;
int may_edit = has_permission && !is_suspended;
```

The user may edit because they have permission and are not suspended.

## Let short-circuit order protect a check

If the right side only makes sense after a left-side check, put the guard first:

```c
int length = 4;
int index = 2;
int index_is_valid = length > 0 && index >= 0 && index < length;
```

For operations such as division or pointer access, ensure the left condition prevents an invalid operation on the right. Short-circuiting applies to `&&` and `||`.

## Name complicated parts

Break a long policy into meaningful facts:

```c
int payment_is_complete = 1;
int address_is_valid = 1;
int stock_is_available = 0;

int can_fulfill_order = payment_is_complete &&
                        address_is_valid &&
                        stock_is_available;
```

The result is false because stock is unavailable. Named facts make debugging and testing more direct.

## Test the boundaries of each rule

For a valid score from 0 to 100 inclusive:

```c
int score_is_valid = score >= 0 && score <= 100;
```

For values outside that range:

```c
int score_is_invalid = score < 0 || score > 100;
```

Testing values exactly at 0 and 100 helps verify that inclusive boundaries are correct.

## Solved review questions

1. **Which operator requires every condition to be true?** `&&`.
2. **Which operator accepts at least one true condition?** `||`.
3. **How do you express that a user is not suspended?** `!is_suspended`.
4. **How do parentheses help with combined logic?** They show which conditions form one group and reduce interpretation errors.
5. **Why put a guard before a risky operation in an `&&` expression?** If the guard is false, short-circuiting skips the operation on the right.

## Solved exercises

1. **Require `account_open` and `balance >= 0`.** `account_open && balance >= 0`.
2. **Allow access to an owner or a public page.** `is_owner || is_public`.
3. **Allow a discount for a member with a valid coupon.** `is_member && coupon_is_valid`.
4. **Check a value inside inclusive bounds `low` and `high`.** `value >= low && value <= high`.
5. **Reject invalid count values below zero or above capacity.** `count < 0 || count > capacity`.

## Solved coding challenge: decide whether a booking is eligible

A booking is eligible when the account is active and either the person has a membership or the requested time is publicly available.

```c
#include <stdio.h>

int main(void)
{
    int account_active = 1;
    int has_membership = 0;
    int time_is_public = 1;

    int access_route_available = has_membership || time_is_public;
    int booking_is_eligible = account_active && access_route_available;

    printf("Booking eligible: %s\n",
           booking_is_eligible ? "yes" : "no");
    return 0;
}
```

The booking is eligible. The named intermediate value shows the two alternative access routes separately from the active-account requirement.

| [Previous: Check a Decision Inside Another Decision](036-check-a-decision-inside-another-decision.md) | [All chapters](../README.md) | [Next: Apply Decisions to Everyday Rules](038-apply-decisions-to-everyday-rules.md) |
| --- | :---: | ---: |

## References

- [Logical operators](https://en.cppreference.com/w/c/language/operator_logical)
