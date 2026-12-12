# 105 - Build a Small C Console Project

**Course section:** C projects

**Prerequisites:** Chapter 065 - Create Reusable C Functions, Chapter 079 - Model Related Data with a Structure, Chapter 104 - Test a C Solution with Planned Cases

**Core idea:** A small console project combines data modeling, functions, loops, input validation, and testing. This lesson builds a simple reading log with a fixed capacity and clear function responsibilities.

| [Previous: Test a C Solution with Planned Cases](104-test-a-c-solution-with-planned-cases.md) | [All chapters](../README.md) | [Next: Work with Calendar Date and Time](106-work-with-calendar-date-and-time.md) |
| --- | :---: | --- |

## Define the project behavior

The Reading Log stores up to 50 book entries during one run. Each entry has a short title and a number of pages read. The user can add an entry, list entries, or quit. This first version keeps data in memory and loses it when the program closes.

## Model each entry

```c
#define MAX_BOOKS 50
#define TITLE_SIZE 60

struct ReadingEntry {
    char title[TITLE_SIZE];
    unsigned pages;
};
```

The fixed-size arrays make ownership simple for a beginner project. Each title has room for at most `TITLE_SIZE - 1` visible characters plus a terminator.

## Divide responsibilities into functions

Use separate functions for displaying the menu, adding an entry, listing entries, and validating user choice. A function should have a clear purpose and a small interface.

```c
void list_entries(const struct ReadingEntry entries[], size_t count)
{
    if (count == 0) {
        puts("No entries yet.");
        return;
    }
    for (size_t i = 0; i < count; i++) {
        printf("%zu. %s: %u pages\n", i + 1,
               entries[i].title, entries[i].pages);
    }
}
```

The function reads the array without changing it. Include `<stdio.h>` and `<stddef.h>`.

## Add an entry safely

Read a title into a bounded buffer, reject a full list, and ensure the title fits. In a complete program, also parse the page count with `strtoul` or another checked conversion rather than trusting unchecked input.

```c
int add_entry(struct ReadingEntry entries[], size_t *count,
              const char *title, unsigned pages)
{
    if (entries == NULL || count == NULL || title == NULL ||
        *count >= MAX_BOOKS) {
        return 0;
    }

    size_t length = strlen(title);
    if (length == 0 || length >= TITLE_SIZE) return 0;

    strcpy(entries[*count].title, title);
    entries[*count].pages = pages;
    (*count)++;
    return 1;
}
```

Include `<string.h>`. The length check ensures the title and its terminator fit before `strcpy`. A production app should also reject or define whether zero pages are allowed.

## Plan the menu loop

The main loop displays a menu, reads one choice, calls the matching function, and exits when the user selects quit. Invalid choices should show a message and continue without changing stored entries.

```text
while not quitting:
    show menu
    read and validate choice
    if add: collect fields and append
    if list: display stored entries
    if quit: stop loop
```

Keep the input parser separate so malformed text cannot become an accidental menu action.

## Build and test in small steps

1. Compile a program that only defines the structure and prints a menu.
2. Add listing for an empty array.
3. Add one entry and list it.
4. Test a title at the maximum permitted length and one character too long.
5. Fill the list to capacity and confirm another add is rejected.
6. Test invalid menu text and quitting.

## Solved review questions

1. **Why does the first project use fixed capacity?** It keeps allocation and cleanup out of the first multi-feature project while still teaching bounds and capacity.
2. **How many visible characters fit in a 60-byte title array?** At most 59 when a terminating null character is required.
3. **Why check title length before copying?** To keep the title and terminator within the destination array.
4. **What happens to entries when the program exits?** They disappear because this version stores them only in memory.
5. **Why separate menu, add, and list behavior?** Each function has a focused responsibility that can be reasoned about and tested independently.

## Solved exercises

1. **The list contains 50 entries. What should add do?** Return failure and leave existing entries unchanged.
2. **The title length is 59 and the array size is 60. Does it fit?** Yes, because one additional byte is available for the terminator.
3. **What should listing an empty log display?** A clear message such as `No entries yet.`
4. **Name two tests for page-count input.** A valid positive integer and invalid text; also test the maximum allowed value if the program defines one.

## Solved coding challenge

Add a function that calculates the total pages read, using a wider accumulator to reduce overflow risk.

```c
unsigned long total_pages(const struct ReadingEntry entries[], size_t count)
{
    unsigned long total = 0;
    for (size_t i = 0; i < count; i++) {
        total += entries[i].pages;
    }
    return total;
}
```

For this fixed list, the caller ensures `count <= MAX_BOOKS` and every entry is initialized. For unbounded or externally supplied values, define and check a maximum total to prevent overflow.

| [Previous: Test a C Solution with Planned Cases](104-test-a-c-solution-with-planned-cases.md) | [All chapters](../README.md) | [Next: Work with Calendar Date and Time](106-work-with-calendar-date-and-time.md) |
| --- | :---: | --- |

## References

- [GCC documentation](https://gcc.gnu.org/onlinedocs/)
