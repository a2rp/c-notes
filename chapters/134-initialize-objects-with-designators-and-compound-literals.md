# 134 - Initialize Objects with Designators and Compound Literals

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 047 - Store Several Values in an Array, 079 - Model Related Data with a Structure

**Core idea:** Designated initializers name the fields or indexes being initialized. Compound literals create unnamed objects with a chosen type, which is useful when passing a short-lived structured value to a function.

| [Previous: Accept a Variable Number of Arguments](133-accept-a-variable-number-of-arguments.md) | [All chapters](../README.md) | [Next: Store Variable-Length Data in a Flexible Array Member](135-store-variable-length-data-in-a-flexible-array-member.md) |
| --- | :---: | --- |

## Designated structure initializers

C99 and later allow a structure initializer to name its members. This makes the code easier to read when a structure has several fields.

```c
struct Book {
    const char *title;
    int pages;
    double price;
};

struct Book guide = {
    .title = "C Field Guide",
    .pages = 180,
    .price = 24.50
};
```

Designators can appear in a different order from the declaration. Members that are omitted are initialized as if they had static initialization, which means arithmetic members become zero and pointer members become null pointers.

## Designated array initializers

An array designator names an index. Unspecified elements between the highest index and the start are zero-initialized.

```c
int weekday_hours[7] = {
    [0] = 0,
    [1] = 8,
    [2] = 8,
    [3] = 8,
    [4] = 8,
    [5] = 6
};
```

The final element at index 6 is initialized to zero. Array designators are useful for lookup tables, but avoid sparse arrays that make memory usage surprising.

## Compound literals

A compound literal looks like a cast followed by an initializer. At block scope, the unnamed object lasts until the end of the enclosing block.

```c
struct Point { int x; int y; };

int distance_is_origin(struct Point point)
{
    return point.x == 0 && point.y == 0;
}

int main(void)
{
    return distance_is_origin((struct Point){ .x = 0, .y = 0 }) ? 0 : 1;
}
```

The compound literal is an object, so it can also be addressed when the pointer does not outlive the object:

```c
const struct Point *origin = &(struct Point){ .x = 0, .y = 0 };
```

Do not return that block-scope pointer from its function or store it somewhere that outlives the block. The object lifetime ends with the block. File-scope compound literals have static storage duration.

## Solved review questions

1. **What happens to an omitted member in a designated initializer?** It is initialized to zero or a null pointer as appropriate.
2. **Can a pointer to a block-scope compound literal safely escape its block?** No. The pointed-to object's lifetime ends at the end of that block.

## Solved exercises

1. **Initialize a point at `(4, 9)` by name.** Use `struct Point p = { .y = 9, .x = 4 };`.
2. **Set only the last element of an array.** `int flags[5] = { [4] = 1 };` initializes indexes 0 through 3 to zero and index 4 to one.

## Solved coding challenge: pass a temporary configuration

```c
struct DisplayOptions { int width; int height; int color; };

int valid_display(struct DisplayOptions options)
{
    return options.width > 0 && options.height > 0 &&
           (options.color == 0 || options.color == 1);
}

int configure_demo(void)
{
    return valid_display((struct DisplayOptions){
        .width = 800,
        .height = 600,
        .color = 1
    });
}
```

`configure_demo` returns 1. The compound literal remains alive for the full function call, and named fields make each setting clear. Compile in C99 or later mode.

## References

- [Designated initializers](https://en.cppreference.com/w/c/language/aggregate_initialization)
