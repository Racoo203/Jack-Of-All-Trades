---
title: "Linked List"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Data Structures"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 10"
tags: [data-structures-algorithms]
---
## Definition
A linked list is comprised of an integer that has the size of the list, a pointer pointing to the first node of the list, and an pointer pointing to the last element of the list. Each node is comprised of a float containing the value to store, and a pointer pointing to the next node. Their operations are as follows:
1. Data appending:
	1. Adding to the end: $\mathbb{O}(1)$ 
	2. Adding to the start: $\mathbb{O}(1)$ 
	3. Adding arbitrarily: $\mathbb{O}(n)$ 
2. Data removal:
	1. Removing to the end: $\mathbb{O}(n)$ 
	2. Removing to the start: $\mathbb{O}(1)$ 
	3. Removing arbitrarily: $\mathbb{O}(n)$ 
3. Data manipulation:
	1. Get a value: $\mathbb{O}(n)$ 
	2. Modify a value: $\mathbb{O}(n)$ 
	3. Search a value: $\mathbb{O}(n)$

## Properties
### Where the costs come from
<!-- ADDED: canonical, not in source notes -->
- The nodes are scattered in memory, so there is no address formula. Reaching element $i$ means following $i$ pointers: $O(n)$.
- At the start, only the head pointer and one node change: $O(1)$.
- **Adding** at the end is $O(1)$ thanks to the pointer to the last node. **Removing** at the end is $O(n)$, because the new last node is the previous one, and a node only knows the next.
- Inserting or removing *after a node already in hand* is $O(1)$. What costs $O(n)$ is finding it.

### Doubly linked list
<!-- ADDED: canonical, not in source notes -->
Each node also points to the previous one. Then removing at the end, and removing any node already in hand, are $O(1)$, at the cost of one more pointer per node.

### In practice
<!-- ADDED: canonical, not in source notes -->
A [[Dynamic Array]] is usually faster even where the orders of growth are equal, because contiguous memory uses the processor cache better ([[Virtual Memory Model]]). Linked lists win when there are many insertions at the start or next to known nodes. They implement [[Stack|stacks]], [[Queue|queues]] and the buckets of [[Hashing Tables]].

## Examples
<!-- ADDED: canonical, not in source notes -->
**Reversing a list in place**, in $O(n)$ time and $O(1)$ extra memory:
```python
def reverse(head):
    prev = None
    while head is not None:
        head.next, prev, head = prev, head, head.next
    return prev
```
At each step, `prev` is the head of the part already reversed and `head` the first node still to do. For $1\to2\to3$: `prev` goes through $1$, then $2\to1$, then $3\to2\to1$.

## See also
[[List]], [[Dynamic Array]], [[Stack]], [[Queue]], [[Hashing Tables]], [[Big-O Notation]], [[Pointers]]
