---
title: "Heuristic Function"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
unit: "Informed Search"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S05 (Búsqueda heurística), Programación de PSA, Actividad 2; Russell & Norvig, AIMA 4e, §3.5-3.6"
tags: [intelligent-agents, search, informed-search, heuristics]
---
## Definition
A **heuristic function** $h(n)$ estimates the cost of the cheapest path from the state of node $n$ to a goal, with $h(n)=0$ at goals. It brings knowledge of the domain into the search. Let $h^*(n)$ be the true cheapest cost.

- $h$ is **admissible** if it never overestimates: $0\le h(n)\le h^*(n)$ for every $n$.
- $h$ is **consistent** (monotone) if for every action $a$ from $n$ to $n'$ with cost $c(n,a,n')$
$$
h(n)\le c(n,a,n')+h(n'),
$$
a triangle inequality.

These are the conditions under which [[A-Star Search]] is optimal: admissible for tree search, consistent for graph search.

## Properties
### Consistent implies admissible
*Proof.* Take an optimal path $n=n_0,n_1,\dots,n_k$ to a goal. Applying consistency along it, $h(n_0)\le c_1+h(n_1)\le c_1+c_2+h(n_2)\le\dots\le\sum_i c_i+h(n_k)=h^*(n)+0$. $\blacksquare$

The converse is false. In the exercise graph of [[A-Star Search]], $h(S)=8$ and $h(B)=1$ with an arc $S\to B$ of cost 1: admissible, but $8\not\le1+1$.

### Dominance
If $h_1(n)\ge h_2(n)$ for all $n$ and both are admissible, $h_1$ **dominates** $h_2$ (it is "more informed"), and with a consistent heuristic A* never needs to expand more nodes with $h_1$, apart from ties at $f=C^*$. The extremes are $h=0$, which gives [[Uniform-Cost Search]], and $h=h^*$, which walks straight to the goal.

Since the maximum of admissible heuristics is admissible, several can be combined:
$$
h(n)=\max\{h_1(n),\dots,h_m(n)\}.
$$
Adding them is not safe in general, because the same action could be counted twice.

### Designing heuristics from relaxed problems
A **relaxed problem** has fewer restrictions on the actions. Its state space has the same states plus extra arcs, so:
> The cost of an optimal solution to a relaxed problem is an admissible and consistent heuristic for the original.

*Proof.* Any solution of the original is also a solution of the relaxed problem, so the relaxed optimum is at most $h^*$. For consistency, if $n\to n'$ costs $c$, then one relaxed solution from $n$ is that step followed by the optimal relaxed solution from $n'$, so $h(n)\le c+h(n')$. $\blacksquare$

The relaxed problem must be solvable almost without search, or computing $h$ costs more than it saves.

**8-puzzle.** The rule is "a tile moves from A to B if A is adjacent to B *and* B is empty". Dropping conditions gives:
| Relaxed rule | Heuristic |
|---|---|
| A to B if adjacent | $h_2$: sum of Manhattan distances |
| A to B if B is empty | Gaschnig's heuristic |
| A to B, always | $h_1$: number of misplaced tiles |

Every misplaced tile is at least one step away, so $h_2\ge h_1$.

### Other sources
- **Subproblems and pattern databases**: store the exact cost of solving part of the puzzle (for example tiles 1 to 4) for every configuration, and look it up. If the subproblems count only moves of their own tiles, the values can be added.
- **Learning from experience**: fit $h$ from features of solved instances. Accurate, but admissibility is usually lost.

### Heuristics for pruning
Heuristics can also cut the tree: discard nodes whose cost or depth exceeds a threshold. This reduces the space and may lose the solution, so completeness is given up for speed.

### Quality: effective branching factor
<!-- ADDED: canonical, not in course sources -->
If A* generates $N$ nodes and the solution has depth $d$, the effective branching factor $b^*$ solves $N+1=1+b^*+(b^*)^2+\dots+(b^*)^d$. A good heuristic has $b^*$ near 1.

## Examples
**8-puzzle.** Start `7 2 6 / 8 1 4 / 3 5 _`, goal `1 2 3 / 8 _ 4 / 7 6 5`.
- $h_1=5$: tiles 1, 3, 5, 6 and 7 are misplaced.
- $h_2=2+0+4+0+1+3+2+0=12$ for tiles 1 to 8.

**Three jugs** ([[Search Problem]]). $h(a,b,c)=\lvert4-a\rvert+\lvert4-b\rvert+c$ looks natural but is not admissible: $h(1,4,3)=3+0+3=6$, and one pour ($c\to a$) reaches the goal. Distance to the goal in *litres* is not the number of *actions*.

**Cleanup puzzle** (Actividad 2). Summing, over all balls, the distance to the nearest empty cell overestimates: four balls around one empty cell give at least 4, and a single click removes them all. Since a click changes at most 4 cells, $h=\lceil\text{balls}/4\rceil$ is admissible and consistent.

## See also
[[A-Star Search]], [[Greedy Best-First Search]], [[Search Problem]], [[Uniform-Cost Search]], [[Local Search]]
