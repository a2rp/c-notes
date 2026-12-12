# 021 - Explore Additional C Types

**Course section:** C data types and constants

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 016 - Store One Character at a Time, Chapter 017 - Work with Whole Numbers

**Core idea:** Beyond basic numbers and characters, C provides types and type forms for state, absence of a value, grouped records, and named choices. Recognizing these forms helps you read real C declarations and prepare for later topics.

| [Previous: Match Types to Real Values](020-match-types-to-real-values.md) | [All chapters](../README.md) | [Next: Convert Between C Types](022-convert-between-c-types.md) |
| --- | :---: | ---: |

## The `void` type

`void` indicates that no value is provided. A function returning `void` performs an action but does not produce a result for its caller.

```c
#include <stdio.h>

void print_welcome(void)
{
    puts("Welcome to the program.");
}

int main(void)
{
    print_welcome();
    return 0;
}
```

The `void` inside `print_welcome(void)` means the function takes no parameters in a modern prototype. The return type before the function name means it returns no value.

## The standard Boolean type

Include `<stdbool.h>` to use `bool`, `true`, and `false` in beginner code.

```c
#include <stdbool.h>

bool has_access = true;
bool is_locked = false;
```

Boolean values are useful for program states. In C, Boolean values convert to integer values 1 and 0 when used in an integer context, but using the Boolean names makes the intent easier to read.

## Enumerations name a fixed set of choices

An `enum` defines named integer constants. It can make a set of alternatives clearer than unexplained numeric codes.

```c
enum TrafficLight {
    LIGHT_RED,
    LIGHT_YELLOW,
    LIGHT_GREEN
};

enum TrafficLight current_light = LIGHT_GREEN;
```

By default, enumerators begin at zero and increase by one. You may assign specific integer values when the meaning requires it:

```c
enum ResponseCode {
    RESPONSE_OK = 200,
    RESPONSE_NOT_FOUND = 404
};
```

Enumeration constants are integer constants. C does not automatically prevent every unrelated integer from being assigned to an enum object, so validate values that come from input or external data.

## Structures group related fields

A `struct` collects multiple named members into one record. Each member keeps its own type.

```c
struct Point {
    double x;
    double y;
};

struct Point origin = {0.0, 0.0};
```

Access a member with the dot operator:

```c
origin.x = 2.5;
origin.y = 4.0;
```

Structures are useful for representing records such as points, dates, and products. Structure padding and pointers to structures are separate ideas covered later in a full C course.

## Complex numbers

C implementations that support the optional complex arithmetic feature provide complex types through `<complex.h>`. A complex number has real and imaginary parts.

```c
#include <complex.h>
#include <stdio.h>

int main(void)
{
    double complex signal = 2.0 + 3.0 * I;
    printf("Real part: %.1f\n", creal(signal));
    printf("Imaginary part: %.1f\n", cimag(signal));
    return 0;
}
```

The `I` macro represents the imaginary unit, and `creal` and `cimag` extract the two parts. This feature is useful in specialized math, signal processing, and engineering work, but most beginner programs do not need it.

## Choose clear type names for grouped values

You can create a `typedef` alias for a type, though it does not create a brand-new distinct type:

```c
typedef unsigned int ItemCount;
ItemCount books = 12U;
```

Aliases can improve readability when used consistently. Avoid aliases that hide important properties such as signedness or ownership.

## Solved review questions

1. **What does a `void` return type mean?** The function does not return a value.
2. **Which header provides the `bool`, `true`, and `false` names?** `<stdbool.h>`.
3. **What is an enumerator?** A named integer constant declared within an enumeration.
4. **What does a structure do?** It groups named members, potentially of different types, into a record.
5. **What does `typedef` do?** It introduces an alias for an existing type name.
6. **What do real and imaginary parts describe?** The two components of a complex number.

## Solved exercises

1. **Declare a function that prints a message and returns no value.** `void print_message(void) { puts("Hello"); }` with `<stdio.h>` included.
2. **Represent three shipping states with names.** Define `enum ShippingState { SHIPPING_NEW, SHIPPING_PACKED, SHIPPING_SENT };`.
3. **Group a product identifier and price.** Define a struct with an integer identifier and a `double` price field.
4. **What value does the first implicit enum member have?** Zero unless an explicit value is assigned.
5. **Does a `typedef` alias make the underlying type incompatible with the original type?** No. It is another name for that type.

## Solved coding challenge: describe a task state

Represent a job with a named status, a Boolean completion flag, and a function that prints a short summary.

```c
#include <stdbool.h>
#include <stdio.h>

enum JobState {
    JOB_QUEUED,
    JOB_RUNNING,
    JOB_DONE
};

struct Job {
    int id;
    enum JobState state;
    bool is_complete;
};

void print_job(struct Job job)
{
    printf("Job %d: state %d, complete %s\n",
           job.id,
           job.state,
           job.is_complete ? "yes" : "no");
}

int main(void)
{
    struct Job report = {42, JOB_DONE, true};
    print_job(report);
    return 0;
}
```

The program prints job 42, state value 2, and `complete yes`. A later formatting lesson could map the enum value to a word instead of showing its integer representation.

| [Previous: Match Types to Real Values](020-match-types-to-real-values.md) | [All chapters](../README.md) | [Next: Convert Between C Types](022-convert-between-c-types.md) |
| --- | :---: | ---: |

## References

- [C type system](https://en.cppreference.com/w/c/language/types)
