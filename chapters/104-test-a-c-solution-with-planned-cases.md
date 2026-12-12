# 104 - Test a C Solution with Planned Cases

**Course section:** Problem solving

**Prerequisites:** Chapter 101 - Solve Problems with a Clear Process, Chapter 103 - Handle Errors and Edge Cases in a Solution

**Core idea:** A test compares an expected behavior with the program's actual behavior. Plan ordinary, boundary, invalid, and failure cases, then preserve cases that catch defects.

| [Previous: Handle Errors and Edge Cases in a Solution](103-handle-errors-and-edge-cases-in-a-solution.md) | [All chapters](../README.md) | [Next: Build a Small C Console Project](105-build-a-small-c-console-project.md) |
| --- | :---: | --- |

## Choose tests from the requirements

For a function that classifies an integer as positive, negative, or zero, use one example from each category. Add boundary-adjacent values such as -1 and 1.

| Input | Expected category |
| ---: | --- |
| -1 | Negative |
| 0 | Zero |
| 1 | Positive |

Each test should have a clear expected result, not merely exercise a line of code.

## Test boundaries and invalid values

If a function accepts scores from zero through 100, test 0 and 100 as valid boundaries, plus -1 and 101 as invalid. For an empty array, test count zero if the interface permits it.

Use pairs that differ by one at a boundary. They often catch `>` versus `>=` and `<` versus `<=` mistakes.

## Write a simple assertion helper

Small test programs can use `assert` from `<assert.h>`. An assertion stops the test when its condition is false.

```c
#include <assert.h>

int clamp_score(int score)
{
    if (score < 0) return 0;
    if (score > 100) return 100;
    return score;
}

int main(void)
{
    assert(clamp_score(-1) == 0);
    assert(clamp_score(0) == 0);
    assert(clamp_score(65) == 65);
    assert(clamp_score(100) == 100);
    assert(clamp_score(101) == 100);
}
```

Assertions are primarily a development check. Defining `NDEBUG` disables them, so do not use `assert` as the only validation for untrusted runtime input.

## Test failures as well as success

For a parser, include a valid number, empty text, trailing letters, and a value outside the allowed range. For file operations, consider a missing file and a destination that cannot be written.

When testing allocation failure is impractical, keep the failure path simple and review it carefully. Do not silently assume allocation always succeeds.

## Keep a regression case

When a test exposes a bug, keep that input in the test suite. After making a fix, run the same case and related cases to guard against regressions.

## Solved review questions

1. **What should a test compare?** Actual behavior with a specific expected behavior.
2. **Why test a boundary and its neighbor?** It reveals off-by-one errors and incorrect inclusive/exclusive comparisons.
3. **Is `assert` a substitute for validating user input?** No. It may be disabled and is meant for development assumptions.
4. **What is a regression test?** A previously failing case retained to prevent the defect from returning.
5. **Why test invalid input?** It verifies the program rejects or handles input outside its contract safely.

## Solved exercises

1. **Plan tests for a function accepting values 1-9.** Test 1 and 9, ordinary 5, and invalid 0 and 10.
2. **A test expects 7 but gets 8. What should be checked?** The specification, input setup, algorithm state, and first point where actual behavior diverges.
3. **Should one successful test prove correctness?** No. Select multiple cases based on requirements and boundaries.
4. **What should happen to the test that found a bug after it is fixed?** Keep it as a regression test.

## Solved coding challenge

Write a test driver for a function that returns the larger of two integers.

```c
#include <assert.h>

int larger(int left, int right)
{
    return left > right ? left : right;
}

int main(void)
{
    assert(larger(3, 7) == 7);
    assert(larger(7, 3) == 7);
    assert(larger(4, 4) == 4);
    assert(larger(-8, -2) == -2);
}
```

The cases cover either argument being larger, equal values, and negative values. Compile the test as a normal C program and run it; a successful run finishes without an assertion failure.

| [Previous: Handle Errors and Edge Cases in a Solution](103-handle-errors-and-edge-cases-in-a-solution.md) | [All chapters](../README.md) | [Next: Build a Small C Console Project](105-build-a-small-c-console-project.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
