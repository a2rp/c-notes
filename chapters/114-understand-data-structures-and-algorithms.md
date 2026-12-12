# 114 - Understand Data Structures and Algorithms

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 047 - Store Related Values in an Array, Chapter 079 - Model Related Data with a Structure

**Core idea:** A data structure organizes information; an algorithm performs steps over that information. Choose them based on the operations the program needs and the costs those operations create.

| [Previous: Read Command-Line Arguments](113-read-command-line-arguments.md) | [All chapters](../README.md) | [Next: Search Data with Linear and Binary Search](115-search-data-with-linear-and-binary-search.md) |
| --- | :---: | --- |

## Pick a structure for the operations

An array stores elements contiguously and supports direct indexing. A linked list connects separately allocated nodes. A stack restricts access to the newest item; a queue processes the oldest item next. A tree or hash table organizes values to support particular searches.

No structure is best for every operation. Ask what the program needs: indexed access, insertion at either end, ordered traversal, or lookup by key.

## Separate data from algorithms

The same search algorithm can operate on different containers if given a consistent interface. Likewise, the same data structure can support several algorithms, such as traversal, searching, or sorting.

```c
struct Item {
    int key;
    int value;
};
```

This structure models one record. An array of records can be searched by key, sorted by key, or processed by a loop.

## Common algorithm categories

- **Search:** find an item that matches a target.
- **Sort:** arrange items according to a comparison rule.
- **Traversal:** visit each item in a collection or hierarchy.
- **Update:** insert, remove, or change data while preserving structural rules.

First write a clear correct version. Then analyze its cost and improve it only when that cost matters.

## Correctness comes before speed

An algorithm should satisfy its preconditions and produce the specified output for ordinary, boundary, and invalid cases. A binary search is not correct for an unsorted array even if its code compiles and appears fast.

## Solved review questions

1. **What does a data structure do?** Organizes data and defines how operations access or update it.
2. **What does an algorithm do?** Describes a finite process for solving a task.
3. **Why is there no universally best structure?** Operations have different costs and requirements across structures.
4. **What must be true before binary search is used?** The data must be sorted according to the searched ordering.
5. **What should be established before optimizing?** Correct behavior and relevant input constraints.

## Solved exercises

1. **Which structure supports direct access to element index 20?** An array or dynamic array.
2. **Which structure models first-in, first-out processing?** A queue.
3. **Which structure models last-in, first-out processing?** A stack.
4. **A collection needs frequent ordered traversal by key. What family might be considered?** A balanced search tree or a sorted array, depending on update and lookup needs.

## Solved coding challenge

Write a function that counts how many records have a requested key.

```c
size_t count_key(const struct Item items[], size_t count, int target)
{
    size_t matches = 0;
    for (size_t i = 0; i < count; i++) {
        if (items[i].key == target) matches++;
    }
    return matches;
}
```

The function uses a linear scan and returns zero when there are no matches. The caller supplies a valid array when `count` is nonzero.

| [Previous: Read Command-Line Arguments](113-read-command-line-arguments.md) | [All chapters](../README.md) | [Next: Search Data with Linear and Binary Search](115-search-data-with-linear-and-binary-search.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
