---
title: "Deceptive Problem"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "2. Algoritmos genéticos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Schemata (Deceptive problems); Actividad 3 (Algoritmo genético vs. problema engañoso); Goldberg, Genetic Algorithms in Search, Optimization and Machine Learning (1989), ch. 2"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms]
---
## Definition
A problem is **deceptive** for a [[Genetic Algorithm]] when low-order schemata point away from the global optimum: the average fitness of the schemata that contain the optimum is lower than that of their competitors. Selection then favours the wrong building blocks (see [[Schema Theorem]]).

Write $f(H)$ for the average of $f$ over **all** strings that match $H$. If the optimum is $11\cdots1$, the function is **fully deceptive** when, for every set of fewer than $L$ positions, the schema with zeros there has a higher average than the schema with ones, and beats every other pattern on those positions.

## Properties
<!-- ADDED: canonical, not in course sources -->
### The minimal deceptive problem
One bit cannot deceive: if $f(1)>f(0)$, the order-1 schema is right. Two bits are the smallest case. Let $11$ be the optimum. The problem is deceptive in the first bit if
$$f(0{*})>f(1{*})\iff f_{00}+f_{01}>f_{10}+f_{11}.$$

*Only one of the two bits can deceive.* If also $f({*}0)>f({*}1)$, then $f_{00}+f_{10}>f_{01}+f_{11}$. Adding the two inequalities gives $2f_{00}>2f_{11}$, which contradicts that $11$ is the optimum. $\square$

So a two-bit problem is never fully deceptive. Genetic algorithms usually solve it, because the other order-1 schema points the right way. Full deception needs at least three bits.

### Tight and loose linkage
Suppose the function is a sum of small deceptive blocks. If the bits of each block are neighbours, a complete good block has a small $\delta$ and survives crossover, so it can spread once it appears. If its bits are spread along the chromosome, crossover destroys it almost every time. The order of the genes decides whether the problem is solvable.

### What helps
- Put related genes next to each other, or learn which genes are related (linkage learning).
- Use a larger population, so that complete blocks are already present at the start.
- Preserve diversity with [[Niching Methods]].

## Examples
**Three-bit blocks** (Actividad 3). The fitness is the sum of the contributions of consecutive blocks:

| Block | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
|---|---|---|---|---|---|---|---|---|
| Value | 2.8 | 2.6 | 2.2 | 0 | 1.4 | 0 | 0 | 3.0 |

For example, $110\,001\,000\,111$ scores $0+2.6+2.8+3.0=8.4$. The optimum of a block is $111$, but the averages point to $000$:

| Positions fixed | Zeros | Ones | Other patterns |
|---|---|---|---|
| first | $f(0{*}{*})=1.9$ | $f(1{*}{*})=1.1$ | |
| second | $f({*}0{*})=1.7$ | $f({*}1{*})=1.3$ | |
| third | $f({*}{*}0)=1.6$ | $f({*}{*}1)=1.4$ | |
| first, second | $2.7$ | $1.5$ | $1.1,\ 0.7$ |
| first, third | $2.5$ | $1.5$ | $1.3,\ 0.7$ |
| second, third | $2.1$ | $1.5$ | $1.3,\ 1.1$ |

Zeros win every comparison, so the block is fully deceptive.

**Effect of linkage.** With 10 blocks (30 bits), 100 individuals, 100 generations, $p_c=0.9$, $p_m=0.01$ and tournaments of 3, the average over 30 runs was:
- blocks of consecutive bits: 73% of the blocks ended as $111$;
- the same blocks with their bits 10 positions apart: 25%.

**A four-bit trap** (class deck): $f(0000)=8$, $f(1111)=4$, and otherwise $f$ is the number of ones. The optimum is $0000$, but any string with two or more ones improves by adding ones, so [[Hill Climbing]] from those 11 of the 16 strings ends at $1111$, with half the optimal value. By the schema averages this is not fully deceptive: every order-1 comparison is a tie, $2.5$ against $2.5$.

## See also
[[Schema Theorem]], [[Genetic Algorithm]], [[Niching Methods]], [[Hill Climbing]], [[Crossover and Mutation Operators]]
