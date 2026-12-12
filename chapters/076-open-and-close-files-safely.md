# 076 - Open and Close Files Safely

**Course section:** C file handling

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 059 - Read and Validate User Input

**Core idea:** C represents an open file stream with a `FILE *`. Open it with a mode that matches your intent, check that opening succeeded, and close it when finished.

| [Previous: Build Callbacks with Function Pointers](075-build-callbacks-with-function-pointers.md) | [All chapters](../README.md) | [Next: Write Text to a File](077-write-text-to-a-file.md) |
| --- | :---: | --- |

## Include the standard I/O header

The `FILE` type and file functions are declared in `<stdio.h>`:

```c
#include <stdio.h>

int main(void)
{
    FILE *file = fopen("notes.txt", "r");
    if (file == NULL) {
        puts("Could not open notes.txt for reading.");
        return 1;
    }

    /* Use the file stream here. */

    if (fclose(file) == EOF) {
        puts("Could not finish closing the file.");
        return 1;
    }
    return 0;
}
```

`FILE` is a library-managed stream type. Treat its pointer as opaque: use standard functions rather than accessing its internal fields.

## Choose the file mode carefully

`fopen` takes a path and a mode string. Common text modes are:

| Mode | Purpose | If the file does not exist |
| --- | --- | --- |
| `"r"` | Read existing content | Opening fails |
| `"w"` | Write from the beginning | Creates it; existing content is discarded |
| `"a"` | Append writes to the end | Creates it |
| `"r+"` | Read and write existing content | Opening fails |
| `"w+"` | Read and write from the beginning | Creates it; existing content is discarded |
| `"a+"` | Read and append writes | Creates it |

The `b` character requests binary mode on systems that distinguish text and binary streams, such as `"rb"` or `"wb"`. Choose a mode before opening because it controls whether data may be read, written, created, or truncated.

## Check the result of `fopen`

`fopen` returns `NULL` when it cannot open the requested stream. Reasons include a missing input file, an invalid path, or insufficient permissions.

```c
FILE *file = fopen("input.txt", "r");
if (file == NULL) {
    perror("input.txt");
    return 1;
}
```

`perror` reports a system error message associated with the most recent library error. Do not call `fclose` when opening failed.

## Understand the working directory

A relative path such as `"notes.txt"` is resolved relative to the program's current working directory, which may differ from the directory containing the source code. An absolute path names a location from the file system root. Prefer paths that your program or user can configure rather than hardcoding a machine-specific location.

```c
FILE *file = fopen("data/notes.txt", "r");
```

This example expects a `data` folder under the process working directory. The folder must already exist for an ordinary `fopen` call to create a file inside it.

## Close every successfully opened stream

Call `fclose` once for each successfully opened stream. It flushes buffered output and releases associated resources. It returns `0` on success and `EOF` on failure.

```c
FILE *file = fopen("report.txt", "w");
if (file == NULL) {
    return 1;
}

/* Read or write through file. */

if (fclose(file) == EOF) {
    return 1;
}
```

For output, checking `fclose` matters because a write error can appear while buffered data is being flushed. Do not use a stream after closing it.

## File opening is not the same as file creation

Opening with `"w"` or `"a"` can create a missing file, but `"w"` also truncates an existing file. Use `"a"` when existing content must remain and new content should be added. This behavior is important before writing anything valuable.

## Solved review questions

1. **Which header declares `FILE` and `fopen`?** `<stdio.h>`.
2. **What does `fopen(path, "r")` do when the path is missing?** It returns `NULL` because read mode requires an existing file.
3. **What is dangerous about opening an existing file with `"w"`?** Its old contents are discarded.
4. **Should a program call `fclose` after `fopen` returned `NULL`?** No. There is no successfully opened stream to close.
5. **Why check `fclose` for an output stream?** Closing flushes buffered output and can report an error that occurred during that flush.

## Solved exercises

1. **Open `settings.txt` for reading and safely handle failure.** `FILE *file = fopen("settings.txt", "r"); if (file == NULL) { return 1; }`.
2. **Which mode preserves existing content and writes at the end?** `"a"`.
3. **Where does `fopen("log.txt", "a")` look for `log.txt`?** In the process's current working directory, unless the path is absolute.
4. **Can an open stream be used after `fclose`?** No. Its stream lifetime has ended.

## Solved coding challenge

Write a small program that opens a log for appending, writes one status line, and checks both writing and closing.

```c
#include <stdio.h>

int main(void)
{
    FILE *file = fopen("activity.log", "a");
    if (file == NULL) {
        perror("activity.log");
        return 1;
    }

    int write_failed = fputs("Program started\n", file) == EOF;
    int close_failed = fclose(file) == EOF;

    if (write_failed || close_failed) {
        fputs("Could not save the log entry.\n", stderr);
        return 1;
    }
    return 0;
}
```

The program creates `activity.log` if needed and preserves previous entries. It exits successfully only when both the write operation and close succeed.

| [Previous: Build Callbacks with Function Pointers](075-build-callbacks-with-function-pointers.md) | [All chapters](../README.md) | [Next: Write Text to a File](077-write-text-to-a-file.md) |
| --- | :---: | --- |

## References

- [fopen and fclose](https://en.cppreference.com/w/c/io/fopen)
