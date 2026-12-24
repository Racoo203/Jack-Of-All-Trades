---
title: "Dynamic Array"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Data Structures"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 16 (amortized analysis)"
tags: [data-structures-algorithms]
---
## Definition
A dynamic array is a [[List]] that keeps spare room at the end. It stores a **size** $n$ (elements in use) and a **capacity** $c\ge n$ (slots reserved). When an append finds $n=c$, it reserves a larger block, copies the elements and frees the old one. Python's `list` and C++'s `std::vector` work this way. Their operations are as follows:
1. Data appending:
	1. Adding to the end: $\mathbb{O}(1)$ amortized ($\mathbb{O}(n)$ when the array has to be resized) <!-- CORRECTED: original said "O(1)"; changed because a single append costs O(n) whenever the array is full and is copied to a larger block. -->
	2. Adding to the start: $\mathbb{O}(n)$ 
	3. Adding arbitrarily: $\mathbb{O}(n)$ 
2. Data removal:
	1. Removing to the end: $\mathbb{O}(1)$ 
	2. Removing to the start: $\mathbb{O}(n)$ 
	3. Removing arbitrarily: $\mathbb{O}(n)$ 
3. Data manipulation:
	1. Get a value: $\mathbb{O}(1)$ 
	2. Modify a value: $\mathbb{O}(1)$ 
	3. Search a value: $\mathbb{O}(n)$

## Properties
### Appending is $O(1)$ amortized
<!-- ADDED: canonical, not in source notes -->
**Amortized** cost is the total cost of a sequence of operations divided by their number. It is a guarantee for the whole sequence, not an average over random inputs.

*Proof (capacity doubles, starting at 1).* In $n$ appends, writing the elements costs $n$. Copies happen when the size reaches $1,2,4,\dots,2^k<n$, and cost
$$
1+2+4+\dots+2^k=2^{k+1}-1<2n .
$$
The total is less than $3n$, so each append costs less than 3 on average. $\blacksquare$

### The growth must be multiplicative
<!-- ADDED: canonical, not in source notes -->
If the capacity grows by a constant $k$ each time, the copies cost $k+2k+3k+\dots\approx n^2/(2k)$, which is $O(n)$ per append. With any factor $g>1$ the copies add up to at most about $n\,g/(g-1)$, so append stays $O(1)$ amortized. A larger $g$ copies less and wastes more memory.

### Shrinking
<!-- ADDED: canonical, not in source notes -->
To give memory back, halve the capacity when the array is only a quarter full. Halving as soon as it is half full is a mistake: alternating one append and one removal at the limit would copy everything each time.

### Compared with a linked list
<!-- ADDED: canonical, not in source notes -->
| | Dynamic array | [[Linked List]] |
|---|---|---|
| Get element $i$ | $O(1)$ | $O(n)$ |
| Append at the end | $O(1)$ amortized | $O(1)$ |
| Insert at the start | $O(n)$ | $O(1)$ |
| Extra memory | unused slots | one pointer per node |
| Scanning | fast (contiguous) | slow (scattered in memory) |

## Examples
<!-- ADDED: canonical, not in source notes -->
Appending 9 elements with doubling, starting at capacity 1. The capacities are 1, 2, 4, 8, 16, and the copies cost $1+2+4+8=15$. With the 9 writes, the total is $24<27=3\cdot9$.

## See also
[[List]], [[Linked List]], [[Virtual Memory Model]], [[Stack]], [[Binary Heap]], [[Big-O Notation]], [[C++ Arrays]]
