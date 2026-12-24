---
title: "Binary Search"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 2"
tags: [data-structures-algorithms]
---
## Definition
Assume that we have an ordered list L and an element a. To determine if the a is in the list, we can follow this algorithm:
1. Identify the entry of the mid-point of the list.
2. If a is equal to this entry, then the search ends. If a is less than that entry, repeat step 1 with the sublist from the first element to the one before the midpoint. Otherwise, if a is greater than the midpoint, repeat with the sublist that goes from the element after the midpoint to the last element.
3. If the sublist is empty, a is not in the list.
<!-- CORRECTED: original kept the midpoint in both sublists and had no step for an absent element; changed because with two elements the sublist can stop shrinking and the search never ends (search 9 in [3, 7]: the midpoint 3 gives [3, 7] again). -->

Complexity: O(log(n))

```python
def binary_search(L, a):
    lo, hi = 0, len(L) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if L[mid] == a: return mid
        if L[mid] < a:  lo = mid + 1
        else:           hi = mid - 1
    return -1                        # not found
```

## Properties
### Correctness
<!-- ADDED: canonical, not in source notes -->
**Invariant**: if $a$ is in the list, it is between positions `lo` and `hi`. If $L[\text{mid}]<a$, every element up to `mid` is also smaller, because the list is sorted, so they can be discarded. The other case is symmetric. The interval loses at least the midpoint in each round, so the search ends, and if the interval is empty $a$ is not there. $\blacksquare$

### Complexity
<!-- ADDED: canonical, not in source notes -->
Each round leaves at most $\lfloor n/2\rfloor$ elements, so there are at most $\lfloor\log_2n\rfloor+1$ rounds. A million elements need at most 20.

This is the best possible with comparisons: a search with $k$ questions of three outcomes, two of which continue, can examine at most $2^k-1$ positions, and it needs $2^k-1\ge n$.

### Requirements
<!-- ADDED: canonical, not in source notes -->
- The list must be **sorted**. Sorting costs $O(n\log n)$, so it pays off only for repeated searches. For a single one, reading the list once is cheaper.
- Access by position must be $O(1)$. On a [[Linked List]] it makes no sense.
- Inserting into a sorted list costs $O(n)$. If the data change often, use a [[Binary Search Tree]].

### Variants
<!-- ADDED: canonical, not in source notes -->
- **First position with $L[i]\ge a$** (`bisect_left` in Python): do not stop at equality, and continue to the left. It also gives the place to insert and, with repeated elements, the first one.
- **Searching on a condition**: it works for any property that changes only once from false to true, for example the smallest capacity that is enough for a job.
- **Finding a root**: bisection of a continuous function that changes sign is the same idea.

To find the minimum of a function that goes down and then up, one comparison is not enough, and [[Golden Section Search]] or [[Fibonacci Search]] is used.

## Examples
<!-- ADDED: canonical, not in source notes -->
Search 23 in $[2,5,8,12,16,23,38,56,72,91]$, positions 0 to 9:

| lo | hi | mid | $L[\text{mid}]$ | |
|---|---|---|---|---|
| 0 | 9 | 4 | 16 | smaller, go right |
| 5 | 9 | 7 | 56 | larger, go left |
| 5 | 6 | 5 | 23 | found |

## See also
[[Golden Section Search]], [[Fibonacci Search]], [[Ordering Algorithms]], [[List]], [[Binary Search Tree]], [[Big-O Notation]]
