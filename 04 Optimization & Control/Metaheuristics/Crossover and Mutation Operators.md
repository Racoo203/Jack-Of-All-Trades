---
title: "Crossover and Mutation Operators"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "2. Algoritmos genéticos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Fundamentals of Genetic Algorithms (Crossover, Mutation); Eiben & Smith, Introduction to Evolutionary Computing (2e), ch. 4"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms]
---
## Definition
The **variation operators** of a [[Genetic Algorithm]] create new candidates.
- **Crossover** (recombination) mixes two parents into one or two children. It is applied with probability $p_c$, otherwise the parents are copied.
- **Mutation** makes a small random change to one individual, usually with probability $p_m$ per gene.

An operator must suit the **representation**. It should return a valid individual, and the children should resemble their parents.

## Properties
### Operators for binary strings
| Operator | Rule |
|---|---|
| One-point | choose a cut in $\{1,\dots,L-1\}$ and swap the tails |
| Two-point | choose two cuts and swap the middle |
| $n$-point | choose $n$ cuts and alternate segments |
| Uniform | each gene comes from either parent with probability $\tfrac12$ |
| Bit-flip mutation | flip each bit with probability $p_m$ |

### Positional bias
One-point crossover separates two genes at distance $\delta$ with probability $\delta/(L-1)$, so genes that sit close together tend to be inherited together. Uniform crossover separates any two genes with probability $\tfrac12$, wherever they are. One-point crossover is therefore useful only when related genes are neighbours. The [[Schema Theorem]] makes this precise.

### Crossover cannot create a missing gene
If every individual has the same value at some position, all the operators above keep it. Only mutation can bring the other value back. The number of bits flipped in one mutation is binomial with mean $Lp_m$, so $p_m=1/L$ changes one bit on average.

<!-- ADDED: canonical, not in course sources -->
### Operators for permutations
For a tour or a schedule, swapping tails repeats some elements and loses others. For example, $1234\mid567$ and $4172\mid635$ give $1234635$, which has two 3s and no 7.

**Order crossover (OX):**
1. choose two cuts and copy the segment between them from parent 1, in place;
2. starting after the second cut and wrapping around, fill the empty places with the missing elements, in the order in which they appear in parent 2 (also read from after the second cut).

The child contains each element exactly once: step 1 places a set $S$, and step 2 places exactly the elements outside $S$.

Other choices are partially mapped crossover (PMX, keeps absolute positions) and edge recombination (keeps adjacencies). Mutations that preserve a permutation are **swap** (exchange two elements), **insert** (move one) and **inversion** (reverse a segment). On a symmetric tour, inversion changes only two edges, so it is the 2-opt move of the [[Traveling Salesman Problem]].

> [!warning] Check that children are valid
> A frequent bug is to fill only the places marked as empty in a child that was never emptied. The result repeats cities, and its "length" is not the length of a tour. Test that `len(set(child)) == n`.

## Examples
**Binary, one-point, cut after bit 3:** $110\mid01$ and $011\mid10$ give $11010$ and $01101$.

**Order crossover.** Parents $P_1=(1,2,3,4,5,6,7)$ and $P_2=(4,1,7,2,6,3,5)$, segment at positions 3 to 5.
- Copy from $P_1$: $(\cdot,\cdot,3,4,5,\cdot,\cdot)$.
- Read $P_2$ from position 6: $3,5,4,1,7,2,6$. Without $3,4,5$ this leaves $1,7,2,6$.
- Fill positions 6, 7, 1, 2: child $(2,6,3,4,5,1,7)$.

Exchanging the roles of the parents gives $(4,5,7,2,6,1,3)$.

## See also
[[Genetic Algorithm]], [[Schema Theorem]], [[Constraint Handling in Evolutionary Algorithms]], [[Traveling Salesman Problem]], [[Single-Machine Scheduling]], [[Genetic Programming]]
