# 138 - Use Essential C Library Utilities Safely

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 056 - Use Standard String Functions, 059 - Read and Validate User Input, 096 - Recognize Common C Errors

**Core idea:** Standard library utilities save time, but each function has a contract. Check return values, handle truncation and conversion errors, and write comparators that cannot overflow.

| [Previous: Handle Signals and Non-local Jumps Carefully](137-handle-signals-and-non-local-jumps-carefully.md) | [All chapters](../README.md) | [Next: Build and Verify C Programs with Quality Tools](139-build-and-verify-c-programs-with-quality-tools.md) |
| --- | :---: | --- |

## Parse numbers with `strtol`

`strtol` reports where parsing stopped and uses `errno` for range errors. This is easier to validate than `atoi`, which cannot report conversion failure reliably.

```c
#include <errno.h>
#include <limits.h>
#include <stdlib.h>

int parse_int(const char *text, int *result)
{
    if (text == NULL || result == NULL) return 0;
    errno = 0;
    char *end = NULL;
    long value = strtol(text, &end, 10);
    if (end == text || *end != '\0' || errno == ERANGE ||
        value < INT_MIN || value > INT_MAX) {
        return 0;
    }
    *result = (int)value;
    return 1;
}
```

This accepts a complete base-10 integer string, such as `"-42"`, and rejects empty text, trailing characters, and values outside the range of `int`. If surrounding whitespace is allowed by the input format, define and implement that rule deliberately.

## Format into a bounded buffer

`snprintf` writes at most the supplied buffer size, including the terminating null character. Its return value is the number of characters that would have been written, excluding the terminator.

```c
#include <stdio.h>

char message[32];
int needed = snprintf(message, sizeof message, "score=%d", 75);
if (needed < 0 || (size_t)needed >= sizeof message) {
    /* encoding error or output was truncated */
}
```

Always check the result if truncation would make the output invalid. Include `<stddef.h>` when using `size_t` directly in the surrounding program.

## Use `qsort` and `bsearch` with safe comparators

The comparator must return a negative, zero, or positive result. Do not subtract arbitrary integers because that subtraction can overflow.

```c
int compare_ints(const void *left, const void *right)
{
    int a = *(const int *)left;
    int b = *(const int *)right;
    return (a > b) - (a < b);
}
```

After sorting with `qsort(values, count, sizeof values[0], compare_ints)`, `bsearch` can find a key in the sorted array. If duplicates exist, `bsearch` does not promise which matching element it returns.

## Use assertions for internal assumptions

`assert` from `<assert.h>` checks a condition during development. If `NDEBUG` is defined, assertions are disabled. Do not place required side effects inside an assertion, and do not use assertions to validate untrusted user input.

```c
#include <assert.h>

assert(buffer != NULL); /* document an internal invariant */
```

## Solved review questions

1. **Why is `strtol` better than `atoi` for input validation?** It gives an end pointer and range reporting so invalid or partial input can be detected.
2. **What does a nonnegative `snprintf` return value tell you?** How many characters would have been produced, excluding the null terminator. Compare it with the buffer capacity to detect truncation.
3. **Why avoid `return a - b;` in an integer comparator?** The subtraction may overflow for extreme values.

## Solved exercises

1. **Sort integers in ascending order.** Call `qsort(values, count, sizeof values[0], compare_ints)` with the comparator above.
2. **Reject text `"12cats"` as an integer.** After `strtol`, `end` points to `c`, so the check `*end != '\0'` rejects it.

## Solved coding challenge: parse and format a score

Use the `parse_int` helper from this chapter, then validate the score and check the bounded formatting result:

```c
#include <stdio.h>

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fputs("Usage: score <number>\n", stderr);
        return 1;
    }

    int score;
    if (!parse_int(argv[1], &score)) {
        fputs("Invalid numeric text\n", stderr);
        return 1;
    }
    if (score < 0 || score > 100) {
        fputs("Score must be from 0 through 100\n", stderr);
        return 1;
    }

    char output[32];
    int written = snprintf(output, sizeof output, "Score: %d", score);
    if (written < 0 || (size_t)written >= sizeof output) {
        fputs("Could not format score\n", stderr);
        return 1;
    }
    puts(output);
    return 0;
}
```

Compile this `main` together with the `parse_int` definition and include `<stddef.h>` for `size_t`. Input `84` prints `Score: 84`; `101` reports an invalid score; `8x` reports invalid numeric text.

## References

- [C standard library reference](https://en.cppreference.com/w/c)
