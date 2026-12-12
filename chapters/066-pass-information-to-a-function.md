# 066 - Pass Information to a Function

**Course section:** C functions

**Prerequisites:** Chapter 065 - Give a Task a Reusable Function

**Core idea:** Parameters describe the information a function needs. Arguments are the values supplied at a call, and C passes each argument by value.

| [Previous: Give a Task a Reusable Function](065-give-a-task-a-reusable-function.md) | [All chapters](../README.md) | [Next: Update Caller Data Through a Pointer](067-update-caller-data-through-a-pointer.md) |
| --- | :---: | --- |

## Parameters and arguments

Parameters are named variables in a function definition. Arguments are expressions supplied when calling that function.

```c
int multiply(int left, int right)
{
    return left * right;
}

int answer = multiply(6, 7);
```

Here `left` and `right` are parameters. `6` and `7` are arguments. The function returns `42`.

## Match argument types to parameter types

The compiler converts compatible argument values to parameter types, but implicit conversions can lose information. Use types that describe the intended data and convert deliberately when needed.

```c
double price_with_tax(double price, double tax_rate)
{
    return price + price * tax_rate;
}

double total = price_with_tax(25.0, 0.08);
```

The result is `27.0`. Passing `25` and `0` as integer arguments would not express the same tax rate because integer arithmetic and conversions can discard fractions.

## Pass multiple values in a clear order

```c
double rectangle_area(double width, double height)
{
    return width * height;
}

double area = rectangle_area(3.0, 8.0);
```

Both parameters have the same type, so order still matters. Prefer descriptive names and keep parameter lists understandable.

## An argument is evaluated for the call

Arguments may be variables or expressions:

```c
int base = 10;
int result = multiply(base, base + 2);
```

`result` is `120`. Avoid depending on a particular evaluation order when separate arguments have side effects. For example, do not modify the same variable in multiple arguments of one call.

## C passes ordinary values by value

The function receives its own parameter object initialized from the argument's value. Assigning to the parameter does not assign to the caller's variable.

```c
void set_to_zero(int number)
{
    number = 0;
}

int score = 85;
set_to_zero(score);
```

After the call, `score` is still `85`. A pointer argument can let a function access a caller object; the next chapter covers that technique.

## Use `(void)` for no parameters

In a function declaration or definition, write `(void)` to state explicitly that the function accepts no arguments:

```c
void show_status(void)
{
    puts("Ready");
}
```

This communicates the interface and helps the compiler check calls.

## Solved review questions

1. **What is a parameter?** A named local variable listed in a function definition that receives an argument value.
2. **What is an argument?** A value or expression provided in a function call.
3. **What does `multiply(6, 7)` return for the example above?** `42`.
4. **Does assigning to an `int` parameter change the caller's integer?** No. The parameter is a separate object initialized by value.
5. **How should a function with no parameters be written in modern C?** Use an empty parameter list containing `void`, such as `int read_count(void)`.

## Solved exercises

1. **Write a function that adds three integers.** `int sum_three(int a, int b, int c) { return a + b + c; }`.
2. **What is `discounted_price(100.0, 0.15)` if it returns `price * (1.0 - rate)`?** `85.0`.
3. **Does `replace(value)` change `value` if `replace` assigns to its integer parameter?** No. It changes only the function's parameter object.
4. **Write a no-argument function returning 1.** `int one(void) { return 1; }`.

## Solved coding challenge

Write a function that converts a quantity and unit price into a subtotal, then add a fixed delivery charge in `main`.

```c
#include <stdio.h>

double subtotal(int quantity, double unit_price)
{
    return quantity * unit_price;
}

int main(void)
{
    double items = subtotal(3, 4.50);
    double total = items + 2.00;
    printf("Items: %.2f\nTotal: %.2f\n", items, total);
    return 0;
}
```

The output is `Items: 13.50` and `Total: 15.50`. The function takes two input values and returns one calculated value.

| [Previous: Give a Task a Reusable Function](065-give-a-task-a-reusable-function.md) | [All chapters](../README.md) | [Next: Update Caller Data Through a Pointer](067-update-caller-data-through-a-pointer.md) |
| --- | :---: | --- |

## References

- [Function parameters](https://en.cppreference.com/w/c/language/function)
