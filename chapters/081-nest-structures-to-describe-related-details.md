# 081 - Nest Structures to Describe Related Details

**Course section:** C structures and related types

**Prerequisites:** Chapter 079 - Model Related Data with a Structure

**Core idea:** A structure can contain another structure as a member. Nesting lets a record reuse meaningful sub-records such as dates, addresses, or dimensions.

| [Previous: Practice Modeling a Structure](080-practice-modeling-a-structure.md) | [All chapters](../README.md) | [Next: Store Records in an Array of Structures](082-store-records-in-an-array-of-structures.md) |
| --- | :---: | --- |

## Define the nested types first

```c
struct Date {
    int year;
    int month;
    int day;
};

struct Appointment {
    char title[48];
    struct Date scheduled_on;
};
```

`scheduled_on` is a complete `struct Date` object inside each appointment. Its storage belongs to the enclosing structure.

## Initialize nested members

Use nested braces or designated member initializers:

```c
struct Appointment visit = {
    .title = "Garden review",
    .scheduled_on = {
        .year = 2026,
        .month = 12,
        .day = 6
    }
};
```

The inner initializer sets the date fields. Initializers do not automatically validate domain rules, so the program still needs to check month and day ranges.

## Access nested fields

For a structure object, chain the dot operator:

```c
printf("%s on %04d-%02d-%02d\n",
       visit.title,
       visit.scheduled_on.year,
       visit.scheduled_on.month,
       visit.scheduled_on.day);
```

When the outer structure is accessed through a pointer, use `->` for the outer member and `.` for the nested object:

```c
struct Appointment *selected = &visit;
int year = selected->scheduled_on.year;
```

The equivalent expression is `(*selected).scheduled_on.year`.

## Reuse a nested record

The same `struct Date` type can appear in other records:

```c
struct Event {
    char name[48];
    struct Date starts_on;
    struct Date ends_on;
};
```

This keeps the date representation consistent. A date validation function can be reused for both members.

## Nested structures are values

Assigning one enclosing structure to another copies its nested members too:

```c
struct Appointment backup = visit;
backup.scheduled_on.year = 2027;
```

Changing the copied appointment's year does not alter `visit`. Any array member in a nested structure is copied as part of the containing structure assignment.

## Solved review questions

1. **What is `scheduled_on` in `struct Appointment`?** A nested member whose type is `struct Date`.
2. **How do you read the year from `visit`?** `visit.scheduled_on.year`.
3. **How do you read that year through `selected`?** `selected->scheduled_on.year`.
4. **Does copying an appointment also copy its date?** Yes. The nested value is part of the structure.
5. **Does a nested structure automatically validate a date?** No. Types group data, but application rules must be checked separately.

## Solved exercises

1. **Initialize a `struct Date` for 2025-04-18.** `struct Date release = {.year = 2025, .month = 4, .day = 18};`.
2. **What expression accesses the day of `visit`?** `visit.scheduled_on.day`.
3. **What expression accesses the day through `selected`?** `selected->scheduled_on.day`.
4. **If `backup` is copied from `visit`, does changing `backup.title[0]` change `visit.title[0]`?** No. The character array is copied as part of the structure value.

## Solved coding challenge

Model a library loan with a nested due date, then write a helper that returns whether the due year matches a requested year.

```c
struct Date {
    int year;
    int month;
    int day;
};

struct Loan {
    int item_id;
    struct Date due_date;
};

int due_in_year(const struct Loan *loan, int year)
{
    return loan != NULL && loan->due_date.year == year;
}
```

For a loan with `due_date.year` set to `2026`, `due_in_year(&loan, 2026)` returns `1`; asking for `2025` returns `0`. The pointer check prevents accessing a null loan pointer.

| [Previous: Practice Modeling a Structure](080-practice-modeling-a-structure.md) | [All chapters](../README.md) | [Next: Store Records in an Array of Structures](082-store-records-in-an-array-of-structures.md) |
| --- | :---: | --- |

## References

- [Structures](https://en.cppreference.com/w/c/language/struct)
