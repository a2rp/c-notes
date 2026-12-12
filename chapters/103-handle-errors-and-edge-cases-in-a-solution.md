# 103 - Handle Errors and Edge Cases in a Solution

**Course section:** Problem solving

**Prerequisites:** Chapter 099 - Report and Handle C Errors, Chapter 102 - Turn a Problem into a Logic Plan

**Core idea:** Robust programs define what happens for invalid input, empty data, boundary values, and failed operations. Handle those cases explicitly before relying on the normal path.

| [Previous: Turn a Problem into a Logic Plan](102-turn-a-problem-into-a-logic-plan.md) | [All chapters](../README.md) | [Next: Test a C Solution with Planned Cases](104-test-a-c-solution-with-planned-cases.md) |
| --- | :---: | --- |

## Separate normal and exceptional paths

Check preconditions near the start of a function. Returning early for invalid arguments keeps the main algorithm easier to read.

```c
int average(const int *values, size_t count, double *result)
{
    if (values == NULL || result == NULL || count == 0) return 0;
    long total = 0;
    for (size_t i = 0; i < count; i++) total += values[i];
    *result = (double)total / count;
    return 1;
}
```

This function rejects an empty input because an average is undefined for zero values. It assumes the total fits in `long`; a production interface should define how that range is guaranteed or checked.

## Treat boundaries as first-class cases

For a buffer of capacity `capacity`, valid indexes range from zero to `capacity - 1` when capacity is nonzero. For an empty buffer, there is no valid element index.

```c
if (index >= length) {
    /* Reject the requested element. */
} else {
    use(items[index]);
}
```

Check an index before access. Avoid computing `length - 1` until you know length is nonzero, because unsigned subtraction at zero wraps to a large value.

## Handle resource failures

Allocation, file opening, and input operations can fail. A failed operation must not be treated as though it produced valid data.

```c
FILE *file = fopen(path, "r");
if (file == NULL) {
    return 0;
}
```

If other resources were already acquired, release them on this path. A cleanup function or one cleanup section can keep ownership consistent.

## Avoid hidden assumptions

Do not assume that input is numeric, strings fit, arrays are nonempty, pointers are valid, or arithmetic cannot overflow unless the interface guarantees it. Write each assumption down and either validate it or make it a documented precondition.

## Return useful status

Use a status value or documented error code for failure. If zero is a valid result, do not use zero as an undocumented failure signal.

```c
enum ParseStatus { PARSE_OK, PARSE_INVALID, PARSE_RANGE };
```

Separate statuses can help callers decide whether to ask again, show a message, or stop.

## Solved review questions

1. **Why handle invalid arguments before the main algorithm?** It prevents unsafe work and makes normal-path logic clearer.
2. **Why is `index < length` checked before `items[index]`?** It establishes that the requested index is in the logical array range.
3. **What is risky about `length - 1` when length is `size_t` and zero?** Unsigned arithmetic wraps instead of producing a negative value.
4. **What must happen after a failed resource operation?** Do not use missing data; report or return failure and clean up prior resources.
5. **What makes a precondition acceptable?** It is explicit, enforced by the caller contract, and all callers actually satisfy it.

## Solved exercises

1. **An average receives count zero. What should it do?** Return a failure status because there is no defined average.
2. **A string may exceed its destination. What should be checked?** Its length and available destination capacity before copying.
3. **Why not return 0 to signal failure if the function computes a valid count?** Zero may itself be a valid count; use a separate status convention.
4. **A file open fails after a buffer was allocated. What must happen?** Release the buffer and report or return the file error.

## Solved coding challenge

Implement a bounded array read helper that refuses indexes outside the logical length.

```c
int get_item(const int *items, size_t length, size_t index, int *result)
{
    if (items == NULL || result == NULL || index >= length) {
        return 0;
    }
    *result = items[index];
    return 1;
}
```

Include `<stddef.h>`. The function checks the boundary before access and leaves `*result` unchanged on failure. The caller must provide a valid array containing `length` elements.

| [Previous: Turn a Problem into a Logic Plan](102-turn-a-problem-into-a-logic-plan.md) | [All chapters](../README.md) | [Next: Test a C Solution with Planned Cases](104-test-a-c-solution-with-planned-cases.md) |
| --- | :---: | --- |

## References

- [C error handling](https://en.cppreference.com/w/c/error)
