# 058 - Store Several Strings in an Array

**Course section:** C strings and input

**Prerequisites:** Chapter 051 - Arrange Data in a Two-Dimensional Array, Chapter 052 - Store Text in a Character Array, Chapter 053 - End a C String with the Null Character

**Core idea:** A two-dimensional character array can store several fixed-capacity C strings. Each row is its own character array with space for a null terminator.

| [Previous: Classify and Convert Characters](057-classify-and-convert-characters.md) | [All chapters](../README.md) | [Next: Read and Validate User Input](059-read-and-validate-user-input.md) |
| --- | :---: | ---: |

## Declare an array of strings

```c
char colors[3][10] = {"red", "green", "blue"};
```

This creates three rows, each with room for up to nine visible characters and a terminator. The strings are stored in separate rows.

## Let the compiler count the rows

```c
char fruits[][8] = {"Pear", "Plum", "Mango"};
size_t fruit_count = sizeof fruits / sizeof fruits[0];
```

The compiler infers three rows. Each row has eight character elements. The total row count is 3.

## Print each string

```c
#include <stdio.h>

int main(void)
{
    char names[][12] = {"Asha", "Dev", "Kiran"};
    size_t count = sizeof names / sizeof names[0];

    for (size_t index = 0; index < count; index++) {
        printf("%s\n", names[index]);
    }
    return 0;
}
```

Each `names[index]` selects one row, which is a null-terminated character array.

## Access one character in one string

Use two indexes: the first selects the string row and the second selects a character in that row.

```c
char cities[][8] = {"Delhi", "Pune"};
char first_letter = cities[1][0];
cities[0][0] = 'd';
```

`first_letter` is `'P'`. The assignment changes the first character of the first city to lowercase `d`.

## Understand the fixed-width tradeoff

Each row reserves the declared number of character elements even when the string is short. A larger row capacity accommodates longer strings but uses more space. The capacity must include the terminator, and writes must stay within each row.

## Compare this with an array of pointers

An array of pointers to string literals has a different layout and mutability:

```c
const char *labels[] = {"small", "medium", "large"};
```

The pointer array holds addresses of string literals, not copies of each string into equal-size rows. Use `const` because string literals must not be modified. Pointer arrays are covered after pointer fundamentals.

## Solved review questions

1. **What does `char words[4][12]` provide?** Four rows, each with room for twelve characters.
2. **How many visible characters fit in each row as a valid string?** At most eleven, leaving one for the terminator.
3. **What does `words[2]` select?** The third string row.
4. **What does `words[2][1]` select?** The second character in the third row.
5. **How is an array of pointers to literals different from a 2D character array?** It stores pointers to the literal data instead of equal-capacity character rows.

## Solved exercises

1. **Declare storage for five strings of up to 20 visible letters.** `char entries[5][21];`.
2. **Initialize three strings with a row width of 8.** `char words[][8] = {"one", "two", "three"};`.
3. **Count rows in `char labels[][10] = {"A", "B"};`.** `sizeof labels / sizeof labels[0]` gives 2.
4. **Print each string in a 2D string array.** Loop over rows and pass each row to `%s`.
5. **Can the first row hold a string of 20 visible characters in `char words[3][20]`?** No. It has room for 19 visible characters plus the terminator.

## Solved coding challenge: print a simple contact list

Store four short labels in a fixed-width array and print a numbered list.

```c
#include <stdio.h>

int main(void)
{
    char contacts[][16] = {"Asha", "Dev", "Kiran", "Mina"};
    size_t count = sizeof contacts / sizeof contacts[0];

    for (size_t index = 0; index < count; index++) {
        printf("%zu. %s\n", index + 1, contacts[index]);
    }
    return 0;
}
```

The program prints four names. Each row has room for 15 visible characters plus its terminator, and the row count is derived from the array itself.

| [Previous: Classify and Convert Characters](057-classify-and-convert-characters.md) | [All chapters](../README.md) | [Next: Read and Validate User Input](059-read-and-validate-user-input.md) |
| --- | :---: | ---: |

## References

- [Arrays](https://en.cppreference.com/w/c/language/array)
