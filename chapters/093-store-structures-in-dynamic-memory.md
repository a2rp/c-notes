# 093 - Store Structures in Dynamic Memory

**Course section:** C memory management

**Prerequisites:** Chapter 079 - Model Related Data with a Structure, Chapter 089 - Allocate Memory for Runtime Data

**Core idea:** Dynamic allocation works for structures as well as integers and arrays. Use `sizeof *pointer`, access members with `->`, and understand whether pointer members are borrowed or owned.

| [Previous: Release Memory When Finished](092-release-memory-when-finished.md) | [All chapters](../README.md) | [Next: Use Dynamic Memory in a Practical Example](094-use-dynamic-memory-in-a-practical-example.md) |
| --- | :---: | --- |

## Allocate one structure

For a pointer to a structure, `pointer->member` is shorthand for `(*pointer).member`.

```c
struct Book {
    int id;
    double price;
};

struct Book *book = malloc(sizeof *book);
if (book == NULL) {
    return 1;
}

book->id = 12;
book->price = 19.50;
printf("Book %d costs %.2f\n", book->id, book->price);
free(book);
```

This function body needs `<stdio.h>` and `<stdlib.h>`. The allocation reserves space for one complete structure, including any implementation-defined padding.

## Allocate an array of structures

An array of structures stores each record directly in one allocation. Use `.` when indexing the array because each indexed expression is a structure object.

```c
struct Point { int x; int y; };

size_t count = 2;
struct Point *points = calloc(count, sizeof *points);
if (points == NULL) {
    return 1;
}

points[0].x = 3;
points[0].y = 5;
points[1] = (struct Point){ .x = 8, .y = 13 };
free(points);
```

Check `count * sizeof *points` for overflow when `count` is not a trusted small constant. The compound literal initializes the second point with designated members.

## A structure with an owned string

A structure may contain a pointer to a separately allocated resource. If the structure owns that resource, release the member before releasing the structure.

```c
struct Profile {
    char *name;
};

void destroy_profile(struct Profile *profile)
{
    if (profile != NULL) {
        free(profile->name);
        free(profile);
    }
}
```

The constructor must allocate the profile and its name carefully, checking both allocations. If name creation fails, release the profile before returning failure.

## Avoid accidental shallow-copy ownership

Copying a structure copies pointer values, not the memory those pointers reference. Two structures can accidentally claim ownership of the same allocation and then double-free it.

```c
struct Profile first = { .name = NULL };
struct Profile second = first; /* Copies the pointer, not a separate name. */
```

If the structure owns pointer members, define copy behavior: prohibit copying, implement a deep copy, or use a shared-ownership design with explicit rules. If it only borrows a pointer, document that the owner outlives the structure.

## Build a constructor with cleanup

Here is a small constructor that stores a numeric member. The returned pointer belongs to the caller.

```c
struct Point *make_point(int x, int y)
{
    struct Point *point = malloc(sizeof *point);
    if (point == NULL) {
        return NULL;
    }
    point->x = x;
    point->y = y;
    return point;
}
```

Its caller checks for `NULL`, reads or updates the point, and calls `free(point)` exactly once.

## Solved review questions

1. **How do you access a member through a structure pointer?** Use `pointer->member`, equivalent to `(*pointer).member`.
2. **Why write `malloc(sizeof *record)`?** It allocates exactly the type the pointer designates and remains correct if the type changes.
3. **Does copying a structure deep-copy its pointer members?** No. It copies their addresses only.
4. **If a record owns a string, what order should cleanup use?** Free the string allocation first, then the record allocation.
5. **When should an array of structures use `->`?** When an expression is a pointer to one structure, such as `(&items[i])->field`; `items[i].field` is simpler for indexed elements.

## Solved exercises

1. **Allocate one `struct Point`.** `struct Point *p = malloc(sizeof *p);` then check `p` before assigning `p->x` or `p->y`.
2. **Allocate five structures and set the third item's field.** Check allocation, then write `items[2].field = value`; index `2` is the third element.
3. **Why can two copied owning structs cause a double free?** Both contain the same member pointer, so both cleanup functions may release the same block.
4. **How do you release an allocated array of plain structs?** Call `free` once on its owning base pointer.

## Solved coding challenge

Create a dynamic array of `Student` records, initialize each record, print a small summary, and release the array.

```c
struct Student {
    int id;
    int score;
};

int show_students(size_t count)
{
    if (count == 0 || count > SIZE_MAX / sizeof(struct Student)) {
        return 0;
    }

    struct Student *students = calloc(count, sizeof *students);
    if (students == NULL) {
        return 0;
    }

    for (size_t i = 0; i < count; i++) {
        students[i].id = (int)i + 1;
        students[i].score = 70 + (int)i;
        printf("Student %d: %d\n", students[i].id, students[i].score);
    }

    free(students);
    return 1;
}
```

Include `<stdio.h>`, `<stdint.h>`, and `<stdlib.h>`. For arbitrary large `count`, also constrain it so conversion to `int` and the score addition remain in range.

| [Previous: Release Memory When Finished](092-release-memory-when-finished.md) | [All chapters](../README.md) | [Next: Use Dynamic Memory in a Practical Example](094-use-dynamic-memory-in-a-practical-example.md) |
| --- | :---: | --- |

## References

- [malloc](https://en.cppreference.com/w/c/memory/malloc)
