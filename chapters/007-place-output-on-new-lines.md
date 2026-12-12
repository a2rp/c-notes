# 007 - Place Output on New Lines

**Course section:** C foundations

**Prerequisites:** Chapter 006 - Print Program Output

**Core idea:** The `\n` escape sequence moves output to a new line. Use it inside a `printf` format string, or choose `puts` when you want to print a whole string followed by a newline.

| [Previous: Print Program Output](006-print-program-output.md) | [All chapters](../README.md) | [Next: Write Helpful C Comments](008-write-helpful-c-comments.md) |
| --- | :---: | ---: |

## Put several lines in one format string

```c
#include <stdio.h>

int main(void)
{
    printf("First line\nSecond line\nThird line\n");
    return 0;
}
```

The backslash and `n` form one escape sequence in the source code. At runtime, each `\n` represents a newline character in the output stream.

Output:

```text
First line
Second line
Third line
```

## Print lines with separate calls

Each call to `puts` automatically ends its output with a newline:

```c
puts("Name: Mira");
puts("Topic: C");
```

This prints two lines. If you write `puts("Name: Mira\n");`, the string already contains a newline and `puts` adds another one, leaving a blank line after it. Use either the newline in the string or the automatic newline from `puts`, not both unless you want a blank line.

## Compare output choices

```c
printf("A");
printf("B\n");
puts("C");
```

The first call does not add a line break, so the second continues on the same line. The second call ends its line with `\n`. The final `puts` prints `C` on the next line and then ends that line too.

Output:

```text
AB
C
```

## Newline and the end of a source line

Pressing Enter in your editor separates source-code lines. That does not automatically add a newline to text passed to `printf`. Use `\n` when the program's output needs a line break:

```c
printf("This is one output line.");
printf("This continues on the same line.");
```

To print two output lines, add the escape sequence:

```c
printf("This is one output line.\n");
printf("This is the next output line.\n");
```

## Solved review questions

1. **What does `\n` represent inside a C string literal?** A newline character.
2. **Does `printf("Ready");` automatically move to a new line?** No.
3. **Does `puts("Ready");` add a newline?** Yes.
4. **Why can `puts("Ready\n");` leave an empty line afterward?** The string has one newline and `puts` adds another.
5. **Does pressing Enter in the source file automatically end `printf` output?** No. Add `\n` or use `puts`.

## Solved exercises

1. **Print `One` and `Two` on separate lines using one call.** Use `printf("One\nTwo\n");`.
2. **Print `Ready` on its own line with `puts`.** Use `puts("Ready");`.
3. **Two `printf` calls print `AB` on one line. What is missing?** Add `\n` to the first format string if the second text should start on the next line.
4. **A `puts` call creates a blank line after every message.** Remove the explicit `\n` from its string unless the blank line is intended.

## Solved coding challenge: format a three-line status report

```c
#include <stdio.h>

int main(void)
{
    printf("Status: ready\n");
    printf("Lessons completed: %d\n", 7);
    printf("Next topic: comments\n");
    return 0;
}
```

Expected output:

```text
Status: ready
Lessons completed: 7
Next topic: comments
```

Each `printf` call explicitly ends its output line with `\n`.

| [Previous: Print Program Output](006-print-program-output.md) | [All chapters](../README.md) | [Next: Write Helpful C Comments](008-write-helpful-c-comments.md) |
| --- | :---: | ---: |

## References

- [Escape sequences](https://en.cppreference.com/w/c/language/escape)
