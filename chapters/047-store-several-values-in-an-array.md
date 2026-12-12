# 047 - Store Several Values in an Array

**Course section:** C arrays

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 015 - Choose a C Data Type, Chapter 043 - Repeat a Counted Task with `for`

**Core idea:** An array stores a fixed number of elements of the same type in sequence. Use an index from zero through one less than the number of elements to access a value.

| [Previous: Stop or Skip a Loop Iteration](046-stop-or-skip-a-loop-iteration.md) | [All chapters](../README.md) | [Next: Find an Array's Element Count](048-find-an-arrays-element-count.md) |
| --- | :---: | ---: |

## Declare an array

An array declaration gives the element type, array name, and number of elements:

```c
int scores[4];
```

This declares space for four `int` elements. The elements are not automatically initialized when this local array is declared without an initializer, so assign values before reading them.

## Initialize an array

```c
int scores[4] = {82, 91, 75, 88};
```

The values are stored in order. You can omit the size when the initializer provides it:

```c
int ages[] = {19, 24, 31};
```

The compiler determines that this array has three elements.

## Access array elements by index

Array indexes start at zero:

```c
int first_score = scores[0];
int second_score = scores[1];
scores[2] = 80;
```

For an array with four elements, valid indexes are 0, 1, 2, and 3. C does not automatically check whether an index is in range. Accessing an element outside the array's bounds causes undefined behavior.

## Use an array with a loop

```c
#include <stdio.h>

int main(void)
{
    int scores[] = {82, 91, 75, 88};
    for (int index = 0; index < 4; index++) {
        printf("Score %d: %d\n", index + 1, scores[index]);
    }
    return 0;
}
```

The loop visits each element once. Its condition `index < 4` prevents it from attempting index 4.

## Initialize every element to zero

An initializer containing only `{0}` sets the first element to zero and all remaining elements to zero as well:

```c
int counts[5] = {0};
```

Partial initialization also sets all remaining elements to zero:

```c
int levels[4] = {1, 2};
```

Here the elements are `{1, 2, 0, 0}`.

## Arrays have fixed size

The size of an ordinary fixed-size array does not change after its declaration. Later chapters introduce dynamic allocation for data whose size is decided at runtime. For now, choose a capacity that fits the task and track how many elements are actually used.

## Solved review questions

1. **What types of elements can a single array hold?** Elements all have the same declared type.
2. **What is the first index of an array?** Zero.
3. **What are valid indexes for `int values[5]`?** 0 through 4.
4. **Are uninitialized local array elements automatically zero?** No. Initialize the array before reading those elements.
5. **What does `int values[4] = {0};` do?** It initializes all four elements to zero.

## Solved exercises

1. **Declare an array for six temperatures.** `double temperatures[6];`.
2. **Initialize an integer array with 3, 6, and 9.** `int values[] = {3, 6, 9};`.
3. **Set the third element of `values` to 10.** `values[2] = 10;`.
4. **What is the last valid index for `char letters[8]`?** 7.
5. **What is the error in looping while `index <= 4` for an array of four elements?** It attempts index 4, which is outside the valid 0 through 3 range.

## Solved coding challenge: print a weekly temperature list

Store seven daily readings and print each day with its value.

```c
#include <stdio.h>

int main(void)
{
    double temperatures[] = {18.5, 19.0, 21.2, 20.4, 17.8, 16.9, 18.1};
    int day_count = 7;

    for (int index = 0; index < day_count; index++) {
        printf("Day %d: %.1f C\n", index + 1, temperatures[index]);
    }

    return 0;
}
```

The loop prints seven readings. Each array access uses an index from 0 through 6.

| [Previous: Stop or Skip a Loop Iteration](046-stop-or-skip-a-loop-iteration.md) | [All chapters](../README.md) | [Next: Find an Array's Element Count](048-find-an-arrays-element-count.md) |
| --- | :---: | ---: |

## References

- [Arrays](https://en.cppreference.com/w/c/language/array)
