---
title: "NP-Hardness"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Garey & Johnson, Computers and Intractability (1979); Cormen et al., Introduction to Algorithms (4e), ch. 34"
tags: [data-structures-algorithms, computational-complexity]
---
## Definition
Complexity theory classifies **decision problems** (yes or no questions) by the time needed as a function of the input length $n$, measured in bits.
- **P**: problems that can be solved in polynomial time, $O(n^k)$ for some $k$.
- **NP**: problems whose "yes" answers have a **certificate** that can be checked in polynomial time. The certificate for "is there a tour of length at most $B$?" is the tour.

A **polynomial reduction** $A\le_pB$ is a function, computable in polynomial time, that turns each instance of $A$ into an instance of $B$ with the same answer.
- $B$ is **NP-hard** if $A\le_pB$ for **every** $A$ in NP.
- $B$ is **NP-complete** if it is NP-hard and belongs to NP.

An optimisation problem is called NP-hard when solving it would solve an NP-hard decision problem. For example, an optimal tour tells at once whether one of length at most $B$ exists.

## Properties
### What the classes say about each other
- $P\subseteq NP$: if the answer can be computed, no certificate is needed.
- "NP" stands for *nondeterministic polynomial*, not "non-polynomial".
- If one NP-hard problem has a polynomial algorithm, then P = NP. *Proof.* Let $B$ be that problem and $A\in NP$. Reduce $A$ to $B$ and solve $B$. A composition of polynomials is a polynomial, so $A\in P$. $\square$
- Whether P = NP is open. Most researchers believe that they differ.

### How to prove that a problem is hard
Reduce a **known** hard problem to it: if $A$ is NP-hard and $A\le_pB$, then $B$ is NP-hard, because reductions compose. The direction matters. Reducing $B$ to a hard problem proves nothing about $B$.

The chain needs a starting point, which is the **Cook-Levin theorem**: SAT, the question of whether a propositional formula can be made true, is NP-complete.

### Hard does not mean hopeless
| Way out | Example |
|---|---|
| Exact, exponential in the worst case | [[Branch and Bound]] |
| Pseudo-polynomial, for small numbers | dynamic programming for the [[Knapsack Problem]] |
| Approximation with a guarantee | $1.5$ for the metric [[Traveling Salesman Problem]] |
| Special structure | integer programs with totally unimodular matrices |
| No guarantee | a [[Metaheuristic]] |

NP-hardness concerns the worst case over all instances as $n$ grows. A given instance, even a large one, may be easy.

### Weakly and strongly NP-hard
A problem is **weakly** NP-hard if it becomes polynomial when the numbers are written in unary, that is, if it has a pseudo-polynomial algorithm. The knapsack and balanced partition are examples. The traveling salesman problem is **strongly** NP-hard: it stays hard with costs of only 1 and 2.

## Examples
**The traveling salesman problem is NP-hard.** Start from the Hamiltonian cycle problem, a known NP-complete problem: does a graph $G$ with $n$ vertices have a cycle through every vertex exactly once?

Build a complete graph on the same vertices, with cost 1 for the edges of $G$ and 2 for the others. This takes $O(n^2)$ time. A tour uses $n$ edges, so its cost is at least $n$, with equality exactly when all its edges belong to $G$. Hence $G$ has a Hamiltonian cycle if and only if there is a tour of cost at most $n$. $\square$

**No constant approximation without the triangle inequality.** Replace the cost 2 by $rn+1$. If $G$ has a Hamiltonian cycle, the optimum is $n$. Otherwise every tour costs more than $rn$. An algorithm with a guarantee of factor $r$ would tell the two cases apart, so it would solve the Hamiltonian cycle problem.

**Common problems**

| In P | NP-hard |
|---|---|
| [[Shortest Path Problem]] with nonnegative costs | longest simple path |
| [[Assignment Problem]] | [[Traveling Salesman Problem]] |
| [[Linear Programming]] | [[Integer Programming]] |
| minimum cut | balanced minimum cut ([[Graph Partitioning]]) |
| 2-colouring | 3-colouring ([[Graph Coloring]]) |

## See also
[[Traveling Salesman Problem]], [[Integer Programming]], [[Knapsack Problem]], [[Graph Coloring]], [[Truth Table]], [[Conjunctive Normal Form]], [[Metaheuristic]], [[Branch and Bound]]
