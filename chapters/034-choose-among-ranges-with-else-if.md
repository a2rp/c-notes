# 034 - Choose Among Ranges with `else if`

**Course section:** C decisions

**Prerequisites:** Chapter 032 - Make a Decision with `if`, Chapter 033 - Add an Alternative with `else`

**Core idea:** An `else if` chain checks several conditions in order and runs the first matching branch. Put the most appropriate tests in sequence and finish with `else` when a fallback is needed.

| [Previous: Add an Alternative with `else`](033-add-an-alternative-with-else.md) | [All chapters](../README.md) | [Next: Shorten a Simple Choice](035-shorten-a-simple-choice.md) |
| --- | :---: | ---: |

## Build an `else if` chain

```c
#include <stdio.h>

int main(void)
{
    int score = 84;

    if (score >= 90) {
        puts("Grade A");
    } else if (score >= 80) {
        puts("Grade B");
    } else if (score >= 70) {
        puts("Grade C");
    } else {
        puts("Keep practicing");
    }

    return 0;
}
```

The program prints `Grade B`. Once a condition is true, later conditions are skipped.

## Order conditions carefully

In a range classification, check higher thresholds before lower ones. If `score >= 60` comes first, every higher score also matches it and later grade branches become unreachable.

```c
if (score >= 90) {
    puts("Excellent");
} else if (score >= 60) {
    puts("Pass");
} else {
    puts("Not passed");
}
```

The order is part of the logic, not merely formatting.

## Include explicit bounds when needed

Some rules need inclusive upper and lower boundaries:

```c
if (temperature < 0) {
    puts("Freezing range");
} else if (temperature <= 20) {
    puts("Cool range");
} else {
    puts("Warm range");
}
```

Here zero belongs to the cool range, and 20 also belongs to the cool range. State boundaries in plain language before writing the conditions.

## Remember that only the first match runs

An `else if` chain represents mutually exclusive choices. If several independent actions may all be needed, use separate `if` statements instead.

```c
if (has_email) {
    puts("Email notice available");
}
if (has_text_number) {
    puts("Text notice available");
}
```

These are independent checks. A chain would stop after the first true condition.

## Validate before classifying

If inputs can be outside the valid domain, reject them before classifying:

```c
if (score < 0 || score > 100) {
    puts("Invalid score");
} else if (score >= 60) {
    puts("Pass");
} else {
    puts("Try again");
}
```

This keeps invalid data from being mistaken for a valid classification.

## Solved review questions

1. **Which branch runs in an `else if` chain?** The first branch whose condition is true.
2. **What happens when no condition is true and there is an `else`?** The `else` branch runs.
3. **Why check a high score threshold before a low one?** A lower threshold could otherwise capture all higher scores first.
4. **When should separate `if` statements be used instead of an `else if` chain?** When multiple independent actions can all apply.
5. **Where should an invalid score check go?** Before the valid score classification branches.

## Solved exercises

1. **Classify `score >= 90` as Gold, `score >= 70` as Silver, otherwise Bronze.** Check 90 first, then 70, then use `else` for Bronze.
2. **What category does 70 get in that rule?** Silver, because the second condition includes 70.
3. **What category does 90 get?** Gold, because the first matching condition runs.
4. **Can two branches in one `if`/`else if` chain both run?** No.
5. **How can you allow a score from 0 through 100 before classification?** First reject `score < 0 || score > 100`.

## Solved coding challenge: choose a shipping label

Classify a package based on its weight in kilograms: up to 1 is Light, up to 5 is Standard, and above 5 is Heavy. Reject negative weights.

```c
#include <stdio.h>

int main(void)
{
    double weight_kg = 3.2;

    if (weight_kg < 0.0) {
        puts("Invalid package weight");
    } else if (weight_kg <= 1.0) {
        puts("Light shipping");
    } else if (weight_kg <= 5.0) {
        puts("Standard shipping");
    } else {
        puts("Heavy shipping");
    }

    return 0;
}
```

The result is `Standard shipping`. The thresholds are tested in ascending order after invalid data is rejected.

| [Previous: Add an Alternative with `else`](033-add-an-alternative-with-else.md) | [All chapters](../README.md) | [Next: Shorten a Simple Choice](035-shorten-a-simple-choice.md) |
| --- | :---: | ---: |

## References

- [if statement](https://en.cppreference.com/w/c/language/if)
