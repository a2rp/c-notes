# 121 - Organize Values in a Binary Search Tree

**Course section:** C data structures and algorithms

**Prerequisites:** Chapter 061 - Store and Use an Address with a Pointer, Chapter 079 - Model Related Data with a Structure, Chapter 119 - Connect Data with a Linked List

**Core idea:** A binary search tree stores smaller keys to the left and larger keys to the right. Search and insertion follow this ordering; tree shape determines how many nodes an operation visits.

| [Previous: Insert, Search, and Remove Linked List Nodes](120-insert-search-and-remove-linked-list-nodes.md) | [All chapters](../README.md) | [Next: Store Keyed Values in a Hash Table](122-store-keyed-values-in-a-hash-table.md) |
| --- | :---: | --- |

## Define a tree node

Each node stores a key and links to its left and right child. A missing child is represented by `NULL`.

```c
struct TreeNode {
    int key;
    struct TreeNode *left;
    struct TreeNode *right;
};
```

The root pointer is `NULL` for an empty tree. This chapter's example ignores duplicate keys; another design can count duplicates or place them consistently on one side.

## Insert according to the ordering rule

Compare the key with the current node. Smaller keys go left; larger keys go right.

```c
int tree_insert(struct TreeNode **root, int key)
{
    if (root == NULL) return 0;
    while (*root != NULL) {
        if (key == (*root)->key) return 1; /* Duplicate is ignored. */
        if (key < (*root)->key) root = &(*root)->left;
        else root = &(*root)->right;
    }
    struct TreeNode *node = malloc(sizeof *node);
    if (node == NULL) return 0;
    node->key = key;
    node->left = NULL;
    node->right = NULL;
    *root = node;
    return 1;
}
```

The function returns zero only for an invalid root pointer or allocation failure. A duplicate is treated as successfully handled without adding another node. The pointer-to-pointer link lets insertion update the root or a child link in place.

## Search for a key

Each comparison chooses at most one subtree.

```c
const struct TreeNode *tree_find(const struct TreeNode *root, int key)
{
    while (root != NULL) {
        if (key == root->key) return root;
        root = key < root->key ? root->left : root->right;
    }
    return NULL;
}
```

The returned node is borrowed; do not free it independently.

## In-order traversal

Visiting left subtree, node, then right subtree prints keys in ascending order for a valid binary search tree.

```c
void print_in_order(const struct TreeNode *root)
{
    if (root == NULL) return;
    print_in_order(root->left);
    printf("%d\n", root->key);
    print_in_order(root->right);
}
```

Recursive traversal uses call-stack space proportional to tree height. A very skewed tree can make recursion deep.

## Release all nodes

Post-order cleanup frees both children before the parent.

```c
void destroy_tree(struct TreeNode *root)
{
    if (root == NULL) return;
    destroy_tree(root->left);
    destroy_tree(root->right);
    free(root);
}
```

Set the caller's root variable to `NULL` after destruction.

## Understand balanced and skewed shapes

For a balanced tree, search visits a number of levels proportional to `log2(n)`. If values are inserted in sorted order into this unbalanced implementation, the tree can become a chain and search may visit every node. Balanced tree variants maintain height constraints but require additional rules.

## Solved review questions

1. **Where is a smaller key placed?** In the left subtree.
2. **What order does in-order traversal produce?** Ascending keys for a valid tree with the stated ordering rule.
3. **What happens with sorted insertion into this unbalanced tree?** It can become skewed like a linked list.
4. **Who owns a node returned by search?** The tree owner; the pointer is borrowed.
5. **What is a duplicate policy?** A defined rule for equal keys, such as ignore, count, or consistently place them.

## Solved exercises

1. **Insert 8, 3, and 10. Where does 3 go?** As the left child of 8.
2. **In-order output for 8 with children 3 and 10?** 3, 8, 10.
3. **Why can search be linear in a skewed tree?** Each node may have only one child, forcing a visit to each level.
4. **Why does destruction visit children before the parent?** It releases child nodes while their links can still be read from the parent.

## Solved coding challenge

Write a function that counts nodes in a tree recursively.

```c
size_t tree_size(const struct TreeNode *root)
{
    if (root == NULL) return 0;
    return 1 + tree_size(root->left) + tree_size(root->right);
}
```

Include `<stddef.h>`. It returns zero for an empty tree and counts the root plus both subtrees. As with recursive traversal, very deep trees can exhaust call-stack space.

| [Previous: Insert, Search, and Remove Linked List Nodes](120-insert-search-and-remove-linked-list-nodes.md) | [All chapters](../README.md) | [Next: Store Keyed Values in a Hash Table](122-store-keyed-values-in-a-hash-table.md) |
| --- | :---: | --- |

## References

- [C language reference](https://en.cppreference.com/w/c)
