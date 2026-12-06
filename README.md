# C Notes

A beginner-friendly C study course with 139 numbered chapters. It starts with compiling a small program, then builds toward data types, decisions, loops, arrays, strings, user input, memory addresses, pointers, reusable functions, file handling, structured data, memory management, algorithms, and portable C practices.

Each chapter uses original explanations and examples, followed by solved review questions, solved exercises, and a solved coding challenge. Follow the chapters in order so each idea builds on earlier ones.

## Start here

Begin with [Chapter 001 - Follow a Practical Path into C](chapters/001-follow-a-practical-path-into-c.md). The lessons assume basic computer use but no previous C experience. Chapter 003 explains how to set up a compiler and build a program.

## How to study

1. Read the core idea and prerequisites at the top of each chapter.
2. Type each example into a `.c` file and predict its output before compiling it.
3. Change values and test normal, boundary, and invalid inputs.
4. Try the review questions, exercises, and coding challenge before reading their solutions.
5. Use each chapter's Previous and Next links to keep your place.
6. Compile with warnings enabled. Fix warnings and understand them instead of hiding them.

The examples use standard C and aim to be portable. Compiler commands and available features can differ by operating system. Memory and pointer examples require particular care: only access objects while they are alive and within their valid bounds.

## Build and run a program

Chapter 003 explains compiler setup. If GCC or Clang is installed, a basic local build can look like this:

```sh
cc -std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow main.c -o main
./main
```

On Windows, the output executable is commonly run as `main.exe`. These are local learning commands. A compiler must be installed and available on your terminal's `PATH`.

## Learning path

| Stage | Chapters | Focus |
| --- | --- | --- |
| Foundations | 001-014 | Course path, C basics, setup, syntax, output, comments, and variables |
| Types and expressions | 015-031 | Data types, characters, numbers, constants, operators, and Boolean expressions |
| Decisions and repetition | 032-046 | Conditions, `switch`, loops, nested loops, `break`, and `continue` |
| Arrays, strings, and input | 047-059 | Arrays, strings, string functions, character checks, and user input |
| Memory and pointers | 060-064 | Addresses, pointers, pointer arithmetic, arrays through pointers, and pointer-to-pointer |
| Functions | 065-075 | Function design, parameters, scope, declarations, math, recursion, and function pointers |
| File handling | 076-078 | Open and close files, write text, read lines, and handle file errors |
| Structures and related types | 079-086 | Structure records, nested members, arrays, pointers, unions, type aliases, and padding |
| Enumerations | 087 | Name a fixed set of related choices with `enum` |
| Memory management | 088-095 | Allocate, use, resize, and release dynamic memory safely |
| Errors and problem solving | 096-104 | Diagnose faults, validate input, design logic, and test solutions |
| Projects and C tools | 105-113 | Build complete programs with dates, randomness, macros, modules, and low-level types |
| Data structures and algorithms | 114-125 | Search, sort, and organize data while reasoning about efficiency |
| C standards and advanced language topics | 126-139 | Choose a standard, build programs, manage shared state, use library utilities, and verify code quality |

## Chapter index

### C foundations

- [Chapter 001 - Follow a Practical Path into C](chapters/001-follow-a-practical-path-into-c.md)
- [Chapter 002 - Understand What C Is](chapters/002-understand-what-c-is.md)
- [Chapter 003 - Set Up a C Compiler](chapters/003-set-up-a-c-compiler.md)
- [Chapter 004 - Read and Write Basic C Syntax](chapters/004-read-and-write-basic-c-syntax.md)
- [Chapter 005 - Organize Instructions as C Statements](chapters/005-organize-instructions-as-c-statements.md)
- [Chapter 006 - Print Program Output](chapters/006-print-program-output.md)
- [Chapter 007 - Place Output on New Lines](chapters/007-place-output-on-new-lines.md)
- [Chapter 008 - Write Helpful C Comments](chapters/008-write-helpful-c-comments.md)
- [Chapter 009 - Store Data in C Variables](chapters/009-store-data-in-c-variables.md)
- [Chapter 010 - Format Values for Output](chapters/010-format-values-for-output.md)
- [Chapter 011 - Update a Variable's Value](chapters/011-update-a-variables-value.md)
- [Chapter 012 - Declare Several Related Variables](chapters/012-declare-several-related-variables.md)
- [Chapter 013 - Choose Clear C Variable Names](chapters/013-choose-clear-c-variable-names.md)
- [Chapter 014 - Use Variables in Everyday Calculations](chapters/014-use-variables-in-everyday-calculations.md)

### C data types and constants

- [Chapter 015 - Choose a C Data Type](chapters/015-choose-a-c-data-type.md)
- [Chapter 016 - Store One Character at a Time](chapters/016-store-one-character-at-a-time.md)
- [Chapter 017 - Work with Whole Numbers](chapters/017-work-with-whole-numbers.md)
- [Chapter 018 - Store Decimal Measurements](chapters/018-store-decimal-measurements.md)
- [Chapter 019 - Inspect Type Sizes](chapters/019-inspect-type-sizes.md)
- [Chapter 020 - Match Types to Real Values](chapters/020-match-types-to-real-values.md)
- [Chapter 021 - Explore Additional C Types](chapters/021-explore-additional-c-types.md)
- [Chapter 022 - Convert Between C Types](chapters/022-convert-between-c-types.md)
- [Chapter 023 - Keep Program Values Constant](chapters/023-keep-program-values-constant.md)

### C operators and Boolean logic

- [Chapter 024 - Use Operators to Build Expressions](chapters/024-use-operators-to-build-expressions.md)
- [Chapter 025 - Calculate with Arithmetic Operators](chapters/025-calculate-with-arithmetic-operators.md)
- [Chapter 026 - Update Values with Assignment Operators](chapters/026-update-values-with-assignment-operators.md)
- [Chapter 027 - Compare Values](chapters/027-compare-values.md)
- [Chapter 028 - Combine Conditions with Logical Operators](chapters/028-combine-conditions-with-logical-operators.md)
- [Chapter 029 - Read Operator Precedence Clearly](chapters/029-read-operator-precedence-clearly.md)
- [Chapter 030 - Represent True and False](chapters/030-represent-true-and-false.md)
- [Chapter 031 - Use Boolean Values in Everyday Logic](chapters/031-use-boolean-values-in-everyday-logic.md)

### C decisions

- [Chapter 032 - Make a Decision with `if`](chapters/032-make-a-decision-with-if.md)
- [Chapter 033 - Add an Alternative with `else`](chapters/033-add-an-alternative-with-else.md)
- [Chapter 034 - Choose Among Ranges with `else if`](chapters/034-choose-among-ranges-with-else-if.md)
- [Chapter 035 - Shorten a Simple Choice](chapters/035-shorten-a-simple-choice.md)
- [Chapter 036 - Check a Decision Inside Another Decision](chapters/036-check-a-decision-inside-another-decision.md)
- [Chapter 037 - Combine Decision Rules with Logic](chapters/037-combine-decision-rules-with-logic.md)
- [Chapter 038 - Apply Decisions to Everyday Rules](chapters/038-apply-decisions-to-everyday-rules.md)
- [Chapter 039 - Select a Named Option with `switch`](chapters/039-select-a-named-option-with-switch.md)

### C loops

- [Chapter 040 - Repeat a Task with `while`](chapters/040-repeat-a-task-with-while.md)
- [Chapter 041 - Run a Loop Body Before Checking](chapters/041-run-a-loop-body-before-checking.md)
- [Chapter 042 - Use a Loop for a Practical Process](chapters/042-use-a-loop-for-a-practical-process.md)
- [Chapter 043 - Repeat a Counted Task with `for`](chapters/043-repeat-a-counted-task-with-for.md)
- [Chapter 044 - Place Loops Inside Other Loops](chapters/044-place-loops-inside-other-loops.md)
- [Chapter 045 - Apply Loops to Practical Counts](chapters/045-apply-loops-to-practical-counts.md)
- [Chapter 046 - Stop or Skip a Loop Iteration](chapters/046-stop-or-skip-a-loop-iteration.md)

### C arrays

- [Chapter 047 - Store Several Values in an Array](chapters/047-store-several-values-in-an-array.md)
- [Chapter 048 - Find an Array's Element Count](chapters/048-find-an-arrays-element-count.md)
- [Chapter 049 - Visit Array Elements with a Loop](chapters/049-visit-array-elements-with-a-loop.md)
- [Chapter 050 - Use Arrays in Practical Summaries](chapters/050-use-arrays-in-practical-summaries.md)
- [Chapter 051 - Arrange Data in a Two-Dimensional Array](chapters/051-arrange-data-in-a-two-dimensional-array.md)

### C strings and input

- [Chapter 052 - Store Text in a Character Array](chapters/052-store-text-in-a-character-array.md)
- [Chapter 053 - End a C String with the Null Character](chapters/053-end-a-c-string-with-the-null-character.md)
- [Chapter 054 - Visit String Characters with a Loop](chapters/054-visit-string-characters-with-a-loop.md)
- [Chapter 055 - Write Special Characters in Strings](chapters/055-write-special-characters-in-strings.md)
- [Chapter 056 - Use Standard String Functions](chapters/056-use-standard-string-functions.md)
- [Chapter 057 - Classify and Convert Characters](chapters/057-classify-and-convert-characters.md)
- [Chapter 058 - Store Several Strings in an Array](chapters/058-store-several-strings-in-an-array.md)
- [Chapter 059 - Read and Validate User Input](chapters/059-read-and-validate-user-input.md)

### C memory and pointers

- [Chapter 060 - Inspect a Value's Memory Address](chapters/060-inspect-a-values-memory-address.md)
- [Chapter 061 - Store and Use an Address with a Pointer](chapters/061-store-and-use-an-address-with-a-pointer.md)
- [Chapter 062 - Connect Pointers to Array Elements](chapters/062-connect-pointers-to-array-elements.md)
- [Chapter 063 - Move Through Elements with Pointer Arithmetic](chapters/063-move-through-elements-with-pointer-arithmetic.md)
- [Chapter 064 - Point to a Pointer](chapters/064-point-to-a-pointer.md)

### C functions

- [Chapter 065 - Give a Task a Reusable Function](chapters/065-give-a-task-a-reusable-function.md)
- [Chapter 066 - Pass Information to a Function](chapters/066-pass-information-to-a-function.md)
- [Chapter 067 - Update Caller Data Through a Pointer](chapters/067-update-caller-data-through-a-pointer.md)
- [Chapter 068 - Keep Data in the Right Scope](chapters/068-keep-data-in-the-right-scope.md)
- [Chapter 069 - Declare a Function Before Calling It](chapters/069-declare-a-function-before-calling-it.md)
- [Chapter 070 - Solve Function Design Challenges](chapters/070-solve-function-design-challenges.md)
- [Chapter 071 - Calculate with Standard Math Functions](chapters/071-calculate-with-standard-math-functions.md)
- [Chapter 072 - Give Small Functions an Inline Hint](chapters/072-give-small-functions-an-inline-hint.md)
- [Chapter 073 - Solve Problems with Recursion](chapters/073-solve-problems-with-recursion.md)
- [Chapter 074 - Pass Functions with Function Pointers](chapters/074-pass-functions-with-function-pointers.md)
- [Chapter 075 - Build Callbacks with Function Pointers](chapters/075-build-callbacks-with-function-pointers.md)

### C file handling

- [Chapter 076 - Open and Close Files Safely](chapters/076-open-and-close-files-safely.md)
- [Chapter 077 - Write Text to a File](chapters/077-write-text-to-a-file.md)
- [Chapter 078 - Read Text from a File](chapters/078-read-text-from-a-file.md)

### C structures and related types

- [Chapter 079 - Model Related Data with a Structure](chapters/079-model-related-data-with-a-structure.md)
- [Chapter 080 - Practice Modeling a Structure](chapters/080-practice-modeling-a-structure.md)
- [Chapter 081 - Nest Structures to Describe Related Details](chapters/081-nest-structures-to-describe-related-details.md)
- [Chapter 082 - Store Records in an Array of Structures](chapters/082-store-records-in-an-array-of-structures.md)
- [Chapter 083 - Access a Structure Through a Pointer](chapters/083-access-a-structure-through-a-pointer.md)
- [Chapter 084 - Share Storage with a Union](chapters/084-share-storage-with-a-union.md)
- [Chapter 085 - Give Types a Clear Alias with `typedef`](chapters/085-give-types-a-clear-alias-with-typedef.md)
- [Chapter 086 - Understand Structure Memory Padding](chapters/086-understand-structure-memory-padding.md)

### C enumerations

- [Chapter 087 - Name Program Choices with an Enumeration](chapters/087-name-program-choices-with-an-enumeration.md)

### C memory management

- [Chapter 088 - Manage Memory During a Program](chapters/088-manage-memory-during-a-program.md)
- [Chapter 089 - Allocate Memory for Runtime Data](chapters/089-allocate-memory-for-runtime-data.md)
- [Chapter 090 - Access Allocated Memory Safely](chapters/090-access-allocated-memory-safely.md)
- [Chapter 091 - Resize an Allocation Carefully](chapters/091-resize-an-allocation-carefully.md)
- [Chapter 092 - Release Memory When Finished](chapters/092-release-memory-when-finished.md)
- [Chapter 093 - Store Structures in Dynamic Memory](chapters/093-store-structures-in-dynamic-memory.md)
- [Chapter 094 - Use Dynamic Memory in a Practical Example](chapters/094-use-dynamic-memory-in-a-practical-example.md)
- [Chapter 095 - Avoid Common Memory Mistakes](chapters/095-avoid-common-memory-mistakes.md)

### C errors and debugging

- [Chapter 096 - Recognize Common C Program Errors](chapters/096-recognize-common-c-program-errors.md)
- [Chapter 097 - Debug a C Program Step by Step](chapters/097-debug-a-c-program-step-by-step.md)
- [Chapter 098 - Use Null Pointers Intentionally](chapters/098-use-null-pointers-intentionally.md)
- [Chapter 099 - Report and Handle C Errors](chapters/099-report-and-handle-c-errors.md)
- [Chapter 100 - Validate User Input Safely](chapters/100-validate-user-input-safely.md)

### C problem solving

- [Chapter 101 - Solve Problems with a Clear Process](chapters/101-solve-problems-with-a-clear-process.md)
- [Chapter 102 - Turn a Problem into a Logic Plan](chapters/102-turn-a-problem-into-a-logic-plan.md)
- [Chapter 103 - Handle Errors and Edge Cases in a Solution](chapters/103-handle-errors-and-edge-cases-in-a-solution.md)
- [Chapter 104 - Test a C Solution with Planned Cases](chapters/104-test-a-c-solution-with-planned-cases.md)

### C projects

- [Chapter 105 - Build a Small C Console Project](chapters/105-build-a-small-c-console-project.md)

### C tools and language features

- [Chapter 106 - Work with Calendar Date and Time](chapters/106-work-with-calendar-date-and-time.md)
- [Chapter 107 - Generate Pseudo-Random Numbers](chapters/107-generate-pseudo-random-numbers.md)
- [Chapter 108 - Use Macros for Compile-Time Substitution](chapters/108-use-macros-for-compile-time-substitution.md)
- [Chapter 109 - Organize a C Program into Source Files](chapters/109-organize-a-c-program-into-source-files.md)
- [Chapter 110 - Understand C Storage Classes](chapters/110-understand-c-storage-classes.md)
- [Chapter 111 - Use Bitwise Operators on Integer Bits](chapters/111-use-bitwise-operators-on-integer-bits.md)
- [Chapter 112 - Choose Fixed-Width Integer Types](chapters/112-choose-fixed-width-integer-types.md)
- [Chapter 113 - Read Command-Line Arguments](chapters/113-read-command-line-arguments.md)

### C data structures and algorithms

- [Chapter 114 - Understand Data Structures and Algorithms](chapters/114-understand-data-structures-and-algorithms.md)
- [Chapter 115 - Search Data with Linear and Binary Search](chapters/115-search-data-with-linear-and-binary-search.md)
- [Chapter 116 - Sort Values with Bubble Sort and `qsort`](chapters/116-sort-values-with-bubble-sort-and-qsort.md)
- [Chapter 117 - Build a Last-In, First-Out Stack](chapters/117-build-a-last-in-first-out-stack.md)
- [Chapter 118 - Process Items with a First-In, First-Out Queue](chapters/118-process-items-with-a-first-in-first-out-queue.md)
- [Chapter 119 - Connect Data with a Linked List](chapters/119-connect-data-with-a-linked-list.md)
- [Chapter 120 - Insert, Search, and Remove Linked List Nodes](chapters/120-insert-search-and-remove-linked-list-nodes.md)
- [Chapter 121 - Organize Values in a Binary Search Tree](chapters/121-organize-values-in-a-binary-search-tree.md)
- [Chapter 122 - Store Keyed Values in a Hash Table](chapters/122-store-keyed-values-in-a-hash-table.md)
- [Chapter 123 - Compare Algorithm Costs with Big O](chapters/123-compare-algorithm-costs-with-big-o.md)
- [Chapter 124 - Practice with Original C Examples](chapters/124-practice-with-original-c-examples.md)
- [Chapter 125 - Find C Features in the Quick Reference](chapters/125-find-c-features-in-the-quick-reference.md)

### C standards and advanced language topics

- [Chapter 126 - Choose a C Standard and Write Portable Code](chapters/126-choose-a-c-standard-and-write-portable-code.md)
- [Chapter 127 - Understand Compilation and Linking](chapters/127-understand-compilation-and-linking.md)
- [Chapter 128 - Share Interfaces with Headers and Linkage](chapters/128-share-interfaces-with-headers-and-linkage.md)
- [Chapter 129 - Use C Type Qualifiers Correctly](chapters/129-use-c-type-qualifiers-correctly.md)
- [Chapter 130 - Understand Integer Promotions and Conversions](chapters/130-understand-integer-promotions-and-conversions.md)
- [Chapter 131 - Avoid Undefined Behavior and Unsequenced Operations](chapters/131-avoid-undefined-behavior-and-unsequenced-operations.md)
- [Chapter 132 - Inspect Bit-fields and Object Alignment](chapters/132-inspect-bit-fields-and-object-alignment.md)
- [Chapter 133 - Accept a Variable Number of Arguments](chapters/133-accept-a-variable-number-of-arguments.md)
- [Chapter 134 - Initialize Objects with Designators and Compound Literals](chapters/134-initialize-objects-with-designators-and-compound-literals.md)
- [Chapter 135 - Store Variable-Length Data in a Flexible Array Member](chapters/135-store-variable-length-data-in-a-flexible-array-member.md)
- [Chapter 136 - Coordinate Shared Values with C Atomics](chapters/136-coordinate-shared-values-with-c-atomics.md)
- [Chapter 137 - Handle Signals and Non-local Jumps Carefully](chapters/137-handle-signals-and-non-local-jumps-carefully.md)
- [Chapter 138 - Use Essential C Library Utilities Safely](chapters/138-use-essential-c-library-utilities-safely.md)
- [Chapter 139 - Build and Verify C Programs with Quality Tools](chapters/139-build-and-verify-c-programs-with-quality-tools.md)

## License

These notes are available under the [MIT License](LICENSE).
