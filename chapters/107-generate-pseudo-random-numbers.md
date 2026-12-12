# 107 - Generate Pseudo-Random Numbers

**Course section:** C tools and language features

**Prerequisites:** Chapter 032 - Choose a Branch with Conditions, Chapter 046 - Repeat Work with Loops

**Core idea:** The standard `rand` function produces a repeatable pseudo-random sequence. Seed it once with `srand`; use it for simple simulations, never for security-sensitive secrets.

| [Previous: Work with Calendar Date and Time](106-work-with-calendar-date-and-time.md) | [All chapters](../README.md) | [Next: Use Macros for Compile-Time Substitution](108-use-macros-for-compile-time-substitution.md) |
| --- | :---: | --- |

## Generate a value

`rand()` returns an integer from zero through `RAND_MAX`, inclusive. Include `<stdlib.h>`.

```c
int draw = rand();
printf("%d\n", draw);
```

The sequence is deterministic for a given seed and implementation. That repeatability is useful when reproducing a simulation.

## Seed the sequence once

`srand(seed)` selects the starting point for the pseudo-random sequence. Seeding on every loop iteration can repeat or distort results, especially when using a coarse clock value.

```c
#include <stdlib.h>
#include <time.h>

int main(void)
{
    srand((unsigned)time(NULL));
    int roll = rand() % 6 + 1;
    printf("%d\n", roll);
}
```

This produces a simple die-like value from 1 through 6. It is adequate for a beginner simulation, but modulo reduction can make some outcomes slightly more likely than others.

## Understand range mapping

For a small example, `rand() % n` maps results into `0` through `n - 1`, then adding a lower bound shifts that range.

```c
int low = 10;
int high = 15;
int value = low + rand() % (high - low + 1);
```

This expression assumes the range is positive and small enough for its arithmetic. It also inherits modulo bias when the source range is not an exact multiple of the desired range.

## Reproduce a sequence while debugging

Use a fixed seed during tests so runs produce the same sequence on the same implementation.

```c
srand(12345U);
for (int i = 0; i < 3; i++) {
    printf("%d\n", rand());
}
```

Do not expect identical numbers across every C library implementation. The standard does not require the same sequence on all systems.

## Do not use `rand` for security

`rand` is not designed to resist prediction. Do not use it for passwords, authentication tokens, cryptographic keys, or security-sensitive identifiers. Those applications need a cryptographically secure random source provided by the operating system or a vetted library.

## Solved review questions

1. **What is the range of `rand()`?** Zero through `RAND_MAX`, inclusive.
2. **How often should a program normally call `srand`?** Once near startup for a changing simulation seed, or once with a fixed seed for reproducible tests.
3. **Why use a fixed seed in a test?** It makes the pseudo-random sequence repeatable on the same implementation.
4. **Why can `% n` be biased?** The number of source outcomes may not divide evenly into `n` groups.
5. **Can `rand` generate a secure password token?** No. It is predictable and not intended for security.

## Solved exercises

1. **Map a small simulation result to 0 through 9.** `rand() % 10`, with the caveat that modulo bias may exist.
2. **Map a simple die result to 1 through 6.** `rand() % 6 + 1`.
3. **Why is calling `srand(time(NULL))` repeatedly inside a fast loop poor practice?** Calls may reuse the same coarse seed and reset the sequence.
4. **How can a test make the sequence repeatable?** Call `srand` with a constant seed before generating values.

## Solved coding challenge

Simulate five dice rolls after seeding once.

```c
void roll_five_dice(void)
{
    srand((unsigned)time(NULL));
    for (int i = 0; i < 5; i++) {
        int roll = rand() % 6 + 1;
        printf("Roll %d: %d\n", i + 1, roll);
    }
}
```

Include `<stdio.h>`, `<stdlib.h>`, and `<time.h>`. If the program already seeded its generator, remove the `srand` call from this helper and seed once in `main` instead.

| [Previous: Work with Calendar Date and Time](106-work-with-calendar-date-and-time.md) | [All chapters](../README.md) | [Next: Use Macros for Compile-Time Substitution](108-use-macros-for-compile-time-substitution.md) |
| --- | :---: | --- |

## References

- [rand and srand](https://en.cppreference.com/w/c/numeric/random)
