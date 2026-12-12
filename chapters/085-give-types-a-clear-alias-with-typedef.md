# 085 - Give Types a Clear Alias with `typedef`

**Course section:** C structures and related types

**Prerequisites:** Chapter 015 - Choose a C Data Type, Chapter 079 - Model Related Data with a Structure

**Core idea:** `typedef` gives an existing type another name. It can make a structure or complicated declaration easier to read, but it does not create a distinct type.

| [Previous: Share Storage with a Union](084-share-storage-with-a-union.md) | [All chapters](../README.md) | [Next: Understand Structure Memory Padding](086-understand-structure-memory-padding.md) |
| --- | :---: | --- |

## Give an existing type a shorter name

```c
typedef unsigned long long Count;

Count completed_tasks = 120ULL;
```

`Count` is another name for `unsigned long long`. It does not define a new integer type with separate compatibility rules.

## Create a convenient structure name

Without a typedef, a declaration repeats `struct`:

```c
struct Coordinate {
    double x;
    double y;
};

struct Coordinate home = {.x = 0.0, .y = 0.0};
```

Use a typedef when the shorter spelling is useful:

```c
typedef struct Coordinate Coordinate;

Coordinate destination = {.x = 4.0, .y = 9.0};
```

The structure tag `Coordinate` and the typedef name `Coordinate` occupy different identifier namespaces in C, so this form is valid.

## Define an anonymous structure with an alias

An alias can also be declared alongside an anonymous structure:

```c
typedef struct {
    int hour;
    int minute;
} ClockTime;

ClockTime opening = {.hour = 9, .minute = 30};
```

This provides the `ClockTime` type name without declaring a structure tag. A named tag can be useful for forward declarations or self-referential structures.

## Understand pointer aliases

```c
typedef struct Coordinate *CoordinatePointer;

Coordinate point = {.x = 1.0, .y = 2.0};
CoordinatePointer point_address = &point;
```

`CoordinatePointer` is a pointer type. Type aliases can hide pointer syntax, so choose names that make the indirection clear. `const` placement also applies to the underlying type and should be understood rather than guessed.

## Use typedef for a function pointer

```c
typedef int (*CompareInts)(int left, int right);

int use_comparison(CompareInts compare, int first, int second)
{
    return compare(first, second);
}
```

This alias makes a function pointer parameter easier to read. It still points to a function with the specified signature.

## Prefer aliases that improve clarity

Aliases are helpful when they express a domain concept or simplify a repeated complex type. Avoid making every basic type a new opaque name without a reason. A reader should be able to understand the type without searching through many layers of aliases.

## Solved review questions

1. **What does `typedef` do?** It introduces an alias for an existing type.
2. **Does `typedef` create a distinct incompatible type?** No. It gives an existing type another name.
3. **How can `typedef struct Coordinate Coordinate;` help?** It allows declarations to use `Coordinate` without repeating the `struct` keyword.
4. **Can a typedef name represent a pointer type?** Yes, though the alias should make the pointer nature clear.
5. **Why alias a function pointer?** To give a complex function pointer signature a readable reusable name.

## Solved exercises

1. **Write an alias named `Distance` for `double`.** `typedef double Distance;`.
2. **Declare a `ClockTime` value for 14:05.** `ClockTime meeting = {.hour = 14, .minute = 5};`.
3. **Does `typedef int UserId;` make `UserId` incompatible with `int`?** No. It is an alias for `int`.
4. **What type does `CompareInts` describe?** A pointer to a function taking two `int` values and returning `int`.

## Solved coding challenge

Create a `typedef` named `Temperature` for `double`, use it in a structure, and calculate the change between two readings.

```c
typedef double Temperature;

typedef struct {
    Temperature morning;
    Temperature evening;
} DailyTemperatures;

Temperature temperature_change(DailyTemperatures day)
{
    return day.evening - day.morning;
}
```

For `{.morning = 16.5, .evening = 22.0}`, the function returns `5.5`. The aliases shorten the declarations while preserving the underlying `double` representation.

| [Previous: Share Storage with a Union](084-share-storage-with-a-union.md) | [All chapters](../README.md) | [Next: Understand Structure Memory Padding](086-understand-structure-memory-padding.md) |
| --- | :---: | --- |

## References

- [typedef declaration](https://en.cppreference.com/w/c/language/typedef)
