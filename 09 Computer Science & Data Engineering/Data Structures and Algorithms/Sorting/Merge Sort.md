---
title: "Merge Sort"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Sorting"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, §2.3, ch. 4"
tags: [data-structures-algorithms]
---
## Definition
- Step 1: Divide the list in half until having sublists of only one element
- Step 2: Combine the sublists following this algorithm:
	- Step 2.1: Point to the first element of both lists
	- Step 2.2: Choose the minimum of these elements.
	- Step 2.3: Point to the next element of the sublist of the previously chosen element.
	- Step 2.4: Apply steps 2.2 and 2.3 until all elements are merged.

## Examples
Example:
1. $L=[7,3,5,2,6,4,8,1]$
2. $L=[7 \vert 3 \vert 5 \vert 2 \vert 6 \vert 4 \vert 8 \vert 1]$
3. $L=[3, 7 \vert 2, 5 \vert 4, 6 \vert 1, 8]$
4. $L=[3, 7 \vert 2, 5 \vert 4, 6 \vert 1, 8]$
5. $L=[2,3,5,7 \vert 1,4,6,8]$
6. $L=[1,2,3,4,5,6,7,8]$

Complexity: $n \log n$

## Properties
### Correctness
<!-- ADDED: canonical, not in source notes -->
*By induction on the length.* A list with one element is sorted. If the two halves are sorted, the smallest element not yet copied is at the front of one of them, and step 2.2 copies exactly that one. So the output comes out in order. $\blacksquare$

### Complexity
<!-- ADDED: canonical, not in source notes -->
Merging two halves with $n$ elements in total takes at most $n-1$ comparisons and $n$ copies. So
$$
T(n)=2\,T(n/2)+cn,\qquad T(1)=c .
$$
For $n=2^k$, level $j$ of the recursion has $2^j$ sublists of length $n/2^j$, and merging them costs $2^j\cdot c\,n/2^j=cn$. There are $\log_2n$ levels plus the $n$ single elements:
$$
T(n)=cn\log_2n+cn=\Theta(n\log n).
$$
It is the same in the best, average and worst cases, because the division does not depend on the data.

### Master theorem
<!-- ADDED: canonical, not in source notes -->
For $T(n)=a\,T(n/b)+\Theta(n^c)$ with $a\ge1$, $b>1$, the cost of level $j$ is $n^c(a/b^c)^j$, a geometric sum:

| Case | Dominates | $T(n)$ |
|---|---|---|
| $a<b^c$ | the root | $\Theta(n^c)$ |
| $a=b^c$ | all levels equally | $\Theta(n^c\log n)$ |
| $a>b^c$ | the leaves | $\Theta(n^{\log_ba})$ |

Merge sort has $a=b=2$, $c=1$: the middle case. [[Binary Search]] has $a=1$, $b=2$, $c=0$: also the middle case, $\Theta(\log n)$.

### Stable, but needs memory
<!-- ADDED: canonical, not in source notes -->
If ties are taken from the left half, equal elements keep their order. Merging arrays needs $O(n)$ extra memory, its main disadvantage against [[Quick Sort]]. On a [[Linked List]] the merge only changes pointers, and no copy is needed.

### In practice
<!-- ADDED: canonical, not in source notes -->
It reads the data sequentially, so it also works for files that do not fit in memory (*external sorting*). Python's sort (Timsort) is a merge sort that takes advantage of runs already in order.

## See also
[[Quick Sort]], [[List]], [[Ordering Algorithms]], [[Insertion Sort]], [[Big-O Notation]], [[Linked List]], [[Recursive Definition]], [[Recursion]]
