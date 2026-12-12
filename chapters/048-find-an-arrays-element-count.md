# 048 - Find an Array's Element Count

**Course section:** C arrays

**Prerequisites:** Chapter 019 - Inspect Type Sizes, Chapter 047 - Store Several Values in an Array

**Core idea:** For an actual array in scope, divide its total `sizeof` result by the size of one element to find the element count. Pass the count separately when an array is passed to a function as a pointer.

| [Previous: Store Several Values in an Array](047-store-several-values-in-an-array.md) | [All chapters](../README.md) | [Next: Visit Array Elements with a Loop](049-visit-array-elements-with-a-loop.md) |
| --- | :---: | ---: |

## Count elements in a local array

```c
#include <stdio.h>

int main(void)
{
    int points[] = {6, 8, 10, 12};
    size_t count = sizeof points / sizeof points[0];

    printf("Element count: %zu\n", count);
    return 0;
}
```

The expression calculates 4. `sizeof points` gives the total size of this array object in C bytes, and `sizeof points[0]` gives the size of one element.

## Why the division works

If each array element has the same type and size, then:

```c
element_count = total_array_size / one_element_size;
```

The result is a `size_t`, which is the natural type for sizes and counts derived from `sizeof`.

## Use the count as a loop bound

```c
int values[] = {3, 5, 7};
size_t count = sizeof values / sizeof values[0];

for (size_t index = 0; index < count; index++) {
    printf("%d\n", values[index]);
}
```

The condition uses `index < count`, so the last accessed index is `count - 1`.

## Array parameters are adjusted to pointers

An array parameter in a function declaration is adjusted to a pointer parameter. Inside the function, `sizeof values` therefore measures the pointer, not the original array.

```c
void print_values(const int values[], size_t count)
{
    for (size_t index = 0; index < count; index++) {
        printf("%d\n", values[index]);
    }
}
```

Pass the count explicitly. The array's length cannot generally be recovered from the pointer alone.

## Pass the count at the call site

```c
int values[] = {4, 9, 16};
size_t count = sizeof values / sizeof values[0];
print_values(values, count);
```

Here the count is calculated while `values` is still an array, then passed alongside its first-element pointer.

## Avoid applying the formula to a pointer

This is not an element count:

```c
int *pointer = values;
size_t wrong_count = sizeof pointer / sizeof pointer[0];
```

It divides pointer size by element size. The result depends on the platform and does not represent the number of elements in the original array.

## Solved review questions

1. **What expression counts elements in a local array?** `sizeof array / sizeof array[0]`.
2. **What type does `sizeof` produce?** `size_t`.
3. **Why does the formula not work inside a function with an array parameter?** The parameter is adjusted to a pointer.
4. **How should a function receive the array length?** As a separate `size_t` parameter.
5. **What does `sizeof pointer / sizeof pointer[0]` count?** It does not count the original array; it combines pointer size with element size.

## Solved exercises

1. **Count elements in `double readings[] = {1.2, 1.3, 1.4};`.** `sizeof readings / sizeof readings[0]` gives 3.
2. **What is the last index when `count` is 9?** 8.
3. **Which `printf` conversion prints a `size_t` count?** `%zu`.
4. **How should `sum_array` learn the array length?** Accept the length as an explicit parameter.
5. **Can the result of `sizeof array` alone tell the element count?** No, unless the element size is also known; dividing by `sizeof array[0]` handles that.

## Solved coding challenge: create a reusable array printer

Write a function that prints any supplied integer sequence when called with its element count.

```c
#include <stddef.h>
#include <stdio.h>

void print_values(const int values[], size_t count)
{
    for (size_t index = 0; index < count; index++) {
        printf("%d%s", values[index], index + 1 == count ? "\n" : " ");
    }
    if (count == 0) {
        putchar('\n');
    }
}

int main(void)
{
    int scores[] = {71, 84, 93, 88};
    size_t score_count = sizeof scores / sizeof scores[0];
    print_values(scores, score_count);
    return 0;
}
```

The output is `71 84 93 88`. The caller calculates the count before passing the array, and the function handles an empty sequence without reading an element.

| [Previous: Store Several Values in an Array](047-store-several-values-in-an-array.md) | [All chapters](../README.md) | [Next: Visit Array Elements with a Loop](049-visit-array-elements-with-a-loop.md) |
| --- | :---: | ---: |

## References

- [sizeof operator](https://en.cppreference.com/w/c/language/sizeof)
