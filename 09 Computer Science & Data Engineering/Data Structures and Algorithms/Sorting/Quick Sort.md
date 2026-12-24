---
title: "Quick Sort"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Sorting"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 7"
tags: [data-structures-algorithms]
---
## Definition
- Step 1: Select an element functioning as a pivot
- Step 2: Divide the list, placing elements to the left of the pivot and elements to the right apart.

Elements smaller than the pivot go to its left and larger ones to its right. The pivot is then in its final position, and each side is sorted in the same way.
```python
import random

def quick_sort(L, lo=0, hi=None):
    if hi is None: hi = len(L) - 1
    if lo >= hi: return L
    k = random.randint(lo, hi)
    L[k], L[hi] = L[hi], L[k]            # random pivot, moved to the end
    p, i = L[hi], lo
    for j in range(lo, hi):              # L[lo:i] < p  and  L[i:j] >= p
        if L[j] < p:
            L[i], L[j] = L[j], L[i]
            i += 1
    L[i], L[hi] = L[hi], L[i]
    quick_sort(L, lo, i - 1)
    quick_sort(L, i + 1, hi)
    return L
```

## Properties
### Worst case: $\Theta(n^2)$
<!-- ADDED: canonical, not in source notes -->
If the pivot is always the smallest or the largest element, one side is empty:
$$
T(n)=T(n-1)+\Theta(n)=\Theta(n^2).
$$
With the first element as the pivot this happens on a list *already sorted*. The best case, with even splits, is $T(n)=2T(n/2)+\Theta(n)=\Theta(n\log n)$.

### Expected case with a random pivot: $O(n\log n)$
<!-- ADDED: canonical, not in source notes -->
For any input with different elements, the expected number of comparisons is at most $2n\ln n+O(n)\approx1.39\,n\log_2n$.

*Proof.* Let $z_1<z_2<\dots<z_n$ be the sorted elements. Two elements are compared only when one of them is the pivot, and never again after that, so each pair is compared at most once. Consider $z_i,\dots,z_j$. They stay together until one of them is chosen as pivot. If it is $z_i$ or $z_j$, the two are compared; if it is one strictly between, they are separated and never compared. The $j-i+1$ elements are equally likely to be the first, so
$$
P(z_i\text{ and }z_j\text{ are compared})=\frac2{j-i+1}.
$$
By linearity of expectation,
$$
\mathbb E[X]=\sum_{i<j}\frac2{j-i+1}=\sum_{i=1}^{n-1}\sum_{k=2}^{n-i+1}\frac2k<2n\sum_{k=2}^{n}\frac1k\le2n\ln n .\quad\blacksquare
$$
The probability is over the pivots, not over the input: no particular list is bad.

### Memory and stability
<!-- ADDED: canonical, not in source notes -->
It works in place, apart from the recursion: $O(\log n)$ expected, $O(n)$ in the worst case. Making the recursive call only on the smaller side, and looping on the other, guarantees $O(\log n)$. It is **not stable**, because the exchanges jump over equal elements.

### Many equal elements
<!-- ADDED: canonical, not in source notes -->
With the partition above, a list of equal elements is a worst case, because none is smaller than the pivot. Splitting in three parts (smaller, equal, larger) solves it.

### In practice
<!-- ADDED: canonical, not in source notes -->
It is usually faster than [[Merge Sort]] on arrays: it reads memory sequentially and copies nothing to another array. Libraries protect it from the worst case by switching to heapsort ([[Binary Heap]]) when the recursion gets too deep (*introsort*).

## Examples
Example, with the first element of each piece as the pivot:
- $L = [7,3,5,2,6,4,8,1]$
- $L = [3,5,2,6,4,1], 7, [8]$
- $L = [2,1], 3, [5,6,4], 7, [8]$
- $L = [1], 2, 3, [4], 5, [6], 7, 8$
- $L = [1,2,3,4,5,6,7,8]$

## See also
[[List]], [[Ordering Algorithms]], [[Merge Sort]], [[Insertion Sort]], [[Big-O Notation]]
