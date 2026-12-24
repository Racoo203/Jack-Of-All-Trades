---
title: "Greedy Best-First Search"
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
source_ref: "TC2032 deck S05, Ejercicio 5, project stage 2; Russell & Norvig, AIMA 4e, §3.5.1"
tags: [intelligent-agents, search, informed-search]
---
## Definition
**Best-first search** expands the frontier node with the smallest value of an evaluation function $f(n)$. **Greedy** best-first search uses only the [[Heuristic Function|heuristic]]:
$$
f(n)=h(n),
$$
so it always expands the node that *looks* closest to the goal and ignores the cost already paid.

## Properties
### Not optimal
It ignores $g(n)$, so it can follow a very expensive path whose nodes look close to the goal. On the exercise graph of [[A-Star Search]] it returns cost 16 when the optimum is 9.

### Completeness
Graph search on a finite space is complete, because every state is eventually explored. Tree search is not: with reversible actions it can bounce forever between two states that both look good. This is the typical failure in front of a dead end.

### Complexity
Worst case $O(b^m)$ in time and space, with $m$ the maximum depth. With a good heuristic it can go almost straight to the goal, and it often expands far fewer nodes than A*.

### Weighted compromise
<!-- ADDED: canonical, not in course sources -->
Weighted A* uses $f=g+Wh$ with $W\ge1$. It moves from A* ($W=1$) towards greedy search ($W\to\infty$). If $h$ is admissible, its solution costs at most $W\,C^*$.

*Proof.* While an optimal path is incomplete, some node $m$ of it is in the frontier with $g(m)=g^*(m)$, so $f(m)=g^*(m)+Wh(m)\le W\,(g^*(m)+h^*(m))=W\,C^*$. A goal $G$ selected before $m$ has $g(G)=f(G)\le f(m)\le W\,C^*$. $\blacksquare$ (For tree search, or graph search that reopens nodes.)

## Examples
**Paris to Cannes**, with $h$ = straight-line distance to Cannes: Paris 1400, Bordeaux 1100, Strasbourg 1120, San Sebastián 900, Lyon 780, Geneva 630, Barcelona 480, Grenoble 680, Cannes 0.

Paris → Bordeaux (1100 beats 1120) → Lyon (780 beats 900) → Grenoble (680) → Cannes. Only 5 nodes are expanded, and the route costs 1455, which happens to be optimal. The choice of Bordeaux over Strasbourg was decided by 20 km of estimate, so this was luck and not a guarantee.

On the Mars map of the course project, greedy search expanded fewer nodes than A* but its route was 29% longer (table in [[A-Star Search]]).

## See also
[[A-Star Search]], [[Heuristic Function]], [[Tree Search and Graph Search]], [[Hill Climbing]]
