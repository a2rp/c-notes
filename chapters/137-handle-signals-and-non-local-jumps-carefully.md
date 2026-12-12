# 137 - Handle Signals and Non-local Jumps Carefully

**Course section:** C standards and advanced language topics

**Prerequisites:** Chapters 065 - Give a Task a Reusable Function, 096 - Recognize Common C Errors

**Core idea:** Signals notify a program about events such as an interrupt. Signal handlers have strict limits. `setjmp` and `longjmp` can transfer control non-locally, but can bypass normal cleanup and should be used sparingly.

| [Previous: Coordinate Shared Values with C Atomics](136-coordinate-shared-values-with-c-atomics.md) | [All chapters](../README.md) | [Next: Use Essential C Library Utilities Safely](138-use-essential-c-library-utilities-safely.md) |
| --- | :---: | --- |

## A signal handler should do very little

The standard signal interface is declared in `<signal.h>`. A handler should not call ordinary I/O, allocate memory, or perform complicated work. A common portable pattern is to set a `volatile sig_atomic_t` flag and let the main program respond later.

```c
#include <signal.h>
#include <stdio.h>

static volatile sig_atomic_t stop_requested = 0;

static void handle_interrupt(int signal_number)
{
    (void)signal_number;
    stop_requested = 1;
}

int main(void)
{
    if (signal(SIGINT, handle_interrupt) == SIG_ERR) {
        fputs("Could not install signal handler\n", stderr);
        return 1;
    }

    while (!stop_requested) {
        /* Do a short unit of work, then check the flag again. */
    }

    puts("Stopping cleanly in normal program flow.");
    return 0;
}
```

The handler does one simple assignment. The main program performs output and cleanup after observing the flag. Signal support and exact behavior vary by environment, so test on the target system.

## Use `setjmp` and `longjmp` only with a clear reason

`setjmp` in `<setjmp.h>` saves a point in the current call chain. `longjmp` later returns control to that point, skipping intervening function returns.

```c
#include <setjmp.h>
#include <stdio.h>

static jmp_buf recovery_point;

static void report_problem(void)
{
    longjmp(recovery_point, 1);
}

int main(void)
{
    int result = setjmp(recovery_point);
    if (result == 0) {
        puts("Starting operation");
        report_problem();
    } else {
        puts("Returned to recovery point");
    }
    return 0;
}
```

The output is two lines: `Starting operation` and `Returned to recovery point`. Do not jump into a function that has already returned. Local non-volatile automatic variables modified between `setjmp` and `longjmp` can have indeterminate values after the jump.

Non-local jumps do not run ordinary cleanup code in skipped functions. They can leak allocated memory, leave files open, or violate invariants. Prefer return codes, explicit error propagation, and structured cleanup paths.

## Solved review questions

1. **What should a basic signal handler do?** Set a `volatile sig_atomic_t` flag and return, leaving substantial work to normal program flow.
2. **Does `longjmp` call destructors or close files automatically?** No. C has no automatic cleanup for skipped scopes; design cleanup explicitly.

## Solved exercises

1. **Make the interrupt handler print a message.** Do not print inside the handler. Set the flag, then print after the main loop notices it.
2. **What can happen to a local variable changed before `longjmp`?** If it is a non-volatile automatic object local to the function containing `setjmp`, its value can be indeterminate after the jump.

## Solved coding challenge: request clean shutdown

```c
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>

static volatile sig_atomic_t shutdown_requested = 0;

static void request_shutdown(int signal_number)
{
    (void)signal_number;
    shutdown_requested = 1;
}

int main(void)
{
    FILE *file = fopen("session.log", "w");
    if (file == NULL) return 1;

    char *buffer = malloc(128);
    if (buffer == NULL) {
        fclose(file);
        return 1;
    }

    if (signal(SIGINT, request_shutdown) == SIG_ERR) {
        free(buffer);
        fclose(file);
        return 1;
    }

    while (!shutdown_requested) {
        /* Perform a short unit of work, then check the flag again. */
    }

    fputs("Shutdown requested\n", file);
    free(buffer);
    if (fclose(file) != 0) return 1;
    puts("Stopped cleanly.");
    return 0;
}
```

The handler only sets the flag. Once the loop ends, normal program flow writes the final log entry, releases the allocation, and closes the file. If a work loop can block for a long time, use an appropriate platform or I/O design so it can observe the shutdown request.

## References

- [Signal handling](https://en.cppreference.com/w/c/program/signal)
