# 039 - Select a Named Option with `switch`

**Course section:** C decisions

**Prerequisites:** Chapter 032 - Make a Decision with `if`, Chapter 034 - Choose Among Ranges with `else if`, Chapter 038 - Apply Decisions to Everyday Rules

**Core idea:** A `switch` statement selects among constant integral case values. Use `break` to leave a case after it runs and `default` for an unmatched value.

| [Previous: Apply Decisions to Everyday Rules](038-apply-decisions-to-everyday-rules.md) | [All chapters](../README.md) | [Next: Repeat a Task with `while`](040-repeat-a-task-with-while.md) |
| --- | :---: | ---: |

## Match one option with `switch`

```c
#include <stdio.h>

int main(void)
{
    int menu_choice = 2;

    switch (menu_choice) {
        case 1:
            puts("Open profile");
            break;
        case 2:
            puts("Open settings");
            break;
        case 3:
            puts("Show help");
            break;
        default:
            puts("Unknown option");
            break;
    }

    return 0;
}
```

The program prints `Open settings`. The expression is evaluated and control jumps to the matching `case` label.

## Use constant integral case labels

The `switch` controlling expression must have an integer type, including an enumeration type. Each `case` label must be an integer constant expression, and case values must be distinct.

```c
enum Direction {
    DIRECTION_NORTH = 1,
    DIRECTION_EAST = 2,
    DIRECTION_SOUTH = 3,
    DIRECTION_WEST = 4
};

enum Direction direction = DIRECTION_EAST;
```

An enum works well with `switch` because its named choices are integer constants.

## Why `break` matters

Without `break`, execution continues into the following case bodies. This behavior is called fallthrough.

```c
switch (letter) {
    case 'A':
        puts("Top grade");
        break;
    case 'B':
        puts("Good grade");
        break;
    default:
        puts("Other grade");
        break;
}
```

Use an intentional fallthrough only when it is clearly documented and supported by the compiler or project style. Most beginner cases should end with `break`.

## Group multiple labels for one action

Place consecutive case labels before the shared body:

```c
switch (day_number) {
    case 6:
    case 7:
        puts("Weekend");
        break;
    default:
        puts("Weekday or invalid day");
        break;
}
```

Both 6 and 7 use the same action. This is intentional fallthrough across empty case labels.

## Use `default` as the fallback

The `default` label runs when no case value matches. It is optional, but it is useful for invalid or unexpected input. Validate values separately if the program needs to distinguish different invalid states.

## Choose between `switch` and `if`

Use `switch` for discrete exact choices such as menu numbers, enum values, or character commands. Use `if`/`else if` for ranges and compound conditions such as `score >= 80` or `temperature < 0`.

## Solved review questions

1. **Which values can be used as case labels?** Distinct integer constant expressions.
2. **What does `break` do inside a switch case?** It exits the switch statement.
3. **What happens without `break`?** Execution may fall through into following case bodies.
4. **What does `default` handle?** A controlling value that matches no case label.
5. **Should a score range normally use `switch`?** No. `if`/`else if` expresses ranges more directly.

## Solved exercises

1. **Add a case for menu option 4 that prints `Sign out`.** Add `case 4: puts("Sign out"); break;`.
2. **How can cases `y` and `Y` share one message?** Stack `case 'y':` and `case 'Y':` before one body.
3. **What happens if no case matches and there is no `default`?** The switch body is skipped.
4. **Can two `case` labels have the same value?** No. Case values must be unique.
5. **Choose `switch` or `if` for temperature below zero, from zero to 20, and above 20.** Use `if`/`else if` because the rules are ranges.

## Solved coding challenge: build a unit menu

Select a conversion description based on a numeric menu choice.

```c
#include <stdio.h>

int main(void)
{
    int choice = 2;

    switch (choice) {
        case 1:
            puts("Convert kilometers to meters");
            break;
        case 2:
            puts("Convert hours to minutes");
            break;
        case 3:
            puts("Convert kilograms to grams");
            break;
        default:
            puts("Choose option 1, 2, or 3");
            break;
    }

    return 0;
}
```

The output is `Convert hours to minutes`. Each valid choice is separate, and the default branch handles any other value.

| [Previous: Apply Decisions to Everyday Rules](038-apply-decisions-to-everyday-rules.md) | [All chapters](../README.md) | [Next: Repeat a Task with `while`](040-repeat-a-task-with-while.md) |
| --- | :---: | ---: |

## References

- [switch statement](https://en.cppreference.com/w/c/language/switch)
