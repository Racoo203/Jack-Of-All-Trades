---
title: "Bubble Sort"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Sorting"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [data-structures-algorithms, sorting]
---
## Definition
**Bubble sort** sorts a list by sweeping through it repeatedly and swapping each adjacent pair that is out of order. It stops after a sweep with no swaps.

```python
def bubble_sort(L):
    n = len(L)
    while n > 1:
        last_swap = 0
        for i in range(1, n):
            if L[i - 1] > L[i]:
                L[i - 1], L[i] = L[i], L[i - 1]
                last_swap = i
        n = last_swap          # everything from here on is in place
    return L
```

## Properties
### Correctness
**Invariant**: after a sweep over the first $n$ entries, the largest of them is at position $n-1$. During the sweep, the larger element of each compared pair is carried forward, so the maximum, once met, moves to the end. All later sweeps can therefore ignore it. If no swap happened at or after position `last_swap`, those entries were already in order and none is smaller than an earlier one, so the range can shrink to `last_swap`. The range strictly decreases, so the algorithm terminates.

### Complexity
| Case | Comparisons | Swaps |
|---|---|---|
| Best (already sorted) | $n-1$ | $0$ |
| Worst (reversed) | $n(n-1)/2$ | $n(n-1)/2$ |
| Average (random order) | $\Theta(n^2)$ | $n(n-1)/4$ |

Each swap removes exactly one **inversion** (a pair $i<j$ with $L_i>L_j$), so the number of swaps equals the number of inversions. In a random permutation each of the $\binom n2$ pairs is inverted with probability $\tfrac12$, which gives the average. Extra memory: $O(1)$.

### Stable
Equal elements are never swapped, because the comparison is strict. Their original order is kept.

### In practice
[[Insertion Sort]] makes the same number of exchanges with fewer comparisons on average, and [[Merge Sort]] is $O(n\log n)$. Bubble sort is mostly useful for teaching, and as a cheap check that a list is already sorted.

## Examples
$L=[5,1,4,2]$, with 4 inversions: $(5,1),(5,4),(5,2),(4,2)$.

- Sweep 1: $[1,5,4,2]\to[1,4,5,2]\to[1,4,2,5]$, 3 swaps.
- Sweep 2: $[1,4,2,5]\to[1,2,4,5]$, 1 swap.
- Sweep 3: no swaps, stop.

Total swaps: $4$, equal to the number of inversions.

## See also
[[Ordering Algorithms]], [[Insertion Sort]], [[Selection Sort]], [[Merge Sort]], [[Quick Sort]], [[Dynamic Array]]
