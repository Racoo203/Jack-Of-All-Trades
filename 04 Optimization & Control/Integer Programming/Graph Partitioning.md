---
title: "Graph Partitioning"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "Actividades: partición de grafos y partición balanceada"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 Actividad Partición de grafos (bisección); Actividad 2 (Partición balanceada); Garey & Johnson, Computers and Intractability (1979)"
tags: [bioinspired-algorithms, integer-programming, combinatorial-optimization, graph-theory]
---
## Definition
**Graph bisection.** Given $G=(V,E)$ with $\lvert V\rvert$ even, split $V$ into two halves of equal size so that as few edges as possible go between them. The number of those edges is the **cut**. In general, **graph partitioning** asks for $k$ parts of similar size.

**Balanced number partition.** Given integers $a_1,\dots,a_n$, split them into two sets whose sums are as close as possible. The number of elements in each set is free.

Both divide a set in two under a balance condition. In the first the balance is a constraint and the cut is the objective. In the second the balance is the objective.

## Properties
### Models
For the bisection, let $x_v\in\{0,1\}$ be the side of vertex $v$ and $y_{uv}=1$ if the edge is cut:
$$\min\sum_{(u,v)\in E}y_{uv}\quad\text{s.t.}\quad y_{uv}\ge x_u-x_v,\ \ y_{uv}\ge x_v-x_u,\ \ \sum_vx_v=\tfrac{\lvert V\rvert}{2},\ \ x_v,y_{uv}\in\{0,1\}.$$
For numbers, with total $A=\sum a_i$, minimise $\left\lvert A-2\sum a_ix_i\right\rvert$. The difference always has the same parity as $A$, so when $A$ is odd it is at least 1.

### Difficulty
Both are [[NP-Hardness|NP-hard]]. Without the size condition, the minimum cut is easy ([[Maximum Flow Problem]]): the balance is what makes the problem hard.

<!-- ADDED: canonical, not in course sources -->
Number partition is only *weakly* hard. A dynamic program over reachable sums, $R_i=R_{i-1}\cup(R_{i-1}+a_i)$ with $R_0=\{0\}$, takes $O(nA)$ time, like the [[Knapsack Problem]]. The best split is the $s\in R_n$ closest to $A/2$.

### Genetic encoding
A binary string with one bit per element, 0 or 1 for each side.
- **Numbers:** every string is feasible, and the fitness is $-\left\lvert A-2\sum a_ix_i\right\rvert$.
- **Bisection:** a string is feasible only with equally many zeros and ones. One-point crossover and bit flips break this. A mutation that exchanges one 0 with one 1 keeps it, and other children can be repaired (see [[Constraint Handling in Evolutionary Algorithms]]).
- A string and its complement are the same solution, so the space has two copies of everything. This can make crossover between equivalent parents destructive.

### Other methods
[[Spectral Clustering]] relaxes the problem to an eigenvector problem. The Kernighan-Lin heuristic starts from any bisection and exchanges pairs of vertices while the cut improves.

## Examples
**Balanced partition** (Actividad 2). For $\{1,7,4,11\}$ the total is 23, which is odd, so the difference is at least 1. The split $\{1,11\}$ and $\{7,4\}$ has sums 12 and 11, so it is optimal.

**Bisection of the class graph** (16 vertices, 28 edges). Checking all $\binom{16}{8}/2=6435$ bisections, the minimum cut is 4. One optimal half is $\{1,9,10,12,13,14,15,16\}$; the edges cut are $(1,2)$, $(5,9)$, $(5,10)$ and $(10,11)$.

The activity asks for one iteration of a genetic algorithm with 4 individuals. That shows the mechanics, but it is far too small to expect the optimum.

## See also
[[Spectral Clustering]], [[Knapsack Problem]], [[Maximum Flow Problem]], [[NP-Hardness]], [[Graph (Topology)]], [[Graph Coloring]], [[Genetic Algorithm]]
