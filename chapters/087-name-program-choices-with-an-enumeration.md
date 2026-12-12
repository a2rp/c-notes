# 087 - Name Program Choices with an Enumeration

**Course section:** C enumerations

**Prerequisites:** Chapter 032 - Make a Decision with `if`, Chapter 039 - Select a Named Option with `switch`, Chapter 079 - Model Related Data with a Structure

**Core idea:** An enumeration defines named integer constants for a related set of choices. Names make state and options easier to read than unexplained numeric values.

| [Previous: Understand Structure Memory Padding](086-understand-structure-memory-padding.md) | [All chapters](../README.md) | [Next: Manage Memory During a Program](088-manage-memory-during-a-program.md) |
| --- | :---: | --- |

## Define named choices with `enum`

```c
enum TrafficLight {
    LIGHT_RED,
    LIGHT_YELLOW,
    LIGHT_GREEN
};
```

The names are enumerators. By default, the first has value `0`, and each following enumerator increases by one. The definition introduces the tag `enum TrafficLight`.

## Declare and use an enum variable

```c
enum TrafficLight signal = LIGHT_GREEN;

if (signal == LIGHT_GREEN) {
    puts("Vehicles may move.");
}
```

The code communicates intent more clearly than checking whether `signal == 2`. The enum value is still represented as an integer value in C, not as the text `"LIGHT_GREEN"`.

## Use enum choices in a `switch`

```c
void show_instruction(enum TrafficLight signal)
{
    switch (signal) {
        case LIGHT_RED:
            puts("Stop.");
            break;
        case LIGHT_YELLOW:
            puts("Prepare to stop.");
            break;
        case LIGHT_GREEN:
            puts("Proceed when clear.");
            break;
        default:
            puts("Unknown signal.");
            break;
    }
}
```

The `default` branch handles an unexpected value. An enum variable can contain a value that does not correspond to one of the named enumerators, so code receiving external or untrusted data should validate it.

## Set values explicitly

You can assign an integer constant expression to an enumerator:

```c
enum HttpResult {
    RESULT_OK = 200,
    RESULT_NOT_FOUND = 404,
    RESULT_ERROR = 500
};
```

Explicit values are useful when matching a documented protocol or external representation. If a value is set and the next is omitted, the next enumerator receives one more than the previous value:

```c
enum Level {
    LEVEL_LOW = 10,
    LEVEL_MEDIUM,
    LEVEL_HIGH = 20
};
```

Here the values are 10, 11, and 20. Enumerator names must be unique in their relevant identifier scope, so prefixes such as `LEVEL_` help avoid collisions.

## Give an enum type a shorter alias

`typedef` can provide a convenient type name:

```c
typedef enum {
    MODE_AUTOMATIC,
    MODE_MANUAL
} ControlMode;

ControlMode selected_mode = MODE_MANUAL;
```

The alias removes the need to write `enum` before `ControlMode`. It does not turn the values into strings or enforce a closed set at runtime.

## Store an enum in a structure

An enum can represent the state of a record:

```c
enum TaskState {
    TASK_WAITING,
    TASK_RUNNING,
    TASK_FINISHED
};

struct Task {
    int id;
    enum TaskState state;
};

struct Task backup_job = {
    .id = 42,
    .state = TASK_WAITING
};
```

Then update a state by assigning a named value, such as `backup_job.state = TASK_RUNNING;`.

## Enum representation and output

The C implementation chooses a compatible integer type for an enum, subject to the language's rules and the values it must represent. Do not depend on a particular size or binary representation for portable storage. To display a simple enumerator numerically with `printf`, convert it to `int` and use `%d`; for user-facing output, map each named choice to descriptive text instead.

```c
printf("State value: %d\n", (int)backup_job.state);
```

## Solved review questions

1. **What is an enumerator?** A named integer constant declared inside an `enum` definition.
2. **What are the default values of `LIGHT_RED`, `LIGHT_YELLOW`, and `LIGHT_GREEN`?** `0`, `1`, and `2`.
3. **Does an enum store the text of its name?** No. The enumerator is an integer constant; use a mapping if the program needs text.
4. **What value does `LEVEL_MEDIUM` receive in the example?** `11`, one more than `LEVEL_LOW`.
5. **Should a program assume every enum variable contains one of its named choices?** No. Validate values when they can come from external input or another untrusted source.

## Solved exercises

1. **Define `enum DoorState` with closed, open, and locked choices.** `enum DoorState { DOOR_CLOSED, DOOR_OPEN, DOOR_LOCKED };`.
2. **What default value does `DOOR_LOCKED` get?** `2`.
3. **Define named priorities with explicit values 1, 5, and 9.** `enum Priority { PRIORITY_LOW = 1, PRIORITY_NORMAL = 5, PRIORITY_URGENT = 9 };`.
4. **How can a `switch` handle an unexpected enum value?** Add a `default` case and take a safe fallback action.

## Solved coding challenge

Define an order state and write a function that returns readable text for every known state, with a fallback for invalid values.

```c
enum OrderState {
    ORDER_NEW,
    ORDER_PAID,
    ORDER_SHIPPED,
    ORDER_CANCELLED
};

const char *order_state_name(enum OrderState state)
{
    switch (state) {
        case ORDER_NEW: return "New";
        case ORDER_PAID: return "Paid";
        case ORDER_SHIPPED: return "Shipped";
        case ORDER_CANCELLED: return "Cancelled";
        default: return "Unknown";
    }
}
```

Calling `order_state_name(ORDER_SHIPPED)` returns the string `"Shipped"`. The function centralizes the mapping and returns a safe label for an unexpected value.

| [Previous: Understand Structure Memory Padding](086-understand-structure-memory-padding.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## References

- [Enumeration types](https://en.cppreference.com/w/c/language/enum)
