# 077 - Write Text to a File

**Course section:** C file handling

**Prerequisites:** Chapter 076 - Open and Close Files Safely, Chapter 009 - Store Data in C Variables

**Core idea:** Open a stream in a write-capable mode, send text through file output functions, check for errors, and close the stream to flush buffered data.

| [Previous: Open and Close Files Safely](076-open-and-close-files-safely.md) | [All chapters](../README.md) | [Next: Read Text from a File](078-read-text-from-a-file.md) |
| --- | :---: | --- |

## Write formatted text with `fprintf`

`fprintf` works like `printf`, but sends the formatted result to a `FILE *` stream.

```c
#include <stdio.h>

int main(void)
{
    FILE *file = fopen("summary.txt", "w");
    if (file == NULL) {
        perror("summary.txt");
        return 1;
    }

    int failed = fprintf(file, "Items: %d\nCost: %.2f\n", 4, 19.50) < 0;
    int close_failed = fclose(file) == EOF;
    return failed || close_failed;
}
```

The file receives two lines. The conversion specifiers must match the argument types, just as with `printf`.

## Write a string with `fputs`

`fputs` writes a null-terminated string to a stream. It does not automatically add a newline.

```c
if (fputs("First note\n", file) == EOF) {
    /* Handle the write error. */
}
```

Add `\n` when a line break is wanted. Newline representation in a text stream can be translated by the platform.

## Write one character with `fputc`

`fputc` writes one character and returns the written character converted to `unsigned char`, or `EOF` if a write error occurs.

```c
if (fputc('A', file) == EOF) {
    /* Handle the write error. */
}
```

Use `fputc` when the program naturally produces characters one at a time.

## Understand write and append modes

Opening a file with `"w"` creates it if needed and discards existing contents. Opening with `"a"` creates it if needed and places each write at the end, preserving earlier contents.

```c
FILE *replace = fopen("report.txt", "w");
FILE *add_entry = fopen("activity.log", "a");
```

Always check both results before using the streams. For updates to existing content, choose a mode that matches the file format and operation rather than assuming append and read/write modes behave the same.

## Check writes and final close

Buffered output may not reach the device immediately. Check output function results and `fclose`:

```c
if (fprintf(file, "%s\n", message) < 0) {
    /* Record or report the failure. */
}
if (fclose(file) == EOF) {
    /* A flush or close failure occurred. */
}
```

After `fclose`, the stream must not be used. If a previous write has failed, still close the stream, then report failure to the caller.

## Avoid unsafe formatted output

Use a fixed format string and pass data as arguments:

```c
fprintf(file, "%s\n", user_text);
```

Do not use untrusted text as the format string, such as `fprintf(file, user_text);`, because percent sequences in that text would be interpreted as format directives.

## Solved review questions

1. **Which function writes formatted output to a file stream?** `fprintf`.
2. **Does `fputs` add a newline automatically?** No. Add `\n` to the string when needed.
3. **What happens to an existing file opened with `"w"`?** Its old contents are truncated before writing.
4. **How does `"a"` differ from `"w"`?** Append mode preserves old contents and writes at the end; write mode replaces the old contents.
5. **Why check `fclose` even when each write appeared to succeed?** Buffered data can fail while being flushed during close.

## Solved exercises

1. **Write integer 23 followed by a newline using `fprintf`.** `fprintf(file, "%d\n", 23);` and check that its return value is nonnegative.
2. **Write the text `Done` without a newline using `fputs`.** `fputs("Done", file);`.
3. **Which mode preserves earlier log entries?** `"a"`.
4. **Why is `fprintf(file, user_text)` unsafe for arbitrary text?** The text is treated as a format string and may contain conversion directives.

## Solved coding challenge

Append a named task and its completion percentage to `progress.txt`. Fail if opening, writing, or closing fails.

```c
#include <stdio.h>

int append_progress(const char *task, int percent)
{
    FILE *file = fopen("progress.txt", "a");
    if (file == NULL) {
        return 0;
    }

    int write_failed = fprintf(file, "%s: %d%%\n", task, percent) < 0;
    int close_failed = fclose(file) == EOF;
    return !write_failed && !close_failed;
}
```

For `append_progress("Read chapter", 100)`, it appends `Read chapter: 100%` and returns `1` if writing and closing succeed. The caller should validate `task` and `percent` according to its application rules.

| [Previous: Open and Close Files Safely](076-open-and-close-files-safely.md) | [All chapters](../README.md) | [Next: Read Text from a File](078-read-text-from-a-file.md) |
| --- | :---: | --- |

## References

- [fprintf](https://en.cppreference.com/w/c/io/fprintf)
