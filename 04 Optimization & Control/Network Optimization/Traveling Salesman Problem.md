---
title: "Traveling Salesman Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "Situación problema: TSP con algoritmos genéticos y de hormigas"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 Actividad 2 (Problema del agente viajero); Situación problema (TSP); GAMS model of the project; Applegate et al., The Traveling Salesman Problem (2006)"
tags: [bioinspired-algorithms, network-optimization, combinatorial-optimization, metaheuristics]
---
## Definition
Given $n$ cities and costs $c_{ij}$, the **traveling salesman problem** (TSP) asks for the cheapest closed tour that visits every city exactly once. A tour is a cyclic permutation $\pi$ with length
$$L(\pi)=\sum_{i=1}^{n-1}c_{\pi(i)\pi(i+1)}+c_{\pi(n)\pi(1)}.$$
The problem is **symmetric** if $c_{ij}=c_{ji}$, and **metric** if also $c_{ij}\le c_{ik}+c_{kj}$. A missing road is given a very large cost.

The course uses it for parcel delivery in a city with crowded streets. With several vehicles and capacities it becomes the [[Vehicle Routing Problem]].

## Properties
### Size of the search space
A symmetric instance has $(n-1)!/2$ tours: fix the first city and ignore the direction. For $n=7$ that is 360, for $n=20$ about $6\times10^{16}$.

### Integer model with MTZ constraints
Let $x_{ij}=1$ if the tour goes from $i$ to $j$, and let $u_i$ be the position of city $i$.
$$
\begin{aligned}
\min\ &\sum_{i\ne j}c_{ij}x_{ij}\\
\text{s.t. }&\sum_{i\ne j}x_{ij}=1\ \ \forall j,\qquad\sum_{j\ne i}x_{ij}=1\ \ \forall i,\\
&u_i-u_j+n\,x_{ij}\le n-1\quad\forall\,i\ne j,\ i,j\ge2,\\
&x_{ij}\in\{0,1\},\ u_i\ge0.
\end{aligned}
$$
Without the $u$ constraints this is the [[Assignment Problem]], whose solution may be several disjoint cycles (**subtours**).

*The constraints forbid subtours.* Suppose there is a cycle of $k$ cities that does not contain city 1. Add the constraint over its $k$ arcs. The $u$ terms cancel and leave $nk\le(n-1)k$, which is false.

*They allow every tour.* Let $u_i$ be the position of $i$, with city 1 in position 1. If $x_{ij}=1$, then $u_i-u_j=-1$ and the left side equals $n-1$. If $x_{ij}=0$, then $u_i-u_j\le n-2$. $\square$

The model is compact, with $O(n^2)$ constraints, but its relaxation is weak. Specialised solvers add subtour cuts $\sum_{i,j\in S}x_{ij}\le\lvert S\rvert-1$ as they are violated.

<!-- ADDED: canonical, not in course sources -->
### Difficulty
The TSP is [[NP-Hardness|NP-hard]]. The Held-Karp dynamic program solves it in $O(n^22^n)$: let $C(S,j)$ be the cheapest path from city 1 that visits the set $S$ and ends at $j\in S$, so that
$$C(S,j)=\min_{i\in S\setminus\{j\}}\left[C(S\setminus\{j\},i)+c_{ij}\right].$$
For metric instances, Christofides' algorithm guarantees a tour of at most $1.5$ times the optimum. For general costs, no constant factor is possible unless P = NP.

### Heuristics
| Method | Idea |
|---|---|
| Nearest neighbour | go to the closest unvisited city; $O(n^2)$; the last arcs tend to be long |
| Cheapest insertion | insert the city that lengthens the partial tour least |
| 2-opt | replace edges $(a,b),(c,d)$ by $(a,c),(b,d)$ while that shortens the tour |
| [[Ant Colony Optimization]] | ants build tours guided by pheromone and distance |
| [[Genetic Algorithm]] | permutations with order crossover and inversion |

In the plane, an optimal tour never crosses itself: 2-opt on two crossing edges always shortens it, by the triangle inequality.

> [!warning] Two errors that make comparisons meaningless
> - Ordinary crossover on permutations repeats cities and skips others, so the "tour" is too short or simply invalid. See [[Crossover and Mutation Operators]].
> - All methods must count the same length. One that leaves out the return to the start cannot be compared with one that includes it.

## Examples
**Seven cities** (Actividad 2). Roads and costs: 1–2: 12, 1–3: 10, 1–7: 12, 2–3: 8, 2–4: 12, 3–4: 11, 3–5: 3, 3–7: 9, 4–5: 11, 4–6: 10, 5–6: 6, 5–7: 7, 6–7: 9.
- Of the 360 possible cycles, only 10 use existing roads.
- The optimum is $1\,2\,4\,6\,7\,5\,3\,1$, with $12+12+10+9+7+3+10=63$. The next best has length 64.
- Nearest neighbour from city 1 goes $1\to3\to5\to6\to7$ and is then stuck, because the only unvisited cities are 2 and 4 and city 7 has no road to either. On incomplete graphs a greedy method may fail to find any tour.
- Cheapest insertion does reach 63 here.

**One 100-city instance from the project**, one run of each method, counting the closed tour:

| Method | Length |
|---|---|
| Nearest neighbour, best of the 100 starting cities | 172.8 |
| Genetic algorithm (order crossover, inversion, 100 individuals, 1000 generations) | 167.0 |
| Ant System (20 ants, 100 cycles, $\alpha=1$, $\beta=3$, 10% evaporation) | 164.9 |
| Nearest neighbour followed by 2-opt | 158.2 |

A simple local search beat both plain metaheuristics on this instance. In practice they are combined with it. This is a single run, not a ranking of the methods.

## See also
[[Vehicle Routing Problem]], [[Assignment Problem]], [[Integer Programming]], [[NP-Hardness]], [[Ant Colony Optimization]], [[Genetic Algorithm]], [[Crossover and Mutation Operators]], [[Branch and Bound]], [[Eulerian and Hamiltonian Paths]]
