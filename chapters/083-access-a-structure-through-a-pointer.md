# 083 - Access a Structure Through a Pointer

**Course section:** C structures and related types

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 079 - Model Related Data with a Structure

**Core idea:** A pointer can hold the address of a structure object. Use `->` to access a member through that pointer, and validate the pointer before dereferencing it.

| [Previous: Store Records in an Array of Structures](082-store-records-in-an-array-of-structures.md) | [All chapters](../README.md) | [Next: Share Storage with a Union](084-share-storage-with-a-union.md) |
| --- | :---: | --- |

## Point to a structure object

```c
#include <stddef.h>

struct Sensor {
    int id;
    double temperature;
};

struct Sensor sensor = {.id = 17, .temperature = 21.5};
struct Sensor *sensor_pointer = &sensor;
```

`sensor_pointer` stores the address of `sensor`. The pointed-to object must stay alive while the pointer is used.

## Use the arrow operator

The expression `sensor_pointer->temperature` accesses a member through a pointer. It is shorthand for `(*sensor_pointer).temperature`.

```c
printf("Sensor %d: %.1f C\n",
       sensor_pointer->id,
       sensor_pointer->temperature);
```

The parentheses in `(*sensor_pointer).temperature` matter because the dot operator binds more tightly than unary `*`.

## Update a member through a pointer

```c
sensor_pointer->temperature = 22.0;
```

This changes `sensor.temperature` because the pointer refers to that object. A function can accept the pointer to update the caller's structure:

```c
int set_temperature(struct Sensor *sensor, double value)
{
    if (sensor == NULL) {
        return 0;
    }
    sensor->temperature = value;
    return 1;
}
```

The pointer argument itself is passed by value, but it points to the caller's record, so member updates are visible to the caller.

## Use `const` for read-only access

```c
double read_temperature(const struct Sensor *sensor)
{
    if (sensor == NULL) {
        return 0.0;
    }
    return sensor->temperature;
}
```

The `const` qualifier prevents this function from modifying the structure through `sensor`. This example uses zero as a fallback; an interface that needs to distinguish a real zero from invalid input can return a status and write through a separate output pointer.

## Walk through an array with a pointer

An array of structures can be passed as a pointer to its first element. Indexing works with the pointer parameter:

```c
void print_sensors(const struct Sensor *sensors, size_t count)
{
    if (sensors == NULL) {
        return;
    }
    for (size_t index = 0; index < count; ++index) {
        printf("%d: %.1f\n", sensors[index].id,
               sensors[index].temperature);
    }
}
```

This needs `<stddef.h>` for `size_t` and `<stdio.h>` for `printf`. The caller must pass the true number of elements.

## Common pointer mistakes

- Dereferencing a null pointer is invalid.
- Returning a pointer to a local non-static structure creates a dangling pointer.
- Using `->` on a structure object instead of a pointer is a type error. Use `.` for an object and `->` for a pointer.
- A pointer to `const struct Sensor` can read members, but cannot modify them through that pointer.

## Solved review questions

1. **What does `sensor_pointer->id` mean?** Access member `id` from the structure pointed to by `sensor_pointer`.
2. **What is the equivalent spelling using `*` and `.`?** `(*sensor_pointer).id`.
3. **Which operator accesses a member on a structure value?** Dot, as in `sensor.id`.
4. **Does passing a structure pointer make the pointer itself pass by reference?** No. The pointer value is copied, but it still points to the caller's structure.
5. **Can a `const struct Sensor *` change `temperature` through that pointer?** No.

## Solved exercises

1. **Given `struct Sensor *p`, how do you set member `id` to 5?** `p->id = 5;`, provided `p` points to a valid writable object.
2. **What does `(*p).temperature` access?** The `temperature` member of the structure pointed to by `p`.
3. **Why must a function not return the address of its ordinary local `struct Sensor`?** The local object's lifetime ends when the function returns.
4. **What should an array-processing function receive in addition to `const struct Sensor *sensors`?** The number of elements, such as a `size_t count`.

## Solved coding challenge

Write a function that raises a sensor's alarm threshold by a delta, rejecting a null pointer and a negative delta.

```c
struct Sensor {
    int id;
    double temperature;
    double alarm_threshold;
};

int raise_threshold(struct Sensor *sensor, double delta)
{
    if (sensor == NULL || delta < 0.0) {
        return 0;
    }
    sensor->alarm_threshold += delta;
    return 1;
}
```

With a threshold of `30.0` and delta `2.5`, the function sets the member to `32.5` and returns `1`. The example assumes finite numeric inputs; production validation should enforce the application's full range rules.

| [Previous: Store Records in an Array of Structures](082-store-records-in-an-array-of-structures.md) | [All chapters](../README.md) | [Next: Share Storage with a Union](084-share-storage-with-a-union.md) |
| --- | :---: | --- |

## References

- [Structure and union member access](https://en.cppreference.com/w/c/language/operator_member_access)
