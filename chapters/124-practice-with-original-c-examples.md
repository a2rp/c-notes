# 124 - Practice with Original C Examples

**Course section:** C examples and reference

**Prerequisites:** Chapter 065 - Create Reusable C Functions, Chapter 079 - Model Related Data with a Structure, Chapter 123 - Compare Algorithm Costs with Big O

**Core idea:** Short complete examples help connect individual C concepts. Read each program, predict its result, then change the inputs and test the changed behavior.

| [Previous: Compare Algorithm Costs with Big O](123-compare-algorithm-costs-with-big-o.md) | [All chapters](../README.md) | [Next: Find C Features in the Quick Reference](125-find-c-features-in-the-quick-reference.md) |
| --- | :---: | --- |

## Example 1: Count vowels in a string

This loop scans a null-terminated string and counts selected lowercase vowels. The cast before `tolower` allows every `char` value to be passed safely.

```c
#include <ctype.h>
#include <stddef.h>

size_t count_vowels(const char *text)
{
    size_t count = 0;
    if (text == NULL) return 0;
    for (size_t i = 0; text[i] != '\0'; i++) {
        int ch = tolower((unsigned char)text[i]);
        if (ch == 'a' || ch == 'e' || ch == 'i' ||
            ch == 'o' || ch == 'u') count++;
    }
    return count;
}
```

For `"C language"` it counts the `a`, `u`, and `a`, so the result is 3. Locale-specific vowel rules are outside this simple example.

## Example 2: Compute the average without integer division

```c
double average(const int values[], size_t count)
{
    if (values == NULL || count == 0) return 0.0;
    double total = 0.0;
    for (size_t i = 0; i < count; i++) total += values[i];
    return total / count;
}
```

For `{2, 4, 7}`, the average is `13.0 / 3.0`, approximately 4.333. This example uses 0.0 as the invalid or empty result; a more explicit API should return status separately because zero may also be a valid average.

## Example 3: Swap two integers through pointers

```c
void swap_ints(int *left, int *right)
{
    if (left == NULL || right == NULL) return;
    int temporary = *left;
    *left = *right;
    *right = temporary;
}
```

Passing the addresses lets the function update the caller's objects. If both pointers are equal, the value remains unchanged.

## Example 4: Find a record by identifier

```c
struct Task { unsigned id; int done; };

struct Task *find_task(struct Task tasks[], size_t count, unsigned id)
{
    for (size_t i = 0; i < count; i++) {
        if (tasks[i].id == id) return &tasks[i];
    }
    return NULL;
}
```

The returned pointer is borrowed from the array. The caller must not free it and must not retain it after the array is moved or destroyed.

## Example 5: Write a line to a file

```c
int write_message(const char *path, const char *message)
{
    if (path == NULL || message == NULL) return 0;
    FILE *file = fopen(path, "w");
    if (file == NULL) return 0;
    int ok = fprintf(file, "%s\n", message) >= 0;
    if (fclose(file) == EOF) ok = 0;
    return ok;
}
```

Include `<stdio.h>`. The function reports failure if opening, writing, or closing fails. Opening with `"w"` replaces an existing file, so choose the mode intentionally.

## Example 6: Reverse an array in place

```c
void reverse_ints(int values[], size_t count)
{
    for (size_t left = 0; left < count / 2; left++) {
        size_t right = count - 1 - left;
        int temp = values[left];
        values[left] = values[right];
        values[right] = temp;
    }
}
```

For count zero, the loop does not execute, so `count - 1` is never evaluated. The extra space use is constant.

## Solved review questions

1. **Why does the vowel example cast to `unsigned char` before `tolower`?** The character classification and conversion functions require `EOF` or a value representable as `unsigned char`.
2. **What issue can arise when averaging integers with integer division?** The fractional part would be discarded; convert to floating-point before division.
3. **What does the record search return?** A pointer to a matching array element or `NULL`.
4. **Why inspect `fclose`?** Buffered write errors can be reported during close.
5. **Why does reverse use `count / 2` iterations?** Each swap handles a pair from opposite ends, and the middle element of an odd-length array needs no swap.

## Solved exercises

1. **How many vowels are in `"queue"` under the example's rule?** Four: `u`, `e`, `u`, and `e`.
2. **What does `average` return for an empty array?** `0.0`, according to this example's documented convention.
3. **What is the result of swapping 4 and 9?** The caller's first value becomes 9 and the second becomes 4.
4. **What happens when reversing an array with one item?** It stays unchanged.

## Solved coding challenge

Write a function that counts completed tasks in an array of `Task` records.

```c
size_t completed_tasks(const struct Task tasks[], size_t count)
{
    size_t completed = 0;
    for (size_t i = 0; i < count; i++) {
        if (tasks[i].done) completed++;
    }
    return completed;
}
```

The function checks each record once and uses constant extra space. The caller provides a valid array whenever `count` is nonzero.

| [Previous: Compare Algorithm Costs with Big O](123-compare-algorithm-costs-with-big-o.md) | [All chapters](../README.md) | [Next: Find C Features in the Quick Reference](125-find-c-features-in-the-quick-reference.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
