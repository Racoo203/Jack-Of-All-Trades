---
title: "Insertion Sort"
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
- Step 1: Divide the list in two parts. The first contains only the first element, the second contains the rest.
- Step 2: Insert the first element of the second list into the place that corresponds of the first list.
- Step 3: Repeat until no elements are left

```python
def insertion_sort(L):
    for i in range(1, len(L)):
        x, j = L[i], i
        while j > 0 and L[j - 1] > x:   # shift the larger ones one place right
            L[j] = L[j - 1]
            j -= 1
        L[j] = x
    return L
```

## Properties
### Correctness
<!-- ADDED: canonical, not in source notes -->
**Invariant**: before round $i$, the first $i$ elements are the original first $i$, sorted. A single element is sorted. Each round shifts the elements larger than $x$ and puts $x$ after the last one that is not larger, so the first $i+1$ end up sorted. $\blacksquare$

### Complexity
<!-- ADDED: canonical, not in source notes -->
Each shift removes exactly one **inversion** (a pair out of order), so the number of shifts equals the number of inversions $I$, and the time is $\Theta(n+I)$.

| Case | Inversions | Time |
|---|---|---|
| Best (sorted) | $0$ | $\Theta(n)$ |
| Average (random order) | $n(n-1)/4$ | $\Theta(n^2)$ |
| Worst (reversed) | $n(n-1)/2$ | $\Theta(n^2)$ |

Extra memory: $O(1)$.

### Stable
<!-- ADDED: canonical, not in source notes -->
The comparison is strict, so an element never passes one equal to it.

### When it is the right choice
<!-- ADDED: canonical, not in source notes -->
- **Almost sorted lists**: if no element is more than $k$ places from its position, the time is $O(nk)$.
- **Short lists**: its constants are small, so [[Merge Sort]] and [[Quick Sort]] implementations often switch to it for short pieces. Python's sort (Timsort) does this.
- **Data that arrive one by one**: the list is sorted at all times.

## Examples
Example:
- $L=[7,3,5,2,6,4,8,1]$
- Insert 3: $[3,7 \mid 5,2,6,4,8,1]$
- Insert 5: $[3,5,7 \mid 2,6,4,8,1]$
- Insert 2: $[2,3,5,7 \mid 6,4,8,1]$
- Insert 6: $[2,3,5,6,7 \mid 4,8,1]$
- Insert 4: $[2,3,4,5,6,7 \mid 8,1]$
- Insert 8: $[2,3,4,5,6,7,8 \mid 1]$
- Insert 1: $[1,2,3,4,5,6,7,8]$

The shifts were $1+1+3+1+3+0+7=16$, the number of inversions of $L$.

## See also
[[Selection Sort]], [[List]], [[Ordering Algorithms]], [[Bubble Sort]], [[Merge Sort]], [[Quick Sort]]
