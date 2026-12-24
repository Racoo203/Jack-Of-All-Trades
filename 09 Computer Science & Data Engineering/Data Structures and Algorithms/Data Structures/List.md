---
title: "List"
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
A list is a collection of elements in which each value is determined by an index. Their operations are as follows:
1. Data appending:
	1. Adding to the end: $\mathbb{O}(n)$ 
	2. Adding to the start: $\mathbb{O}(n)$ 
	3. Adding arbitrarily: $\mathbb{O}(n)$ 
2. Data removal:
	1. Removing to the end: $\mathbb{O}(n)$ 
	2. Removing to the start: $\mathbb{O}(n)$ 
	3. Removing arbitrarily: $\mathbb{O}(n)$ 
3. Data manipulation:
	1. Get a value: $\mathbb{O}(1)$ 
	2. Modify a value: $\mathbb{O}(1)$ 
	3. Search a value: $\mathbb{O}(n)$

This is the fixed-size **array**: a contiguous block with room for exactly $n$ elements. Python's `list` is a [[Dynamic Array]].

## Properties
### Why reading is $O(1)$
<!-- ADDED: canonical, not in source notes -->
All elements have the same size $w$ and sit next to each other, so element $i$ is at address
$$
\text{address}(i)=\text{base}+i\,w.
$$
One multiplication and one sum, whatever $n$ is.

### Why inserting and removing are $O(n)$
<!-- ADDED: canonical, not in source notes -->
The block has no spare room, so changing the size means asking for a new block and copying the elements, at the end as well as at the start.

### Searching
<!-- ADDED: canonical, not in source notes -->
Without order, every element may have to be checked: $n$ comparisons in the worst case, $(n+1)/2$ on average if the value is present and each position is equally likely. If the list is sorted, [[Binary Search]] needs only $O(\log n)$.

## Examples
<!-- ADDED: canonical, not in source notes -->
With base address 1000 and 8-byte elements, element 5 is at $1000+5\cdot8=1040$.

## See also
[[Dynamic Array]], [[Linked List]], [[Binary Search]], [[Virtual Memory Model]], [[Big-O Notation]]
