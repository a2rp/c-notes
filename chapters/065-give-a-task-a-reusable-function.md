# 065 - Give a Task a Reusable Function

**Course section:** C functions

**Prerequisites:** Chapter 004 - Read and Write Basic C Syntax, Chapter 043 - Repeat a Counted Task with `for`

**Core idea:** A function gives a named task a clear boundary. Define the task once, then call it whenever the program needs that behavior.

| [Previous: Point to a Pointer](064-point-to-a-pointer.md) | [All chapters](../README.md) | [Next: Pass Information to a Function](066-pass-information-to-a-function.md) |
| --- | :---: | --- |

## Why split work into functions?

A program can place every instruction inside `main`, but that quickly becomes hard to scan and reuse. A function names one job, such as printing a heading or calculating a total.

```c
#include <stdio.h>

void print_welcome(void)
{
    printf("Welcome to the garden planner.\n");
}

int main(void)
{
    print_welcome();
    print_welcome();
    return 0;
}
```

The function is defined once and called twice. `void` before its name means it does not return a value. `(void)` means it takes no arguments.

## Define, call, and return

A function definition has a return type, a name, a parameter list, and a body. A call uses the name followed by parentheses.

```c
int double_value(int value)
{
    return value * 2;
}

int main(void)
{
    int result = double_value(12);
    printf("Double: %d\n", result);
    return 0;
}
```

The call supplies `12`. The function's local parameter `value` receives that value, and `return` sends `24` to the caller.

## Use a function for a calculation

```c
double rectangle_area(double width, double height)
{
    return width * height;
}

int main(void)
{
    double area = rectangle_area(4.5, 3.0);
    printf("Area: %.1f\n", area);
    return 0;
}
```

The function can be used with different inputs without copying its formula:

```c
double small_plot = rectangle_area(2.0, 5.0);
double large_plot = rectangle_area(8.0, 6.0);
```

## Keep each function focused

A useful function usually has one clear responsibility. For example, separate a calculation from printing its result:

```c
int total_minutes(int hours, int minutes)
{
    return hours * 60 + minutes;
}

void print_duration(int minutes)
{
    printf("Duration: %d minutes\n", minutes);
}

int main(void)
{
    int duration = total_minutes(2, 15);
    print_duration(duration);
    return 0;
}
```

This makes the calculation reusable in a different output format. A function can call another function as well.

## A `void` function can perform an action

Use a `void` return type when the function performs a task but does not need to produce a value for the caller.

```c
void print_line(void)
{
    puts("--------------------");
}
```

`return;` can exit a `void` function early. A value-returning function must return a value compatible with its declared return type on every path that reaches its end.

## Avoid repeating logic

Instead of writing the same tax calculation in several places, make it a function:

```c
double add_service_fee(double price)
{
    return price * 1.08;
}
```

Changing the rule in one function then updates every call site. Name functions with verbs or clear actions, such as `calculate_total` or `print_summary`.

## Solved review questions

1. **What is a function?** A named block of code that performs a defined task and can be called from another part of the program.
2. **What does `void` mean in `void show_menu(void)`?** The first `void` means the function returns no value; the `void` inside parentheses means it takes no arguments.
3. **What does `return answer;` do?** It ends the current function and sends `answer` back to its caller.
4. **Why use a function instead of copying a calculation?** One implementation can be reused, tested, and updated consistently.
5. **Can a function call another function?** Yes. A function may call another function whose declaration is visible at that point.

## Solved exercises

1. **Write a function that prints `Ready`.** `void print_ready(void) { puts("Ready"); }` and call it as `print_ready();`.
2. **Return the cube of an integer.** `int cube(int value) { return value * value * value; }`. For `cube(3)`, the result is `27`.
3. **Calculate the average of two `double` values.** `double average(double first, double second) { return (first + second) / 2.0; }`.
4. **Should a function that calculates a result use `void`?** No. Declare the result type, such as `int` or `double`, and return the calculated value.

## Solved coding challenge

Create a small delivery estimate program. A helper function returns the delivery cost from distance and cost per kilometer; `main` prints the result.

```c
#include <stdio.h>

double delivery_cost(double distance_km, double cost_per_km)
{
    return distance_km * cost_per_km;
}

int main(void)
{
    double cost = delivery_cost(7.5, 2.4);
    printf("Delivery cost: %.2f\n", cost);
    return 0;
}
```

The solved output is `Delivery cost: 18.00`. The calculation lives in one reusable function, while `main` handles the specific input and display.

| [Previous: Point to a Pointer](064-point-to-a-pointer.md) | [All chapters](../README.md) | [Next: Pass Information to a Function](066-pass-information-to-a-function.md) |
| --- | :---: | --- |

## References

- [Function definitions](https://en.cppreference.com/w/c/language/function_definition)
