# 013 - Choose Clear C Variable Names

**Course section:** C foundations

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 012 - Declare Several Related Variables

**Core idea:** A clear identifier follows C's naming rules and helps a reader understand the value's purpose without guessing.

| [Previous: Declare Several Related Variables](012-declare-several-related-variables.md) | [All chapters](../README.md) | [Next: Use Variables in Everyday Calculations](014-use-variables-in-everyday-calculations.md) |
| --- | :---: | ---: |

## Follow identifier rules

A C identifier can use letters, digits, and underscores, and it cannot begin with a digit. C identifiers are case-sensitive:

```c
int page_count = 120;
int page2_count = 80;
int _temporary = 1;
```

The first two names follow the basic form. Although names beginning with an underscore can be valid in some contexts, many such names are reserved to the implementation. Beginners should avoid leading underscores and choose ordinary descriptive names.

These are not valid identifiers:

```text
2pages       begins with a digit
page-count   contains a hyphen
page count   contains a space
```

## Do not use a keyword as a name

Words that are part of C syntax, such as `int`, `return`, and `while`, cannot be used as ordinary variable names. Choose another name:

```c
int return_code = 0;
int while_count = 3;
```

Names that resemble keywords can still be valid identifiers when they are not exactly reserved keywords.

## Prefer names that explain purpose

Short names can be appropriate for a small loop counter, but descriptive names help values keep their meaning:

```c
int p = 120;
int pages_read = 120;
```

`pages_read` communicates more than `p`. A name should describe the value's role, not repeat its type. Avoid names such as `integer_value` when `retry_count` explains the actual purpose.

## Choose a consistent style

This course uses lowercase `snake_case` for most variables:

```c
int books_finished = 4;
double average_rating = 4.25;
```

Other projects may use another convention. Consistency within a project matters more than switching styles from one line to another.

## Avoid names that can be confused

Because C is case-sensitive, `total`, `Total`, and `TOTAL` are three different identifiers. Avoid relying on capitalization alone to distinguish related variables:

```c
int item_count = 3;
int item_total = 18;
```

These names communicate different meanings without relying on case.

## Solved review questions

1. **Can an identifier begin with a digit?** No.
2. **Can a C variable name contain a hyphen?** No. A hyphen is an operator, not part of an identifier.
3. **Are `score` and `Score` the same name?** No, identifiers are case-sensitive.
4. **Why should beginners avoid names starting with an underscore?** Many underscore-prefixed identifiers are reserved to the implementation.
5. **Why is `pages_read` better than `p` for a stored page count?** It communicates the value's role to the reader.

## Solved exercises

1. **Fix `2nd_score` as an identifier.** Use a name that begins with a letter, such as `second_score`.
2. **Fix `total-pages`.** Use `total_pages` or another name without a hyphen.
3. **Choose a name for how many retries remain.** `retries_remaining` clearly describes the value.
4. **Can a variable be named `return`?** No, `return` is a C keyword.
5. **Choose clearer names for `x` and `y` storing width and height.** Use `width` and `height`.

## Solved coding challenge: rename an unclear report

Replace unclear one-letter variables with names that explain the report:

```c
#include <stdio.h>

int main(void)
{
    int books_finished = 3;
    int target_books = 5;
    int books_remaining = target_books - books_finished;

    printf("Finished: %d\n", books_finished);
    printf("Target: %d\n", target_books);
    printf("Remaining: %d\n", books_remaining);
    return 0;
}
```

The names make the calculation understandable without comments. The result reports that 2 books remain to reach the target.

| [Previous: Declare Several Related Variables](012-declare-several-related-variables.md) | [All chapters](../README.md) | [Next: Use Variables in Everyday Calculations](014-use-variables-in-everyday-calculations.md) |
| --- | :---: | ---: |

## References

- [Identifiers](https://en.cppreference.com/w/c/language/identifier)
