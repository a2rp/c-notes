# 139 - Build and Verify C Programs with Quality Tools

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 003 - Set Up a C Compiler, 104 - Test a C Solution with Planned Cases, 127 - Understand Compilation and Linking

**Core idea:** A repeatable build and a layered verification process catch mistakes earlier. Compiler warnings, tests, sanitizers, static analysis, and a debugger each reveal different classes of problems.

| [Previous: Use Essential C Library Utilities Safely](138-use-essential-c-library-utilities-safely.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## Use warnings as part of the build

Start with a selected language standard and useful warnings:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow main.c -o app
```

Warnings can reveal suspicious conversions, unused values, and portability concerns. Fix the cause when possible. Do not silence a warning without understanding why it appears.

## Make the build repeatable

A Makefile records how to build the program. Recipe lines must begin with a tab.

```make
CC = cc
CFLAGS = -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow

app: main.c meter.c meter.h
	$(CC) $(CFLAGS) main.c meter.c -o app

clean:
	rm -f app
```

Run `make` to build and `make clean` to remove the generated executable. On Windows, the shell command used for cleanup may differ; adapt the recipe to the environment rather than assuming every shell accepts the same command.

## Find memory and undefined behavior bugs with sanitizers

When supported by the compiler and platform, a development build can use sanitizers:

```sh
cc -std=c17 -Wall -Wextra -g -fsanitize=address,undefined main.c -o app
```

AddressSanitizer can find many out-of-bounds and lifetime errors. UndefinedBehaviorSanitizer can detect several forms of undefined behavior. They do not detect every bug and are not substitutes for correct reasoning and tests. Sanitizer availability and behavior vary by compiler and operating system.

## Use static analysis and a debugger

Static analyzers inspect code paths without running the program. A debugger lets you pause execution, inspect variables, and step through functions. A common compiler debug build includes `-g` so the debugger can map machine instructions back to source lines.

When a test fails:

1. Reduce it to the smallest input that still fails.
2. Reproduce it consistently.
3. Inspect values near the first incorrect operation.
4. Fix the root cause, then rerun the focused test and the full test set.

## Solved review questions

1. **Do sanitizers prove that no memory bug exists?** No. They detect many issues on executed paths, but untested paths and other bug classes may remain.
2. **Why include `-g` in a debug build?** It gives a debugger source and symbol information that makes inspection more useful.
3. **Should warnings simply be disabled when inconvenient?** No. Understand the warning and correct the cause or document a justified exception.

## Solved exercises

1. **Compile with warnings and debug symbols.** Use `cc -std=c17 -Wall -Wextra -Wpedantic -g program.c -o program`.
2. **Check a suspected buffer overflow.** Build and run a focused test with AddressSanitizer where it is available, then add a regression test for the failing input.

## Solved coding challenge: add a repeatable verification target

Extend the Makefile with a `test` target that builds a test executable with warnings and debug symbols, then runs it. Keep `clean` responsible for removing both generated binaries. A solution can define `test: tests` followed by a tab-indented `./tests`, with a `tests:` rule that compiles the program and test source files. On Windows, use the executable suffix and run syntax appropriate to the selected shell. The key result is one documented command that rebuilds and runs the same tests consistently.
