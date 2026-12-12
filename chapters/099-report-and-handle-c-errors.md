# 099 - Report and Handle C Errors

**Course section:** Errors and debugging

**Prerequisites:** Chapter 096 - Recognize Common C Program Errors, Chapter 098 - Use Null Pointers Intentionally

**Core idea:** C libraries signal errors through return values and, for some operations, `errno`. Check the documented signal immediately, report useful context, and clean up resources before returning.

| [Previous: Use Null Pointers Intentionally](098-use-null-pointers-intentionally.md) | [All chapters](../README.md) | [Next: Validate User Input Safely](100-validate-user-input-safely.md) |
| --- | :---: | --- |

## Check function results

Each function has its own failure convention. `malloc` returns `NULL`, `fopen` returns `NULL`, and `fscanf` returns the number of successful conversions. Read the function contract and check the result that it defines.

```c
FILE *file = fopen("notes.txt", "r");
if (file == NULL) {
    perror("notes.txt");
    return 1;
}
```

`perror` prints the supplied context and a description associated with the current `errno`. Include `<stdio.h>`.

## Use `errno` only when documented

Some library functions set `errno` to provide extra failure information. Check the function's primary return value first; a stale `errno` value alone does not prove the last operation failed.

```c
errno = 0;
long number = strtol(text, &end, 10);
if (end == text || errno == ERANGE) {
    /* No number was parsed or the result was out of range. */
}
```

This example needs `<errno.h>` and `<stdlib.h>`. A complete parser must also check trailing characters and the intended application range. `strtol` reports range problems with `ERANGE`.

## Return status to the caller

A function can return a status and place its result in an output parameter. This keeps success and failure separate from legitimate result values.

```c
int divide_values(int numerator, int denominator, double *answer)
{
    if (answer == NULL || denominator == 0) {
        return 0;
    }
    *answer = (double)numerator / denominator;
    return 1;
}
```

The caller checks the status before reading `answer`. The function avoids dividing by zero and reports invalid output storage.

## Clean up on failure

If a function has acquired resources before another operation fails, release the acquired resources before returning. Keep an explicit cleanup path when several resources are involved.

```c
FILE *file = fopen(path, "r");
if (file == NULL) return 1;

char *buffer = malloc(capacity);
if (buffer == NULL) {
    fclose(file);
    return 1;
}
```

On later failures, release both `buffer` and `file`. Each resource should have one owner responsible for its cleanup.

## Distinguish reporting from recovery

Printing an error is not always enough. A command-line tool may report and exit; an interactive app may ask again; a library usually returns status so its caller chooses a policy. Avoid silently continuing with invalid state.

## Solved review questions

1. **Should `errno` be checked without first checking the function's result?** Usually no. Follow the function contract and inspect `errno` only when that operation indicates failure.
2. **What does `perror` add?** A readable system error description associated with `errno`, following the supplied context.
3. **Why return status separately from a computed value?** So failure is not confused with a valid result such as zero.
4. **What should happen when a second resource acquisition fails?** Release resources already acquired before returning or transfer them explicitly.
5. **Who decides whether an application retries or exits?** The layer that understands the program's interaction and recovery policy.

## Solved exercises

1. **`fopen` returns `NULL`. What should code do before using the file pointer?** Report or otherwise handle the error and do not call file operations through it.
2. **A parser returns a number but leaves trailing letters. Is parsing necessarily valid?** No. Check the end pointer and enforce the expected input format.
3. **A function returns status 0 after writing an output. Should the caller trust that output?** No, unless the function contract explicitly says so.
4. **When should `errno` be reset before a conversion?** When the function's contract uses `errno` for range detection and the caller must distinguish a new error from an old value.

## Solved coding challenge

Implement a small file-reading helper that opens a text file, reads one line, closes the file, and reports each failure.

```c
int read_first_line(const char *path, char *buffer, size_t capacity)
{
    if (path == NULL || buffer == NULL || capacity == 0 || capacity > INT_MAX) return 0;

    FILE *file = fopen(path, "r");
    if (file == NULL) {
        perror(path);
        return 0;
    }

    if (fgets(buffer, (int)capacity, file) == NULL) {
        fclose(file);
        return 0;
    }

    if (fclose(file) == EOF) {
        perror("close");
        return 0;
    }
    return 1;
}
```

Include `<stdio.h>`, `<stddef.h>`, and `<limits.h>`. The helper checks that the capacity fits the `int` parameter accepted by `fgets` and returns success only after reading and closing successfully.

| [Previous: Use Null Pointers Intentionally](098-use-null-pointers-intentionally.md) | [All chapters](../README.md) | [Next: Validate User Input Safely](100-validate-user-input-safely.md) |
| --- | :---: | --- |

## References

- [errno](https://en.cppreference.com/w/c/error/errno)
