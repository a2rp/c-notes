# 002 - Understand What C Is

**Course section:** C foundations

**Prerequisites:** Chapter 001 - Follow a Practical Path into C

**Core idea:** C is a general-purpose language in which you write explicit instructions, compile them for a target environment, and build programs that can work close to the operating system and hardware.

| [Previous: Follow a Practical Path into C](001-follow-a-practical-path-into-c.md) | [All chapters](../README.md) | [Next: Set Up a C Compiler](003-set-up-a-c-compiler.md) |
| --- | :---: | ---: |

## What is C?

C is a compiled, general-purpose programming language. A C program is usually organized around functions that operate on data. The language is small compared with many application frameworks, but it can be used to build everything from command-line tools to parts of operating systems and embedded software.

C is useful for learning how data is represented, how functions use memory, and how a program interacts with its environment. Those abilities also make correctness important. C does not automatically check every array access or manage every allocation for you.

## What do people build with C?

C is used where low-level control, portability, or predictable performance matters. Examples include:

- Operating-system components and command-line utilities.
- Firmware and software running on microcontrollers.
- Libraries and runtime components used by other programs.
- Parsers, compression tools, and performance-sensitive components.
- Small programs for learning algorithms and data representation.

The right language depends on the problem. C is not automatically the best choice for every application. It is valuable when its control and small runtime model are useful, and as a way to understand fundamental programming concepts.

## C and C++ are distinct languages

C and C++ share some syntax and history, but they have different language rules, libraries, and features. A file written for one language may not compile as the other. C commonly uses functions and structs to organize code. C++ adds features such as classes, templates, and its own standard library.

Do not assume that every valid C program is also a valid modern C++ program, or the reverse. Compile C source files with a C compiler mode and use the file extension `.c` for C source.

## A small C program

```c
#include <stdio.h>

int main(void)
{
    int minutes = 25;
    printf("Today I practiced C for %d minutes.\n", minutes);
    return 0;
}
```

This program uses a standard library function to print a message. The `%d` conversion specifier tells `printf` to format the corresponding integer argument. The `\n` escape begins a new output line.

Output:

```text
Today I practiced C for 25 minutes.
```

## Source, compiler, and executable

The `.c` file is source code that a human can read. A compiler translates it into machine instructions for a target system. The resulting executable runs under an operating system that provides the program's environment. A program compiled for one target may not run on a different target without rebuilding or using a compatible toolchain.

Compilation can detect syntax and type-related problems, but a successful build does not prove that the program is correct. The program still needs to be tested with useful inputs.

## Solved review questions

1. **What kind of language is C?** A general-purpose compiled programming language.
2. **Name two areas where C can be useful.** Embedded firmware and command-line or operating-system tools are two examples.
3. **Are C and C++ the same language?** No. They share some syntax, but have different language rules and libraries.
4. **Does successful compilation prove that a program is correct?** No. It proves only that the compiler accepted the source under the selected build settings.
5. **Why can a compiled program fail to run on another system?** Its executable may target a different processor, operating system, or runtime environment.

## Solved exercises

1. **Choose C for a tiny microcontroller that has limited resources.** C may be a suitable choice because it allows close control over data and resources, subject to the platform's toolchain and needs.
2. **A `.cpp` file is compiled with a C++ compiler, but you intended to learn C.** Save the source with a `.c` extension and compile it in C mode.
3. **A program compiles but prints the wrong total. Is the problem solved?** No. Test its behavior, trace the calculation, and correct the logic.
4. **What does the `%d` in the example format?** It formats the corresponding `int` argument as decimal digits.

## Solved coding challenge: make a tiny C profile

Print a short profile with a name, practice topic, and minutes studied:

```c
#include <stdio.h>

int main(void)
{
    const char name[] = "Mira";
    const char topic[] = "C basics";
    int minutes = 30;

    printf("Learner: %s\n", name);
    printf("Topic: %s\n", topic);
    printf("Practice: %d minutes\n", minutes);
    return 0;
}
```

`%s` formats a null-terminated character string and `%d` formats an `int`. Expected output:

```text
Learner: Mira
Topic: C basics
Practice: 30 minutes
```

| [Previous: Follow a Practical Path into C](001-follow-a-practical-path-into-c.md) | [All chapters](../README.md) | [Next: Set Up a C Compiler](003-set-up-a-c-compiler.md) |
| --- | :---: | ---: |

## References

- [C language reference](https://en.cppreference.com/w/c)
