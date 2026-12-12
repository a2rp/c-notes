# 033 - Add an Alternative with `else`

**Course section:** C decisions

**Prerequisites:** Chapter 032 - Make a Decision with `if`

**Core idea:** An `else` block runs when its matching `if` condition is false. Use it when a program must choose between two mutually exclusive outcomes.

| [Previous: Make a Decision with `if`](032-make-a-decision-with-if.md) | [All chapters](../README.md) | [Next: Choose Among Ranges with `else if`](034-choose-among-ranges-with-else-if.md) |
| --- | :---: | ---: |

## Pair `if` with `else`

```c
#include <stdio.h>

int main(void)
{
    int balance = 40;
    int price = 55;

    if (balance >= price) {
        puts("Purchase approved.");
    } else {
        puts("Not enough balance.");
    }

    return 0;
}
```

Exactly one branch runs. Here the `else` branch runs because 40 is less than 55.

## Keep the branches readable

Braces group all statements for each outcome:

```c
if (is_connected) {
    puts("Online");
    puts("Sync can continue");
} else {
    puts("Offline");
    puts("Changes will wait");
}
```

The `else` belongs to the closest unmatched `if`. Braces prevent ambiguity and make the relationship clear.

## Use `else` for a default outcome

The `else` branch can handle all cases not covered by the `if` condition:

```c
if (temperature < 0) {
    puts("Below freezing");
} else {
    puts("At or above freezing");
}
```

The second message includes the exact boundary value 0 because the condition uses `< 0`.

## Compare a value once

For two outcomes, a direct `if`/`else` expresses the decision clearly:

```c
if (is_member) {
    puts("Member price applies");
} else {
    puts("Standard price applies");
}
```

Avoid repeating the same condition in an `else if` when there are only two outcomes.

## Solved review questions

1. **When does `else` run?** When its paired `if` condition is false.
2. **Can both branches of an `if`/`else` run in one execution?** No. Exactly one branch runs.
3. **What is a useful role for `else`?** A default outcome for cases not handled by the `if` condition.
4. **In `if (value < 0) ... else ...`, where does zero go?** The `else` branch.
5. **Why use braces?** They clearly group statements and prevent errors as code changes.

## Solved exercises

1. **Print `Pass` if `score >= 60`, otherwise `Try again`.** Use `if (score >= 60) { puts("Pass"); } else { puts("Try again"); }`.
2. **Print `Positive` for `number > 0`, otherwise `Zero or negative`.** Use an `if` with that condition and an `else` for the second message.
3. **Does an `else` require a condition?** No. It is the fallback branch.
4. **For `if (stock != 0)`, which condition reaches `else`?** `stock == 0`.
5. **Should a binary decision use two independent `if` statements if only one outcome should happen?** `if`/`else` is clearer and ensures one branch is selected.

## Solved coding challenge: check a seat request

Approve a reservation when the requested seat count is within capacity and positive. Otherwise display a useful message.

```c
#include <stdio.h>

int main(void)
{
    int requested_seats = 3;
    int available_seats = 4;

    if (requested_seats > 0 && requested_seats <= available_seats) {
        printf("Reserved %d seat(s).\n", requested_seats);
    } else {
        puts("The requested number of seats is not available.");
    }

    return 0;
}
```

The request is approved because it is positive and no greater than the available count. If either requirement fails, the `else` message is printed.

| [Previous: Make a Decision with `if`](032-make-a-decision-with-if.md) | [All chapters](../README.md) | [Next: Choose Among Ranges with `else if`](034-choose-among-ranges-with-else-if.md) |
| --- | :---: | ---: |

## References

- [if statement](https://en.cppreference.com/w/c/language/if)
