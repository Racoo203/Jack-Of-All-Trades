---
title: "Transportation Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Tema 3. El algoritmo del problema de transporte"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Reto Tema 3 (esquina noroeste, Vogel, algoritmo simplex de transporte); Reto Sesiones 4-6"
tags: [deterministic-optimization, network-optimization, linear-programming]
---
## Definition
Ship a single good from $m$ sources with supplies $s_i$ to $n$ destinations with demands $d_j$, at unit cost $c_{ij}$:
$$\min\sum_{i,j}c_{ij}x_{ij}\quad\text{s.t.}\quad\sum_jx_{ij}=s_i\ (\forall i),\quad\sum_ix_{ij}=d_j\ (\forall j),\quad x_{ij}\ge0 .$$
The problem is **balanced** if $\sum_is_i=\sum_jd_j$. Otherwise add a dummy destination (with demand equal to the excess supply and zero cost, meaning unshipped goods) or a dummy source (excess demand, meaning unmet demand, possibly with a shortage penalty). Arcs that are not allowed get a prohibitive cost $M$. It is a special [[Minimum-Cost Flow Problem]].

## Properties
<!-- ADDED: canonical, not in course sources -->
### Structure
- A balanced problem is always feasible (for example, by the northwest-corner rule).
- One of the $m+n$ equations is redundant, so a basic feasible solution has $m+n-1$ basic cells.
- Those cells contain no cycle (they form a spanning tree of the bipartite graph).
- With integer supplies and demands, the basic solutions are integral (total unimodularity).

### Initial solutions
- **Northwest-corner rule:** start at cell $(1,1)$, ship $\min(s_i,d_j)$, cross out the exhausted row or column, and move right or down. It ignores costs, so it is fast but usually poor.
- **Least-cost method:** repeatedly fill the cheapest remaining cell.
- **Vogel's approximation method (VAM):** for every remaining row and column, compute the **penalty**, the difference between its two smallest costs. In the row or column with the largest penalty, fill the cheapest cell as much as possible, then update. It usually starts close to the optimum.

### Optimality test: the $u_i+v_j$ method (MODI)
The dual of the transportation LP has variables $u_i$ (sources) and $v_j$ (destinations) with $u_i+v_j\le c_{ij}$.
1. For the current basis, solve $u_i+v_j=c_{ij}$ on the $m+n-1$ basic cells, setting $u_1=0$.
2. Compute the reduced cost $\bar c_{ij}=c_{ij}-u_i-v_j$ of every non-basic cell.
3. If all are $\ge0$, the plan is optimal (complementary slackness; see [[LP Duality]]).
4. Otherwise the most negative cell enters. Find the unique **loop** through basic cells that alternates $+$ and $-$. Shift the smallest amount found on a $-$ cell around the loop; the cell that drops to $0$ leaves.

This is the [[Simplex Method]] carried out on the cost table.

<!-- ADDED: canonical, not in course sources -->
### Degeneracy
If an allocation exhausts a row and a column at once, the basis has fewer than $m+n-1$ positive cells. Keep a basic cell with value $0$ so that the $u_i,v_j$ can still be computed.

<!-- ADDED: canonical, not in course sources -->
## Examples
Three plants with supplies $35,50,40$ and four cities with demands $45,20,30,30$ (balanced at $125$), costs
$$C=\begin{pmatrix}8&6&10&9\\9&12&13&7\\14&9&16&5\end{pmatrix}.$$
- **Northwest corner:** $x_{11}=35$, $x_{21}=10$, $x_{22}=20$, $x_{23}=20$, $x_{33}=10$, $x_{34}=30$, at cost $1180$.
- **Vogel, first step:** the largest penalty is row 3 ($9-5=4$), so fill $x_{34}=30$.
- **Vogel result:** $x_{12}=10$, $x_{13}=25$, $x_{21}=45$, $x_{23}=5$, $x_{32}=10$, $x_{34}=30$, at cost $1020$.
- **Optimality check:** the $u_i+v_j$ test finds no negative reduced cost, so $1020$ is the optimum. Here Vogel's starting plan is already optimal.

## See also
[[Minimum-Cost Flow Problem]], [[Assignment Problem]], [[LP Duality]], [[Simplex Method]], [[Linear Programming]]
