---
title: "Assignment Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Tema 3. El algoritmo del problema de transporte"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Reto Sesión 7 (modelo de asignación); Reto Tema 3 (método húngaro)"
tags: [deterministic-optimization, network-optimization, combinatorial-optimization]
---
## Definition
Assign $n$ agents to $n$ tasks, one to one, minimizing the total cost $c_{ij}$:
$$\min\sum_{i,j}c_{ij}x_{ij}\quad\text{s.t.}\quad\sum_jx_{ij}=1\ (\forall i),\quad\sum_ix_{ij}=1\ (\forall j),\quad x_{ij}\in\{0,1\}.$$
It is a [[Transportation Problem]] with all supplies and demands equal to $1$. By total unimodularity the binary constraint can be relaxed to $x_{ij}\ge0$: the LP has an integral optimal solution. Unequal numbers of agents and tasks are balanced with dummy rows or columns of zeros; forbidden pairs get cost $M$. A maximization (preferences, profits) becomes a minimization by using $\max_{k,l}c_{kl}-c_{ij}$ or $-c_{ij}$.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Reduction invariance
Subtracting a constant from every entry of one row (or column) lowers the cost of **every** assignment by that constant, because each assignment uses exactly one entry of each row. So it does not change which assignment is optimal. If a reduced matrix with all entries $\ge0$ has $n$ independent zeros (no two in the same row or column), assigning them is optimal for the original costs.

### Hungarian method
1. Subtract each row's minimum from that row, then each column's minimum from that column.
2. Cover all zeros with the fewest horizontal and vertical lines. If $n$ lines are needed, an optimal assignment exists among the zeros: select $n$ independent zeros and stop.
3. Otherwise let $\delta$ be the smallest uncovered entry. Subtract $\delta$ from every uncovered entry and add it to every entry covered twice. Return to step 2.

Step 3 equals subtracting $\delta$ from the uncovered rows and adding it to the covered columns, so it is again a reduction and preserves the optimum. It creates a new zero. The method runs in $O(n^3)$. König's theorem (minimum line cover equals maximum number of independent zeros) is what makes step 2 a correct stopping test, and it is a max-flow/min-cut statement (see [[Maximum Flow Problem]]).

<!-- ADDED: canonical, not in course sources -->
### Simplex is a poor fit
As an LP the assignment problem is highly degenerate: only $n$ of the $2n-1$ basic variables are positive. That is why the specialized Hungarian algorithm is used instead.

<!-- ADDED: canonical, not in course sources -->
## Examples
Four jobs on four machines with times
$$C=\begin{pmatrix}14&5&8&7\\2&12&6&5\\7&8&3&9\\2&4&6&10\end{pmatrix}.$$
1. **Row reduction** (mins $5,2,3,2$), then **column 4** reduced by $2$:
$$\begin{pmatrix}9&0&3&0\\0&10&4&1\\4&5&0&4\\0&2&4&6\end{pmatrix}.$$
2. **Cover:** three lines (row 1, row 3, column 1) cover all zeros, which is fewer than $4$.
3. **Adjust:** the smallest uncovered entry is $\delta=1$. Subtract it from the uncovered entries and add it at the two double-covered cells.
4. **Assign:** now four independent zeros exist: job 1→machine 2, job 2→machine 4, job 3→machine 3, job 4→machine 1. The total is $5+5+3+2=15$.

## See also
[[Transportation Problem]], [[Minimum-Cost Flow Problem]], [[Maximum Flow Problem]], [[Integer Programming]], [[Neuron Matching for Model Averaging]]
