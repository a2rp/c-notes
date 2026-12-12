# 003 - Set Up a C Compiler

**Course section:** C foundations

**Prerequisites:** Chapter 001 - Follow a Practical Path into C, Chapter 002 - Understand What C Is

**Core idea:** To run a C program locally, you need a text editor and a compiler. The compiler turns a saved `.c` source file into an executable that you can run from your terminal or IDE.

| [Previous: Understand What C Is](002-understand-what-c-is.md) | [All chapters](../README.md) | [Next: Read and Write Basic C Syntax](004-read-and-write-basic-c-syntax.md) |
| --- | :---: | ---: |

## Choose a setup

You can write C in a plain text editor or an integrated development environment. An IDE combines editing, building, and debugging tools. Whichever editor you choose, make sure the file is saved as plain text with a `.c` extension.

You also need a C compiler. Common choices include:

- GCC or Clang on Linux and macOS.
- A Windows GCC toolchain, such as one provided through MSYS2 or an IDE bundle.
- Microsoft C/C++ Build Tools on Windows, used from a Visual Studio Developer Command Prompt.
- A browser-based C editor for trying short examples before installing local tools.

Choose one toolchain and learn how it starts and builds programs. Avoid mixing headers and libraries from unrelated compiler environments in one project.

## Check whether a compiler is available

Open a terminal and try the command for your chosen compiler:

```sh
gcc --version
```

or:

```sh
clang --version
```

On Windows, a Visual Studio Developer Command Prompt can check for Microsoft's `cl` compiler:

```bat
cl
```

If the command is not recognized, the compiler may not be installed or the terminal may not have its environment configured. For MSVC, open its Developer Command Prompt. For GCC or Clang, follow the install instructions for the operating system and toolchain you selected.

## Create a first source file

Create a folder for practice, then save this program as `hello.c`:

```c
#include <stdio.h>

int main(void)
{
    puts("Hello from my C compiler!");
    return 0;
}
```

Use a text editor's Save As option and verify that the file is actually named `hello.c`, not `hello.c.txt`. Some file managers hide known extensions, so turn on file extensions when checking the name.

## Compile with GCC or Clang

Run this command in the directory containing `hello.c`:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello
```

`-std=c17` requests the C17 language mode from compilers that support it. `-Wall`, `-Wextra`, and `-Wpedantic` enable useful diagnostics. `-o hello` chooses the executable's name.

Run the program:

```sh
./hello
```

On Windows with a GCC-based shell, run `./hello.exe` or `hello.exe`, depending on the terminal. The output should be:

```text
Hello from my C compiler!
```

## Compile with MSVC on Windows

Open a Visual Studio Developer Command Prompt so the compiler can find its headers and libraries. From the folder containing `hello.c`, compile and run:

```bat
cl /W4 hello.c
hello.exe
```

The compiler normally creates `hello.exe`. Support for particular C language standard modes depends on the installed compiler and Windows SDK. Check your toolchain settings before assuming every C17 feature is available.

## Use an IDE build button carefully

An IDE can create a project, select a compiler, and build with a button. Before using it, learn where it saves source files and where it writes executables. If the build fails, read the first relevant error and inspect the indicated line. Do not paste a different solution without understanding why the original failed.

For this course, build one small source file at a time until the lessons introduce multi-file programs. Later, when a chapter needs multiple files, pass all source files to the compiler or configure the project in your IDE.

## Understand the build result

- A compiler error means the compiler could not translate the source as written. Read the file name, line, and diagnostic.
- A warning means the compiler found something worth checking. Correct it when possible.
- A successful build means an executable was produced, not that its behavior is correct.
- A program that runs but prints the wrong result has a logic or data problem that needs testing.

## Solved review questions

1. **What two basic tools are needed to write and run C locally?** A text editor and a C compiler.
2. **What file extension should a C source file use?** `.c`.
3. **What does the `-o hello` option do in the GCC or Clang command?** It names the output executable `hello`.
4. **Why might `cl` fail in a regular Windows terminal but work in a Developer Command Prompt?** The developer prompt sets up paths and environment values required by MSVC.
5. **Does a successful compile prove that the program behaves correctly?** No. Run and test it with suitable inputs.

## Solved exercises

1. **Check a GCC installation.** Run `gcc --version` and read the version output.
2. **Build `hello.c` with Clang and warnings.** Run `clang -std=c17 -Wall -Wextra -Wpedantic hello.c -o hello`.
3. **The file appears as `hello.c.txt`. What went wrong?** The editor or file dialog saved it as a text document with `.txt` after the intended extension. Save it as `hello.c`.
4. **The compiler says `command not found`. What should you check?** Install the selected compiler and ensure its executable is available in the terminal environment, or open the compiler's configured developer terminal.
5. **The compiler emits a warning but also creates an executable. What next?** Read and understand the warning, correct the source if needed, then rebuild and test.

## Solved coding challenge: build a personalized welcome program

Save this as `welcome.c`, compile it using the command for your toolchain, and run it:

```c
#include <stdio.h>

int main(void)
{
    puts("Welcome to C practice.");
    puts("Save your work in a .c file.");
    puts("Compile, run, and inspect the result.");
    return 0;
}
```

Expected output:

```text
Welcome to C practice.
Save your work in a .c file.
Compile, run, and inspect the result.
```

The program uses `puts`, so every string is followed by a newline. Replace one message with your own and rebuild the program to verify that your edit was compiled.

| [Previous: Understand What C Is](002-understand-what-c-is.md) | [All chapters](../README.md) | [Next: Read and Write Basic C Syntax](004-read-and-write-basic-c-syntax.md) |
| --- | :---: | ---: |

## References

- [GCC installation and configuration](https://gcc.gnu.org/install/)
