---
title: "Graph Coloring"
domain: "Optimization & Control"
course: "Integer Programming"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "Actividades previas: coloración de grafos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 Actividad Coloración de grafos; Diestel, Graph Theory (5e), ch. 5"
tags: [bioinspired-algorithms, integer-programming, combinatorial-optimization, graph-theory]
---
## Definition
A **proper colouring** of a graph $G=(V,E)$ gives each vertex a colour so that the two ends of every edge differ. The **chromatic number** $\chi(G)$ is the smallest number of colours that allows one. Vertices with the same colour form an **independent set**, so a colouring is a partition of $V$ into independent sets.

It models any assignment with pairwise conflicts: exams that share students and need different time slots, transmitters that interfere, regions of a map, variables that need different registers.

## Properties
### Integer model
With at most $K$ colours, let $x_{vk}=1$ if vertex $v$ has colour $k$ and $w_k=1$ if colour $k$ is used:
$$
\begin{aligned}
\min\ &\sum_{k=1}^Kw_k\\
\text{s.t. }&\sum_{k=1}^Kx_{vk}=1\ \ \forall v,\qquad x_{uk}+x_{vk}\le w_k\ \ \forall(u,v)\in E,\ \forall k,\\
&w_k\ge w_{k+1},\quad x_{vk},w_k\in\{0,1\}.
\end{aligned}
$$
The constraint $w_k\ge w_{k+1}$ removes some of the symmetry: without it, any relabelling of the colours is a different solution of the same cost, which slows down [[Branch and Bound]].

<!-- ADDED: canonical, not in course sources -->
### Bounds
- **Lower bound:** $\chi(G)\ge\omega(G)$, the size of the largest clique, since its vertices all need different colours.
- **Upper bound:** $\chi(G)\le\Delta(G)+1$, where $\Delta$ is the maximum degree.

*Proof of the upper bound.* Colour the vertices in any order, giving each the smallest colour not used by its neighbours. A vertex has at most $\Delta$ neighbours, so one of the colours $1,\dots,\Delta+1$ is free. $\square$

Both can be far from $\chi$. The result of the greedy method depends on the order, and some order always gives an optimal colouring.

### Difficulty
$\chi(G)\le2$ means that $G$ is bipartite, which breadth-first search decides in linear time. Deciding $\chi(G)\le3$ is already [[NP-Hardness|NP-complete]].

### Genetic encoding
The chromosome is $(c_1,\dots,c_n)$ with $c_v$ the colour of vertex $v$. There are two usual objectives:
- minimise the number of colours, and allow only proper colourings;
- fix $k$, minimise the number of edges whose ends have the same colour, and lower $k$ when that reaches 0.

The second is normally easier to search, because it says how close a colouring is to being proper. Colour names are arbitrary, so two parents with the same partition but different names produce poor children (see [[Crossover and Mutation Operators]]).

## Examples
**The class graph** has 19 vertices, 46 edges and maximum degree 7, so $\chi\le8$. It contains the triangle $\{1,2,4\}$ and no clique of 4, so the clique bound gives only $\chi\ge3$.
- Greedy in the order $1,2,\dots,19$ uses 5 colours. Ordering by decreasing degree also gives 5.
- An exhaustive search with backtracking shows that 3 colours are not enough, and finds this proper colouring with 4:

| Colour | Vertices |
|---|---|
| 1 | 1, 3, 5, 8, 14, 15 |
| 2 | 2, 9, 11, 16, 18 |
| 3 | 4, 6, 10, 12, 17 |
| 4 | 7, 13, 19 |

So $\chi=4$, strictly between the greedy result and the clique bound.

**As constraint satisfaction.** With $k$ fixed, this is a [[Constraint Satisfaction Problem]] with one variable per vertex and one "different" constraint per edge.

## See also
[[Constraint Satisfaction Problem]], [[Integer Programming]], [[NP-Hardness]], [[Graph (Topology)]], [[Constraint Handling in Evolutionary Algorithms]], [[Genetic Algorithm]], [[Graph Partitioning]], [[Graph (Discrete Mathematics)]]
