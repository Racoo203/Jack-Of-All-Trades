---
title: "Binary Heap"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
unit: "Data Structures"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Cormen et al., Introduction to Algorithms, 4e, ch. 6"
tags: [data-structures-algorithms, priority-queue, sorting]
---
## Definition
A **binary min-heap** is a binary tree with two properties:
- **shape**: all levels are full except perhaps the last, which is filled from the left;
- **order**: each node is less than or equal to its children.

So the minimum is at the root. Reversing the order gives a max-heap. It is the usual implementation of a **priority queue**: insert, and remove the smallest.

Because of its shape it needs no pointers. It is stored in an array by levels, and for position $i$ starting at 0:
$$
\text{parent}(i)=\left\lfloor\frac{i-1}2\right\rfloor,\qquad \text{children}(i)=2i+1,\ 2i+2 .
$$

## Properties
### Height
A heap of height $h$ has between $2^h$ and $2^{h+1}-1$ nodes, so $h=\lfloor\log_2n\rfloor$.

### Operations
| Operation | How | Cost |
|---|---|---|
| Read the minimum | the root | $O(1)$ |
| Insert | put it in the last position and **sift up**: exchange with the parent while it is smaller | $O(\log n)$ |
| Remove the minimum | move the last element to the root and **sift down**: exchange with the *smaller* child while it is larger | $O(\log n)$ |
| Decrease a key | change it and sift up (its position must be known) | $O(\log n)$ |
| Search for any value | there is no order between branches | $O(n)$ |

Sifting down has to use the smaller child: the larger one would end up above its sibling and break the order.

### Building a heap is $O(n)$
Inserting one by one costs $O(n\log n)$. It is better to put the elements in any order and sift down every node that has children, from the last one to the root.

*Proof.* There are at most $\lceil n/2^{h+1}\rceil$ nodes of height $h$, and sifting one down costs $O(h)$. The total is
$$
\sum_{h=0}^{\lfloor\log_2n\rfloor}\left\lceil\frac n{2^{h+1}}\right\rceil O(h)=O\!\left(n\sum_{h\ge0}\frac h{2^h}\right)=O(2n)=O(n).
$$
Most nodes are near the bottom, where there is little to do. $\blacksquare$

### Heapsort
Build a max-heap; then exchange the root with the last element, reduce the heap by one and sift the new root down; repeat. It costs $O(n\log n)$ in every case and $O(1)$ extra memory. It is not stable, and it is usually slower than [[Quick Sort]] because it jumps around in memory. It is [[Selection Sort]] with a fast way of finding the maximum.

### The $k$ largest of a long list
Keep a min-heap with the $k$ best so far. Each new element is compared with the root and replaces it if larger. Time $O(n\log k)$, memory $O(k)$, and the list can arrive piece by piece.

## Examples
**Build** from $[7,3,5,2,6,4,8,1]$, sifting down positions 3, 2, 1, 0:
1. Position 3 (2) has child 1: $[7,3,5,1,6,4,8,2]$
2. Position 2 (5) has children 4, 8: $[7,3,4,1,6,5,8,2]$
3. Position 1 (3) has children 1, 6: $[7,1,4,3,6,5,8,2]$, and then 3 has child 2: $[7,1,4,2,6,5,8,3]$
4. Position 0 (7) goes down through 1, 2 and 3: $[1,2,4,3,6,5,8,7]$

**Remove the minimum**: 1 leaves, 7 goes to the root and sifts down through 2 and 3, giving $[2,3,4,7,6,5,8]$.

In Python: `heapq.heapify`, `heapq.heappush`, `heapq.heappop`.

## See also
[[Queue]], [[Dijkstra's Algorithm]], [[Uniform-Cost Search]], [[A-Star Search]], [[Selection Sort]], [[Binary Search Tree]], [[Ordering Algorithms]]
