# 082 - Store Records in an Array of Structures

**Course section:** C structures and related types

**Prerequisites:** Chapter 047 - Store Several Values in an Array, Chapter 079 - Model Related Data with a Structure

**Core idea:** An array of structures stores several records of the same shape. A loop can visit each record and process its related fields together.

| [Previous: Nest Structures to Describe Related Details](081-nest-structures-to-describe-related-details.md) | [All chapters](../README.md) | [Next: Access a Structure Through a Pointer](083-access-a-structure-through-a-pointer.md) |
| --- | :---: | --- |

## Declare an array of records

```c
struct Student {
    int id;
    int score;
};

struct Student class_list[] = {
    {.id = 104, .score = 87},
    {.id = 108, .score = 92},
    {.id = 113, .score = 78}
};
```

The array has three elements. Every element is a complete `struct Student` with its own `id` and `score`.

## Use an index to access a record

```c
printf("Student %d scored %d\n",
       class_list[1].id,
       class_list[1].score);
```

The expression `class_list[1]` selects the second record because C array indexes begin at zero. The dot operator then selects its member.

## Process all records with a loop

```c
#include <stddef.h>

size_t student_count = sizeof class_list / sizeof class_list[0];
for (size_t index = 0; index < student_count; ++index) {
    printf("%d: %d\n", class_list[index].id, class_list[index].score);
}
```

The `sizeof` calculation is valid where `class_list` is still an array. When passing it to a function, the parameter is a pointer, so pass the count separately.

## Pass an array of structures to a function

```c
int find_student_score(const struct Student students[],
                       size_t count, int wanted_id, int *score)
{
    if (students == NULL || score == NULL) {
        return 0;
    }

    for (size_t index = 0; index < count; ++index) {
        if (students[index].id == wanted_id) {
            *score = students[index].score;
            return 1;
        }
    }
    return 0;
}
```

The function returns `1` when it finds the record and writes the score. It returns `0` if the pointer arguments are invalid or no matching ID exists. A zero count is valid and simply finds no match.

## Update one record

An array element is a modifiable structure object when the array is not `const`:

```c
class_list[0].score = 90;
```

To update a record in a helper, accept a pointer to the element or a non-const array parameter. Use a `const` array parameter for read-only processing.

## Multi-dimensional arrangement

A two-dimensional array of structures can represent rows and columns of records:

```c
struct Cell {
    int value;
};

struct Cell board[2][3] = {
    {{.value = 1}, {.value = 2}, {.value = 3}},
    {{.value = 4}, {.value = 5}, {.value = 6}}
};
```

The value in the second row and third column is `board[1][2].value`, which is `6`.

## Solved review questions

1. **What type is each element of `struct Student class_list[3]`?** `struct Student`.
2. **How do you access the score of the second element?** `class_list[1].score`.
3. **Why pass `count` to a function receiving an array parameter?** The function parameter is adjusted to a pointer and does not contain the array length.
4. **How can a helper communicate that an ID was not found?** Return a status such as zero and only write the output when found.
5. **What is the last valid index in an array of three students?** `2`.

## Solved exercises

1. **How many elements are in the initialized `class_list` array?** `3`.
2. **What is the score at `class_list[2]`?** `78`.
3. **What is the value of `board[1][2].value`?** `6`.
4. **Can `sizeof students / sizeof students[0]` inside `find_student_score` recover the caller's array count?** No. There `students` is a pointer parameter, so the caller must pass the count.

## Solved coding challenge

Write a function that finds the index of the highest-scoring student and returns a success status.

```c
#include <stddef.h>

int top_student_index(const struct Student students[], size_t count,
                      size_t *top_index)
{
    if (students == NULL || top_index == NULL || count == 0) {
        return 0;
    }

    size_t best = 0;
    for (size_t index = 1; index < count; ++index) {
        if (students[index].score > students[best].score) {
            best = index;
        }
    }
    *top_index = best;
    return 1;
}
```

For `class_list`, it writes index `1` because the second student has score `92`, then returns `1`. Empty input is rejected and does not produce an invalid index.

| [Previous: Nest Structures to Describe Related Details](081-nest-structures-to-describe-related-details.md) | [All chapters](../README.md) | [Next: Access a Structure Through a Pointer](083-access-a-structure-through-a-pointer.md) |
| --- | :---: | --- |

## References

- [Arrays](https://en.cppreference.com/w/c/language/array)
