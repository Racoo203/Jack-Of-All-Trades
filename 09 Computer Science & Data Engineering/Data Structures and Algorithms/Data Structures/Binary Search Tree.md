---
title: "Binary Search Tree"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
unit: "Data Structures"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Cormen et al., Introduction to Algorithms, 4e, ch. 12-13"
tags: [data-structures-algorithms, trees]
---
## Definition
A **binary search tree** (BST) is a binary tree where each node has a key, and for every node $x$:
- all keys in its left subtree are smaller than $x$;
- all keys in its right subtree are larger.

It keeps a changing set in order, combining the search of [[Binary Search]] with cheap insertions.

## Properties
### Operations
All of them go down one path, so they cost $O(h)$, with $h$ the height.
- **Search**: compare with the node, go left if smaller and right if larger.
- **Insert**: search, and hang the new node where the search falls off the tree.
- **Minimum**: go left while possible.
- **Delete**: a leaf is removed; a node with one child is replaced by it; a node with two children takes the key of its **successor** (the minimum of its right subtree), which is then deleted and has at most one child.

### Inorder traversal gives the sorted keys
Visit the left subtree, the node, the right subtree. *Proof by induction on the size*: the left part comes out sorted and is all smaller, then the node, then the right part, sorted and all larger. $\blacksquare$ It takes $O(n)$.

So building a BST by insertion and traversing it sorts the data, and the lower bound of [[Ordering Algorithms]] means that no method based on comparisons can build it in less than $\Omega(n\log n)$ in the worst case.

### Everything depends on the height
| Tree | $h$ |
|---|---|
| Balanced | $\lfloor\log_2n\rfloor$ |
| Keys inserted in random order | $O(\log n)$ expected |
| Keys inserted in sorted order | $n-1$, a [[Linked List]] |

With random insertions the average depth of a node is about $2\ln n\approx1.39\log_2n$. It is the same calculation as for [[Quick Sort]]: the root plays the role of the pivot, and both make the same comparisons.

### Balanced trees
**AVL** trees keep the heights of the two subtrees of each node within 1 of each other. **Red-black** trees use a weaker rule based on colours. Both repair the tree with *rotations*, which change the shape and respect the order, and guarantee $O(\log n)$ in the worst case. **B-trees** have many keys per node, to read the disk fewer times, and are the usual index of a database.

### Compared with a hash table
| | Balanced BST | [[Hashing Tables]] |
|---|---|---|
| Search, insert, delete | $O(\log n)$ worst case | $O(1)$ expected |
| Minimum, successor, range | $O(\log n)$, plus the size of the output | $O(n)$ |
| Traverse in order | $O(n)$ | needs sorting |
| Needs | keys that can be compared | a good hash function |

## Examples
Insert $5,2,8,1,4,9$:
```
        5
      /   \
     2     8
    / \     \
   1   4     9
```
- Search 4: $5\to2\to4$, 3 comparisons.
- Inorder: $1,2,4,5,8,9$.
- Delete 5: its successor is 8, the minimum of the right subtree. 8 takes its place and 9 becomes its right child.

Inserting $1,2,4,5,8,9$ in that order gives a chain of height 5 instead of 2.

## See also
[[Binary Search]], [[Hashing Tables]], [[Dictionary]], [[Binary Heap]], [[Quick Sort]], [[Linked List]]
