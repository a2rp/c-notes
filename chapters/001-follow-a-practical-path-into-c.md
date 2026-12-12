# 001 - Follow a Practical Path into C

**Course section:** C foundations

**Prerequisites:** Basic computer use. No prior programming experience is required.

**Core idea:** C programs describe instructions that a compiler translates into an executable program. Learning C step by step means understanding the source code, the build process, and how data is represented and used.

| [All chapters](../README.md) | [Next: Understand What C Is](002-understand-what-c-is.md) |
| :---: | ---: |

## What this course will teach

This course begins with small programs and gradually introduces the language features needed to build useful command-line tools. You will learn how to:

- Write and compile C source files.
- Store numbers and characters in variables.
- Make decisions and repeat work with loops.
- Organize values in arrays and text in character arrays.
- Read input carefully and respond to invalid data.
- Work with addresses and pointers without reading or writing outside valid objects.

C gives the programmer direct control over many details of memory and data representation. That makes it useful for understanding how programs work, and it also means that mistakes such as out-of-bounds access can cause serious bugs. The lessons introduce these ideas carefully.

## Source code becomes a program

You write source code in a text file ending with `.c`. A compiler checks and translates that source into an executable. The operating system runs the executable:

```text
main.c  ->  compiler  ->  main executable  ->  program output
```

For a first program, source code might look like this:

```c
#include <stdio.h>

int main(void)
{
    puts("C is ready to run.");
    return 0;
}
```

`#include <stdio.h>` makes standard input and output declarations available. `main` is where a hosted C program begins. `puts` writes a string followed by a newline. Returning `0` tells the environment that the program finished successfully.

## Compile with warnings

When a C compiler is available, compile the example with warnings enabled:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello
```

Run the generated program from the terminal. On many Unix-like systems, run `./hello`; on Windows, the generated file is often `hello.exe`. The exact command depends on the compiler and shell. Chapter 003 covers setup and build commands in more detail.

Warnings can reveal mistakes before a program runs. Read each warning and correct the source when possible. Do not disable warnings just to make the build output look clean.

## Learn in small steps

Each chapter focuses on a connected group of ideas. First, understand the new syntax. Next, trace a short example by hand. Then compile it, change its inputs, and compare the program's behavior with your prediction. A compiler error is feedback about the source, not a reason to copy a replacement without understanding it.

### Example: make the program's result easy to check

```c
#include <stdio.h>

int main(void)
{
    int pages = 120;
    printf("Pages: %d\n", pages);
    return 0;
}
```

This program stores `120` in an integer variable and prints it with `%d`. The output is:

```text
Pages: 120
```

Later chapters explain integer types, formatting, and input in more detail. For now, notice that the format specifier should match the value's type.

## Solved review questions

1. **What does a C compiler do?** It translates C source code into a program the operating system can run, while also checking the source for errors and warnings.
2. **Where does a hosted C program begin?** At the `main` function.
3. **What does `return 0;` commonly communicate from `main`?** That the program completed successfully.
4. **Why enable compiler warnings?** Warnings can point out suspicious code before it causes a runtime problem.
5. **Why should pointer examples be approached carefully?** Invalid memory access can produce unpredictable behavior or corrupt program state.

## Solved exercises

1. **Name a C source file for a greeting program.** Save it as `greeting.c`.
2. **What does `puts("Ready");` print?** It prints `Ready` followed by a newline.
3. **What command builds `main.c` with a C17 compiler into `main`?** `cc -std=c17 -Wall -Wextra -Wpedantic main.c -o main`.
4. **The compiler prints a warning. Should you ignore it because an executable was produced?** No. Read it, understand the issue, and fix the code if the warning identifies a real problem.

## Solved coding challenge: print a three-line study card

Write a program that prints a course title, a topic, and a goal on separate lines:

```c
#include <stdio.h>

int main(void)
{
    puts("C Study Card");
    puts("Topic: variables");
    puts("Goal: compile and understand each example");
    return 0;
}
```

The program uses `puts`, so each message appears on its own line. Compile it with warnings enabled and confirm that the output matches the three messages.

| [All chapters](../README.md) | [Next: Understand What C Is](002-understand-what-c-is.md) |
| :---: | ---: |

## References

- [The C programming language](https://en.cppreference.com/w/c)
