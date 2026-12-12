# 051 - Arrange Data in a Two-Dimensional Array

**Course section:** C arrays

**Prerequisites:** Chapter 047 - Store Several Values in an Array, Chapter 049 - Visit Array Elements with a Loop

**Core idea:** A two-dimensional array is an array whose elements are themselves arrays. Use one index for the row and one for the column, and use nested loops to visit every cell.

| [Previous: Use Arrays in Practical Summaries](050-use-arrays-in-practical-summaries.md) | [All chapters](../README.md) | [Next: Store Text in a Character Array](052-store-text-in-a-character-array.md) |
| --- | :---: | ---: |

## Declare rows and columns

```c
int seats[3][4];
```

This reserves three rows with four integer elements per row, for twelve elements total. The array has fixed dimensions.

## Initialize a table

Nested braces make row structure visible:

```c
int scores[3][2] = {
    {80, 85},
    {91, 88},
    {76, 82}
};
```

The first index selects the row, and the second selects the column. For example, `scores[1][0]` is 91.

## Access and update one cell

```c
int seat_count = seats[0][2];
seats[2][3] = 1;
```

Both indexes must be in range. For `int seats[3][4]`, valid row indexes are 0 through 2 and valid column indexes are 0 through 3. C does not check bounds for you.

## Visit every cell with nested loops

```c
#include <stdio.h>

int main(void)
{
    int scores[3][2] = {{80, 85}, {91, 88}, {76, 82}};

    for (size_t row = 0; row < 3; row++) {
        for (size_t column = 0; column < 2; column++) {
            printf("%d ", scores[row][column]);
        }
        putchar('\n');
    }
    return 0;
}
```

The outer loop advances through rows. For each row, the inner loop visits its columns.

## Calculate a row total

```c
int weekly_tasks[2][3] = {{2, 4, 3}, {1, 5, 2}};
int first_week_total = 0;

for (size_t day = 0; day < 3; day++) {
    first_week_total += weekly_tasks[0][day];
}
```

The first row total is 9. The row index selects the week and the column index selects the day in this example.

## Understand array storage order

C stores multidimensional array elements in row-major order. In a two-dimensional array, all columns of one row are contiguous before the next row. Usually you can rely on indexing rather than calculating addresses manually; pointer arithmetic is covered later.

## Handle dimensions consistently

Keep row and column counts named when they are reused:

```c
enum { ROW_COUNT = 3, COLUMN_COUNT = 4 };
int grid[ROW_COUNT][COLUMN_COUNT] = {{0}};
```

The initializer sets every element to zero. Use the same dimensions in loop bounds to prevent out-of-range access.

## Solved review questions

1. **What does `int grid[2][5]` contain?** Two rows and five columns, for ten integers.
2. **What does `grid[1][3]` select?** Row 1, column 3, using zero-based indexes.
3. **What are valid row indexes for `int grid[2][5]`?** 0 and 1.
4. **Which loop usually controls rows?** The outer loop.
5. **In what order are C multidimensional arrays stored?** Row-major order.

## Solved exercises

1. **Declare a 4 by 3 table of integers.** `int table[4][3];`.
2. **Initialize a 2 by 2 array with 1, 2, 3, 4.** `int matrix[2][2] = {{1, 2}, {3, 4}};`.
3. **Access the last cell of `int grid[3][5]`.** `grid[2][4]`.
4. **How many times do loops over 3 rows and 5 columns execute their inner body?** 15 times.
5. **How can every element start at zero?** Use `int grid[3][5] = {{0}};`.

## Solved coding challenge: total each team's rounds

Store points for two teams across three rounds, then print each team's total.

```c
#include <stdio.h>

int main(void)
{
    int points[2][3] = {{4, 2, 5}, {3, 6, 1}};

    for (size_t team = 0; team < 2; team++) {
        int total = 0;
        for (size_t round = 0; round < 3; round++) {
            total += points[team][round];
        }
        printf("Team %zu total: %d\n", team + 1, total);
    }

    return 0;
}
```

Team 1 scores 11 points, and Team 2 scores 10. The nested loops visit each team's three round values.

| [Previous: Use Arrays in Practical Summaries](050-use-arrays-in-practical-summaries.md) | [All chapters](../README.md) | [Next: Store Text in a Character Array](052-store-text-in-a-character-array.md) |
| --- | :---: | ---: |

## References

- [Multidimensional arrays](https://en.cppreference.com/w/c/language/array)
