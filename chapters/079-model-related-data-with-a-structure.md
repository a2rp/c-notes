# 079 - Model Related Data with a Structure

**Course section:** C structures and related types

**Prerequisites:** Chapter 009 - Store Data in C Variables, Chapter 052 - Store Text in a Character Array

**Core idea:** A structure groups named members, possibly of different types, into one value that represents a related record.

| [Previous: Read Text from a File](078-read-text-from-a-file.md) | [All chapters](../README.md) | [Next: Practice Modeling a Structure](080-practice-modeling-a-structure.md) |
| --- | :---: | --- |

## Define a structure type

The `struct` keyword introduces a type with named members:

```c
struct Product {
    char name[40];
    int quantity;
    double unit_price;
};
```

The definition describes a layout. It does not create a `Product` object until a variable is declared.

## Declare an object and access its members

Use the dot operator with a structure object:

```c
struct Product item;
item.quantity = 3;
item.unit_price = 2.75;
```

For the character array, copy text into its existing storage rather than assigning a string to the array:

```c
#include <string.h>

strcpy(item.name, "Notebook");
```

This copy is safe only when the source fits, including its terminating null character. For fixed-size input, validate the length or use a bounded approach.

## Initialize structure members

An initializer can set members at declaration:

```c
struct Product item = {"Notebook", 3, 2.75};
```

C99 and later support designated initializers, which name the fields and make intent clearer:

```c
struct Product replacement = {
    .unit_price = 4.25,
    .name = "Pencil",
    .quantity = 10
};
```

Members not explicitly initialized in an aggregate initializer are initialized to zero. This also means a character array member becomes an empty string when zero-initialized.

## Calculate using a record

```c
double inventory_value(struct Product product)
{
    return product.quantity * product.unit_price;
}
```

Call it with `inventory_value(item)`. Passing a structure by value copies its members for the call. For a large structure, or when a function must modify the original object, a pointer parameter can be more suitable.

## Copy and compare structures

Structures of the same type can be assigned:

```c
struct Product backup = item;
backup.quantity = 0;
```

Changing `backup.quantity` does not change `item.quantity`. Arrays inside the structure are copied as part of structure assignment. C does not provide `==` to compare two complete structure values, so compare the relevant members explicitly.

## Use structures for coherent records

Grouping related values makes function interfaces easier to understand:

```c
struct Point {
    double x;
    double y;
};

double squared_distance(struct Point first, struct Point second)
{
    double dx = first.x - second.x;
    double dy = first.y - second.y;
    return dx * dx + dy * dy;
}
```

The function receives two related coordinates per point instead of four unrelated parameters.

## Solved review questions

1. **What does a structure definition describe?** A new composite type and its named members.
2. **Which operator accesses a member of a structure object?** The dot operator, as in `item.quantity`.
3. **Can C compare whole structures using `first == second`?** No. Compare the members that define the desired equality.
4. **What happens when one structure is assigned to another of the same type?** Its members are copied, including array members.
5. **What does a partially specified aggregate initializer do to remaining members?** It initializes them to zero.

## Solved exercises

1. **Declare a `struct Point` for coordinates `(2.5, 7.0)`.** `struct Point point = {.x = 2.5, .y = 7.0};`.
2. **How do you access the `name` member of `item`?** `item.name`.
3. **What is the inventory value for 3 units at 2.75 each?** `8.25`.
4. **Does changing a copied structure's scalar member alter the original?** No. Assignment made a separate structure value.

## Solved coding challenge

Define a `Book` record and a function that computes the total value of a set of copies.

```c
struct Book {
    char title[60];
    unsigned int copies;
    double price;
};

double book_stock_value(struct Book book)
{
    return book.copies * book.price;
}
```

For `struct Book book = {.title = "C Field Guide", .copies = 4, .price = 12.50};`, the function returns `50.0`. The record keeps the title, quantity, and price together.

| [Previous: Read Text from a File](078-read-text-from-a-file.md) | [All chapters](../README.md) | [Next: Practice Modeling a Structure](080-practice-modeling-a-structure.md) |
| --- | :---: | --- |

## References

- [Structures](https://en.cppreference.com/w/c/language/struct)
