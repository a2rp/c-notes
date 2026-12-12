# 023 - Keep Program Values Constant

**Course section:** C data types and constants

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 015 - Choose a C Data Type, Chapter 022 - Convert Between C Types

**Core idea:** A constant represents a value the program should not change. Use `const` for typed read-only objects, `#define` for simple preprocessor substitutions, and enumeration constants for named integer choices.

| [Previous: Convert Between C Types](022-convert-between-c-types.md) | [All chapters](../README.md) | [Next: Use Operators to Build Expressions](024-use-operators-to-build-expressions.md) |
| --- | :---: | ---: |

## Declare a read-only object with `const`

Place `const` in a declaration to prevent modifying an object through that name after initialization.

```c
#include <stdio.h>

int main(void)
{
    const double tax_rate = 0.08;
    double subtotal = 25.00;
    double total = subtotal * (1.0 + tax_rate);

    printf("Total: %.2f\n", total);
    return 0;
}
```

Trying to assign a new value to `tax_rate` is a constraint violation that a conforming compiler must diagnose. `const` helps communicate intent and catch accidental changes.

## Initialize a constant when declaring it

A `const` object should normally receive its value when it is declared:

```c
const int maximum_attempts = 5;
```

You cannot declare an uninitialized `const int` and assign to it later as if it were an ordinary modifiable variable. Choose an initialization expression appropriate for the storage duration and context.

## Use `#define` for a simple named value

A preprocessor macro substitutes tokens before the compiler parses the C program.

```c
#define BUFFER_CAPACITY 128

int buffer[BUFFER_CAPACITY];
```

The macro does not have a C type and does not obey normal variable scope rules. Use uppercase names by convention to make macros recognizable. Avoid unnecessary macros when a typed `const` object or enum constant expresses the intent better.

## Understand macros are text substitutions

Macros can be useful, but function-like macros can evaluate arguments more than once and may surprise readers. Parentheses reduce some precedence bugs, yet a small function is usually safer.

```c
#define DOUBLE_VALUE(x) ((x) * 2)
```

Do not call this macro with an expression that has side effects, such as `DOUBLE_VALUE(index++)`, because `x` is expanded twice. A function taking an integer parameter evaluates its argument once.

## Use enumeration constants for named integer choices

An enum can define a small group of related integer constants:

```c
enum Screen {
    SCREEN_HOME,
    SCREEN_SETTINGS,
    SCREEN_HELP
};
```

These names improve readability compared with unexplained numbers. Enum constants are compile-time integer constants. Use `const` when the named value has a particular data type, such as a decimal measurement.

## Keep constants close to their purpose

Use a clear name that explains the value and, where useful, its unit:

```c
const int seconds_per_minute = 60;
const double meters_per_kilometer = 1000.0;
```

Then calculations read like the domain problem:

```c
double meters = 2.5 * meters_per_kilometer;
```

Named constants reduce unexplained numbers and make later updates safer.

## `const` does not always mean deeply immutable

For pointer declarations, `const` applies to a particular part of the type. These declarations have different meanings:

```c
const int *read_only_value;       /* Cannot modify the pointed-to int through this pointer. */
int *const fixed_pointer = NULL;  /* The pointer itself cannot be changed after initialization. */
```

Pointer details are introduced later in the course. For now, remember that `const` qualifies the object or pointed-to value at its specific position in the declaration.

## Solved review questions

1. **What does `const int limit = 10;` communicate?** The object named `limit` should not be modified through that identifier.
2. **When should a const object get its initial value?** Normally in its declaration.
3. **Does a `#define` macro have a C type?** No. It is a preprocessor token substitution.
4. **Why can `DOUBLE_VALUE(index++)` be a problem?** The macro expands the argument twice, so the side effect can happen more than once.
5. **What is a use for enum constants?** Naming a finite set of related integer choices.

## Solved exercises

1. **Declare a constant for the number of days in a common week.** `const int days_per_week = 7;`.
2. **Name a constant for a 2.5-liter volume in milliliters.** `const double milliliters_per_liter = 1000.0;` and calculate using the named factor.
3. **Why is `#define TAX_RATE 0.08` different from `const double tax_rate = 0.08;`?** The macro is substituted by the preprocessor without a type; the const object has a C type and normal object semantics.
4. **Choose a representation for home, search, and settings screen states.** An enum with named members is appropriate.
5. **Can a program assign `limit = 12` after declaring `const int limit = 10;`?** No. A compiler should diagnose the attempted modification.

## Solved coding challenge: build a unit converter with named constants

Convert a short distance to meters using a named conversion factor and report both units.

```c
#include <stdio.h>

int main(void)
{
    const double meters_per_kilometer = 1000.0;
    double route_kilometers = 3.4;
    double route_meters = route_kilometers * meters_per_kilometer;

    printf("Route: %.1f km\n", route_kilometers);
    printf("Route: %.0f m\n", route_meters);
    return 0;
}
```

The output is `Route: 3.4 km` and `Route: 3400 m`. The conversion factor has a clear type, a descriptive name, and cannot be accidentally reassigned.

| [Previous: Convert Between C Types](022-convert-between-c-types.md) | [All chapters](../README.md) | [Next: Use Operators to Build Expressions](024-use-operators-to-build-expressions.md) |
| --- | :---: | ---: |

## References

- [const type qualifier](https://en.cppreference.com/w/c/language/const)
