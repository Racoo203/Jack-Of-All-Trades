---
title: "Big-O Notation"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, ch. 3"
tags: [data-structures-algorithms, asymptotic-analysis]
---
## Definition
Given a function $g(n)$, we define $$\mathbb{O}(g(n))=\{f(n)\vert \exists n_0,C s.t. \vert f(n)\vert \leq C \vert g(n)\vert \text{ if } n > n_0 \}$$We say that $f(n)$ is of class $\mathbb{O}(g(n))$.
<!-- CORRECTED: original said "$g(n)$ is of class O(g(n))"; changed because the function being bounded is f. -->

In words: from some point on, $f$ is at most a constant times $g$. It is an **upper** bound. It is usual to write $f(n)=O(g(n))$, although it means membership and not equality.

<!-- ADDED: canonical, not in source notes -->
Related notations:
- $f=\Omega(g)$: **lower** bound, that is, $g=O(f)$.
- $f=\Theta(g)$: both, so they grow at the same rate.
- $f=o(g)$: strictly slower, $f(n)/g(n)\to0$.

## Properties
### Rules
<!-- ADDED: canonical, not in source notes -->
For positive functions:
1. **Constants do not matter**: $c\,f=O(f)$.
2. **Sum**: $f_1+f_2=O(\max(f_1,f_2))$, because $f_1+f_2\le2\max(f_1,f_2)$. Steps one after the other: the most expensive one counts.
3. **Product**: if $f_1=O(g_1)$ and $f_2=O(g_2)$, then $f_1f_2=O(g_1g_2)$, multiplying the constants. Nested loops multiply.
4. **Transitive**: if $f=O(g)$ and $g=O(h)$, then $f=O(h)$.

The base of a logarithm does not matter either, since $\log_an=\log_bn/\log_ba$.

### With limits
<!-- ADDED: canonical, not in source notes -->
If $\lim_{n\to\infty}f(n)/g(n)=L$ exists:
- $L=0$: $f=o(g)$, so $f=O(g)$ and not $\Theta(g)$;
- $0<L<\infty$: $f=\Theta(g)$;
- $L=\infty$: $f$ is not $O(g)$.

*Proof of the second.* From some $n_0$ on, $L/2\le f/g\le2L$, which gives both constants. $\blacksquare$

### Order of growth
<!-- ADDED: canonical, not in source notes -->
$$
1\ \prec\ \log n\ \prec\ \sqrt n\ \prec\ n\ \prec\ n\log n\ \prec\ n^2\ \prec\ n^3\ \prec\ 2^n\ \prec\ n!
$$
where $f\prec g$ means $f=o(g)$. Time at $10^9$ operations per second:

| $n$ | $n\log_2n$ | $n^2$ | $2^n$ |
|---|---|---|---|
| 50 | 0.3 µs | 2.5 µs | 13 days |
| $10^3$ | 10 µs | 1 ms | more than the age of the universe |
| $10^6$ | 20 ms | 17 min | |
| $10^9$ | 30 s | 32 years | |

### What it does not say
<!-- ADDED: canonical, not in source notes -->
- **Constants and small $n$**: an $O(n^2)$ method can win on short lists ([[Insertion Sort]]).
- **Which case it describes**: "worst", "average" and "best" are choices of *which function* is measured, and each can have its own $O$, $\Omega$ and $\Theta$. $O$ does not mean "worst case".
- **Expected and amortized** are different things: the first averages over random choices ([[Quick Sort]]), the second over a sequence of operations ([[Dynamic Array]]).

## Examples
<!-- ADDED: canonical, not in source notes -->
**From the definition.** $f(n)=3n^2+5n+2=O(n^2)$. For $n\ge1$, $5n\le5n^2$ and $2\le2n^2$, so $f(n)\le10n^2$: take $C=10$, $n_0=0$. Also $f(n)\ge3n^2$, so $f=\Theta(n^2)$.

**A negative one.** $n^2$ is not $O(n)$: $n^2\le Cn$ would require $n\le C$ for all large $n$.

**Reading code.**
```python
for i in range(n):          # n times
    for j in range(i):      # i times
        work()              # O(1)
```
The total is $\sum_{i=0}^{n-1}i=n(n-1)/2=\Theta(n^2)$.

## See also
[[Ordering Algorithms]], [[Binary Search]], [[Merge Sort]], [[Dynamic Array]], [[Sample Complexity]], [[NP-Hardness]], [[Sequences and Summations]]
