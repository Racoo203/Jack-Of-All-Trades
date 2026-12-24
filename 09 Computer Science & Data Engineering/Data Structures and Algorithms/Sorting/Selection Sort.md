---
title: "Selection Sort"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Sorting"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 2"
tags: [data-structures-algorithms]
---
## Definition
- Step 1: Find the smallest element
- Step 2: Exchange the smallest element with the first element
- Step 3: Repeat

The repetition applies to the rest of the list, without the elements already placed:
```python
def selection_sort(L):
    n = len(L)
    for i in range(n - 1):
        k = min(range(i, n), key=L.__getitem__)   # position of the smallest in L[i:]
        L[i], L[k] = L[k], L[i]
    return L
```

## Properties
### Correctness
<!-- ADDED: canonical, not in source notes -->
**Invariant**: after $i$ rounds, the first $i$ positions hold the $i$ smallest elements in order. It is true for $i=0$. Round $i+1$ moves the smallest of the remaining elements to position $i+1$, and it is at least as large as those already placed. After $n-1$ rounds the last element is the largest. $\blacksquare$

### Complexity
<!-- ADDED: canonical, not in source notes -->
Round $i$ makes $n-i$ comparisons, so there are always
$$
\sum_{i=1}^{n-1}(n-i)=\frac{n(n-1)}2=\Theta(n^2)
$$
comparisons, even if the list is already sorted. It makes at most $n-1$ exchanges, the fewest of the simple methods, which helps when moving elements is expensive. Extra memory: $O(1)$.

### Not stable
<!-- ADDED: canonical, not in source notes -->
Exchanging distant elements can jump over equal ones. With $[2_a,2_b,1]$, the first round exchanges $2_a$ and $1$, giving $[1,2_b,2_a]$: the two 2s changed order.

### Improvement
<!-- ADDED: canonical, not in source notes -->
Most of the work is finding the minimum. A [[Binary Heap]] finds it in $O(\log n)$ instead of $O(n)$, and the result is *heapsort*, $O(n\log n)$.

## Examples
<!-- ADDED: canonical, not in source notes -->
$L=[7,3,5,2,6]$:
1. minimum 2: $[2,3,5,7,6]$
2. minimum 3, already in place: $[2,3,5,7,6]$
3. minimum 5, already in place: $[2,3,5,7,6]$
4. minimum 6: $[2,3,5,6,7]$

There were $4+3+2+1=10$ comparisons.

## See also
[[List]], [[Ordering Algorithms]], [[Insertion Sort]], [[Bubble Sort]], [[Binary Heap]]
