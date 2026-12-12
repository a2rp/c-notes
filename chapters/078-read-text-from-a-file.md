# 078 - Read Text from a File

**Course section:** C file handling

**Prerequisites:** Chapter 054 - Visit String Characters with a Loop, Chapter 076 - Open and Close Files Safely

**Core idea:** Open an existing file for reading, check each read operation's result, process data only after a successful read, and close the stream.

| [Previous: Write Text to a File](077-write-text-to-a-file.md) | [All chapters](../README.md) | [Next: Model Related Data with a Structure](079-model-related-data-with-a-structure.md) |
| --- | :---: | --- |

## Read one line with `fgets`

`fgets` reads at most one less than the buffer capacity, stops after a newline or end-of-file, and adds a null character after the bytes it read.

```c
#include <stdio.h>

int main(void)
{
    FILE *file = fopen("notes.txt", "r");
    if (file == NULL) {
        perror("notes.txt");
        return 1;
    }

    char line[128];
    if (fgets(line, sizeof line, file) != NULL) {
        printf("First part: %s", line);
    }

    int close_failed = fclose(file) == EOF;
    return close_failed;
}
```

The buffer can store at most 127 input characters plus its terminating `\0`. If the file's line is longer, one logical line may require several calls.

## Read until there are no more lines

Use the result of `fgets` as the loop condition. It returns `NULL` when no more characters can be read or when a read error occurs.

```c
char line[128];
while (fgets(line, sizeof line, file) != NULL) {
    printf("%s", line);
}
```

Do not use `while (!feof(file))` as the read loop. End-of-file is detected after a read attempt, so the read function's return value should control the loop.

## Detect read errors separately from end-of-file

After a loop ends, check whether a read error occurred:

```c
if (ferror(file)) {
    perror("Reading notes.txt");
}
```

`feof(file)` can tell you that an end-of-file condition was reached, but it does not replace checking each read function's result. A final line does not have to end with a newline character.

## Read characters with `fgetc`

`fgetc` returns either the next byte converted to `unsigned char` and then to `int`, or the special `EOF` value. Store its result in an `int` so every byte value remains distinguishable from `EOF`.

```c
int character;
while ((character = fgetc(file)) != EOF) {
    putchar(character);
}

if (ferror(file)) {
    perror("Reading file");
}
```

After a successful read, `character` may be converted to `unsigned char` when working with byte values. For text processing, be aware that a byte is not always a complete Unicode character in a multibyte encoding.

## Parse structured input carefully

`fscanf` can read formatted values, but check how many conversions succeeded:

```c
int item_id;
double price;
if (fscanf(file, "%d %lf", &item_id, &price) == 2) {
    printf("Item %d costs %.2f\n", item_id, price);
}
```

For line-oriented input, a common approach is to read a bounded line with `fgets` and then parse it. This makes it easier to detect long lines and handle malformed records.

## Always close an opened file

Close the stream after reading, including when a later operation fails. Closing a read stream can still report a failure, so production code can check the return value.

```c
if (fclose(file) == EOF) {
    perror("Closing input file");
}
```

Call `fclose` only after `fopen` succeeded, and never use `file` afterward.

## Solved review questions

1. **How many characters can `fgets` store in a 128-byte array, excluding its terminator?** At most 127.
2. **What does `fgets` return at end-of-file before reading any new characters?** `NULL`.
3. **Why is `while (!feof(file))` an unreliable read pattern?** The end-of-file flag is set after a read attempt, so the loop can run once more than expected and process invalid data.
4. **Why store `fgetc` in an `int`?** It must represent every byte value and the distinct `EOF` sentinel.
5. **How can a program tell a read error from ordinary end-of-file?** Check `ferror(file)` after the read loop ends.

## Solved exercises

1. **What is the maximum string length stored by `char text[20]` after `fgets(text, sizeof text, file)`?** 19 input characters plus `\0`.
2. **Does `fgets` always remove a newline from the buffer?** No. If it reads a newline within its limit, it stores it in the buffer.
3. **What should a program do if `fscanf(file, "%d %lf", ...)` returns `1`?** Only one conversion succeeded, so treat the record as incomplete or invalid rather than using both values.
4. **Can a file's last line have no newline?** Yes. Process the bytes returned by the successful final read normally.

## Solved coding challenge

Count the number of bytes in a file using `fgetc`. Check for open and read errors, and close the stream.

```c
#include <stdio.h>

int main(void)
{
    FILE *file = fopen("notes.txt", "rb");
    if (file == NULL) {
        perror("notes.txt");
        return 1;
    }

    size_t byte_count = 0;
    int character;
    while ((character = fgetc(file)) != EOF) {
        ++byte_count;
    }

    int read_failed = ferror(file);
    int close_failed = fclose(file) == EOF;
    if (read_failed || close_failed) {
        fputs("Could not read or close notes.txt.\n", stderr);
        return 1;
    }

    printf("Bytes: %zu\n", byte_count);
    return 0;
}
```

For a file containing the five ASCII bytes `Hello`, it prints `Bytes: 5`. Binary mode makes the count refer to bytes as stored, without text newline translation on platforms that distinguish stream modes.

| [Previous: Write Text to a File](077-write-text-to-a-file.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## References

- [fgets](https://en.cppreference.com/w/c/io/fgets)
