# 097 - Debug a C Program Step by Step

**Course section:** Errors and debugging

**Prerequisites:** Chapter 096 - Recognize Common C Program Errors

**Core idea:** Debugging is a repeatable investigation: reproduce the problem, inspect program state, find the first incorrect step, and verify a focused fix with the same test.

| [Previous: Recognize Common C Program Errors](096-recognize-common-c-program-errors.md) | [All chapters](../README.md) | [Next: Use Null Pointers Intentionally](098-use-null-pointers-intentionally.md) |
| --- | :---: | --- |

## Make the problem reproducible

Write down the input, expected output, actual output, and exact steps that cause the issue. A reliable reproduction makes it possible to tell whether a change fixed the defect.

For example, if a program should sum positive values but prints a wrong result only when the input contains zero, create the smallest test containing that boundary value.

## Reduce the failing case

Remove unrelated inputs and code while keeping the failure. A small example narrows the set of possible causes and is easier to trace manually or in a debugger.

```c
int find_first_positive(const int values[], size_t count)
{
    for (size_t i = 0; i <= count; i++) {
        if (values[i] > 0) return (int)i;
    }
    return -1;
}
```

The condition should be `i < count`; `i <= count` can read one element beyond the array. A minimal test with no positive values may expose the extra read.

## Use print statements with intent

Temporary diagnostic output can reveal values and branches. Print labels and the relevant index or state so output remains readable.

```c
printf("index=%zu value=%d count=%zu\n", i, values[i], count);
```

Remove or reduce temporary debug output after the problem is solved. Do not print an expression that itself performs an unsafe access.

## Step through with a debugger

A debugger can pause at a breakpoint, execute one line at a time, inspect variables, and show the call stack. Common debugger commands differ, but the workflow is:

1. Build with debug information, often using a compiler option such as `-g`.
2. Set a breakpoint near the first suspicious operation.
3. Inspect inputs and local variables before the operation.
4. Step over or into statements until actual state diverges from expected state.
5. Inspect the call stack to learn how execution reached that point.

Compiler and debugger commands vary by platform. Debuggers can help locate a defect but do not automatically prove the fix correct.

## Check return values and boundaries

Many C functions signal failure through a return value. Check allocation results, file operations, input conversion counts, and helper-function status values.

```c
int value;
if (scanf("%d", &value) != 1) {
    /* Input did not contain a usable integer. */
    return 1;
}
```

Test empty input, the smallest and largest allowed values, and one value beyond each boundary when the interface defines limits.

## Confirm the fix with regression tests

Keep the failing case as a test. Then rerun nearby cases to make sure the change did not break correct behavior.

For the loop example, test count values 0, 1, and several elements. If a zero-length array is possible, do not dereference its pointer.

## Solved review questions

1. **Why record exact input and output before editing code?** It creates a repeatable test and distinguishes expected behavior from observed behavior.
2. **What does a debugger breakpoint do?** It pauses execution at a chosen location so state can be inspected.
3. **Why reduce a failing example?** It removes distractions and narrows the likely cause.
4. **When should a temporary print be removed?** After diagnosis, unless it is useful as intentional program output or logging.
5. **What is a regression test?** A test retained to ensure a previously fixed failure does not return.

## Solved exercises

1. **A function behaves incorrectly only for one input. What is the first action?** Capture that input and the expected and actual results so the case can be repeated.
2. **A debugger shows an incorrect variable before the faulty line. Where should you step next?** Continue backward through the execution path to find where it first became incorrect.
3. **Why test the smallest and largest accepted values?** Boundary conditions often reveal off-by-one and range errors.
4. **Does a successful compile prove the program correct?** No. It only indicates that compilation completed; runtime and logic behavior still require tests.

## Solved coding challenge

Use a small diagnostic helper to find the first value below a minimum. It returns `-1` if every value passes or the input is invalid.

```c
int first_below(const int *values, size_t count, int minimum)
{
    if (values == NULL) return -1;
    for (size_t i = 0; i < count; i++) {
        if (values[i] < minimum) return (int)i;
    }
    return -1;
}
```

Include `<stddef.h>`. Test with a null pointer, a zero count, a first element below the minimum, a later element below it, and no matching element. If the array could have more elements than fit in `int`, use a different result type or an output parameter for the index.

| [Previous: Recognize Common C Program Errors](096-recognize-common-c-program-errors.md) | [All chapters](../README.md) | [Next: Use Null Pointers Intentionally](098-use-null-pointers-intentionally.md) |
| --- | :---: | --- |

## References

- [GDB documentation](https://sourceware.org/gdb/documentation/)
