---
title: "Ordering Algorithms"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Sorting"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, §2.1, §8.1"
tags: [data-structures-algorithms]
---
## Definition
A **sorting algorithm** receives a list and returns the same elements in non-decreasing order. The growth of its cost is described with [[Big-O Notation]].

Terms used to compare them:
- **Stable**: elements with equal keys keep their original order. It matters when sorting by one key and then by another.
- **In place**: uses little extra memory, $O(1)$ or $O(\log n)$.
- **Comparison sort**: it only learns about the data by comparing pairs.

## Properties
### Comparison
<!-- ADDED: canonical, not in source notes -->
| Algorithm | Best | Average | Worst | Extra memory | Stable |
|---|---|---|---|---|---|
| [[Selection Sort]] | $n^2$ | $n^2$ | $n^2$ | $1$ | no |
| [[Bubble Sort]] | $n$ | $n^2$ | $n^2$ | $1$ | yes |
| [[Insertion Sort]] | $n$ | $n^2$ | $n^2$ | $1$ | yes |
| [[Merge Sort]] | $n\log n$ | $n\log n$ | $n\log n$ | $n$ | yes |
| [[Quick Sort]] | $n\log n$ | $n\log n$ | $n^2$ | $\log n$ | no |
| Heapsort ([[Binary Heap]]) | $n\log n$ | $n\log n$ | $n\log n$ | $1$ | no |

The costs are orders of growth. The memory of quick sort is the expected depth of the recursion.

### No comparison sort beats $n\log n$
<!-- ADDED: canonical, not in source notes -->
Any comparison sort needs at least $\log_2(n!)=\Omega(n\log n)$ comparisons in the worst case.

*Proof.* Fix $n$ and draw the algorithm as a binary tree: each internal node is a comparison with two outcomes, and each leaf is an answer. The $n!$ orders of the input need different answers, so there are at least $n!$ leaves. A binary tree of height $h$ has at most $2^h$ leaves, so $h\ge\log_2(n!)$. The largest $n/2$ factors of $n!$ are at least $n/2$, so
$$
\log_2(n!)\ge\frac n2\log_2\frac n2=\Omega(n\log n).\quad\blacksquare
$$
Merge sort and heapsort are therefore optimal up to a constant.

### Sorting without comparing
<!-- ADDED: canonical, not in source notes -->
If the keys are integers between $0$ and $k$, **counting sort** counts how many there are of each and writes them out in $O(n+k)$. **Radix sort** applies it digit by digit, starting from the least significant, and needs each pass to be stable. The bound does not apply to them, because they use the value of the key and not only comparisons.

### Which one to choose
<!-- ADDED: canonical, not in source notes -->
- Almost sorted or very short: [[Insertion Sort]].
- Stability or a guaranteed worst case: [[Merge Sort]].
- Arrays in memory, general use: [[Quick Sort]] with a random pivot.
- In Python, `sorted` (Timsort: merge sort plus insertion sort, stable, $O(n)$ on sorted data).

## Examples
<!-- ADDED: canonical, not in source notes -->
**Why stability matters.** Records (name, group): (Ana, 2), (Beto, 1), (Carla, 2), (Dani, 1), already sorted by name. Sorting by group with a stable algorithm gives Beto, Dani, Ana, Carla: each group is still in alphabetical order. An unstable one could return Dani before Beto.

**The bound for $n=3$.** $\log_2 6\approx2.58$, so at least 3 comparisons are needed in the worst case, and 3 are enough.

## See also
[[Merge Sort]], [[Quick Sort]], [[Insertion Sort]], [[Selection Sort]], [[Bubble Sort]], [[Binary Search]], [[Big-O Notation]], [[Binary Heap]]
