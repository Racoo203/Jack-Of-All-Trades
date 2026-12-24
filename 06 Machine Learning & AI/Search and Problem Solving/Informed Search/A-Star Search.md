---
title: "A* Search"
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
source_ref: "TC2032 deck S05, Ejercicio 5, project stage 2 (Planeación de rutas) with the scaled Mars map from the TC2032.101 repo; Russell & Norvig, AIMA 4e, §3.5.2-3.5.5"
tags: [intelligent-agents, search, informed-search, path-planning]
---
## Definition
**A\*** is best-first search with
$$
f(n)=g(n)+h(n),
$$
where $g(n)$ is the cost of the path to $n$ and $h(n)$ is a [[Heuristic Function]]. So $f(n)$ estimates the cost of the cheapest solution that passes through $n$. The goal test is applied when a node is selected for expansion, and in graph search a cheaper path to a frontier state replaces the old one.

## Properties
Assume finite $b$ and action costs $\ge\varepsilon>0$, and let $C^*$ be the optimal cost.

### Optimality with an admissible heuristic (tree search)
*Proof.* Suppose a suboptimal goal $G$ is about to be selected, so $g(G)>C^*$. Some node $m$ on an optimal path is in the frontier, with $g(m)=g^*(m)$. By admissibility
$$
f(m)=g^*(m)+h(m)\le g^*(m)+h^*(m)=C^*<g(G)=f(G),
$$
so $m$ would be selected before $G$, a contradiction. $\blacksquare$

### Optimality with a consistent heuristic (graph search)
1. **$f$ never decreases along a path**: $f(n')=g(n)+c(n,a,n')+h(n')\ge g(n)+h(n)=f(n)$.
2. **When a state is selected, its optimal path has been found.** Suppose $n$ is selected with $g(n)>g^*(n)$. On the optimal path to $n$, let $m$ be the first node not yet explored. It is in the frontier with $g(m)=g^*(m)$, and by step 1 along that path $f(m)\le g^*(n)+h(n)<g(n)+h(n)=f(n)$. Then $m$ would be selected first, a contradiction.
3. So closing explored states loses nothing, and the first goal selected is optimal. $\blacksquare$

### Why admissible is not enough for graph search
<!-- ADDED: canonical, not in course sources -->
Arcs $S\to A$ (1), $A\to C$ (1), $S\to B$ (1), $B\to C$ (2), $C\to G$ (3), with $h(S)=2$, $h(A)=4$, $h(B)=1$, $h(C)=1$. This is admissible, but $h(A)=4>1+h(C)$. A* expands $S$, $B$ ($f=2$) and $C$ through $B$ ($g=3$, $f=4$), then $A$ ($f=5$). The better path to $C$ is discarded because $C$ is closed, and A* returns cost 6 instead of 5. The cure is a consistent heuristic, or reopening closed nodes.

### What A* expands
With a consistent $h$: every node with $f(n)<C^*$ on a path where $f$ stays below $C^*$, some with $f(n)=C^*$, and none with $f(n)>C^*$. Any algorithm that uses the same heuristic and guarantees optimality must expand the nodes with $f<C^*$ as well, so A* is **optimally efficient**, up to ties.

### Memory is the limit
Every generated node is stored. Unless the error of $h$ grows no faster than $\log h^*$, the number of nodes is still exponential in the length of the solution. Low-memory versions: **IDA\*** ([[Iterative Deepening Search]] with a limit on $f$) and **SMA\***. Accepting a slightly worse solution (weighted A*, see [[Greedy Best-First Search]]) usually saves more.

### Special cases
$h=0$ gives [[Uniform-Cost Search]]; dropping $g$ gives [[Greedy Best-First Search]]; $h=h^*$ expands only nodes on optimal paths.

## Examples
**Paris to Cannes** (distances in [[Tree Search and Graph Search]], $h$ in [[Greedy Best-First Search]]). The heuristic is consistent. Expansions:

| # | City | $g+h=f$ |
|---|---|---|
| 1 | Paris | 0 + 1400 = 1400 |
| 2 | Bordeaux | 300 + 1100 = 1400 |
| 3 | Lyon | 650 + 780 = 1430 |
| 4 | Strasbourg | 320 + 1120 = 1440 |
| 5 | San Sebastián | 550 + 900 = 1450 |
| 6 | Grenoble | 775 + 680 = 1455 |
| 7 | Cannes | 1455 + 0 = **1455** |

It takes 7 expansions against 9 for uniform-cost: Geneva ($f=1460$) and Barcelona ($f=1460$) are never opened.

**Exercise graph.** Arcs $S\to A$ 3, $S\to B$ 1, $S\to C$ 5, $A\to G_1$ 10, $A\to E$ 7, $E\to G_1$ 2, $B\to C$ 2, $B\to F$ 2, $F\to D$ 1, $D\to G_2$ 5, $C\to G_3$ 11. Heuristic: $S$ 8, $A$ 9, $B$ 1, $C$ 3, $D$ 4, $E$ 1, $F$ 5.
- A* expands $S,B,C,F,D,G_2$ and returns $S,B,F,D,G_2$ with cost **9**. Greedy search returns $S,C,G_3$ with cost 16.
- Admissible: the true costs are $S$ 9, $A$ 9, $B$ 8, $C$ 11, $D$ 5, $E$ 2, $F$ 6, all at least $h$.
- Not consistent: $h(S)=8>1+h(B)=2$, and $h(A)=9>7+h(E)=8$. Here A* found the optimum anyway, but the theorem did not promise it.

**Mars rover route** (project map, one cell = 10.0174 m). From $(2850,6400)$ to $(3150,6800)$ metres, moving to any of the 8 neighbours if the height differs by less than 0.25 m, with the cost equal to the distance travelled. The straight line is 495 m, but the height limit forces a long detour.
<!-- ADDED: recomputed for this note from the project map -->

| Algorithm | Route (m) | Cells expanded |
|---|---|---|
| Depth-first | 331,453 | 49,537 |
| [[Breadth First Search]] | 3,587 | 29,708 |
| Uniform-cost | **3,386** | 28,962 |
| Greedy, straight-line $h$ | 4,352 | 6,387 |
| A*, straight-line $h$ | **3,386** | 9,384 |
| A*, octile $h$ | **3,386** | 8,710 |
| A*, Manhattan $h$ | 3,392 | 7,100 |

- Octile distance, $\max(\Delta r,\Delta c)+(\sqrt2-1)\min(\Delta r,\Delta c)$, is the exact distance on an empty 8-connected grid. It dominates the straight line, so it expands fewer cells.
- Manhattan distance is **not admissible** when diagonal moves are allowed (one diagonal costs $\sqrt2$, and it says 2). It is faster and its route is slightly worse. With 4 moves per cell it would be admissible.

> [!warning] The cost function defines what "optimal" means
> $c(s,a,s')$ has to be the length of the step. If it returns the distance from $s$ to the goal instead, A* minimises the sum of those distances, which is not the length of the route, and no admissibility argument about route length applies.

## See also
[[Heuristic Function]], [[Greedy Best-First Search]], [[Uniform-Cost Search]], [[Iterative Deepening Search]], [[Dijkstra's Algorithm]], [[Shortest Path Problem]], [[Branch and Bound]]
