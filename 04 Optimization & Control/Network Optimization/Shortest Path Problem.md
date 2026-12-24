---
title: "Shortest Path Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Tema 2. Formulación de modelos de redes"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA2001B Reto Tema 2 (problemas de camino más corto)"
tags: [deterministic-optimization, network-optimization, graph-algorithms]
---
## Definition
In a directed graph with arc lengths $c_{ij}$ (distance, time or cost), the **shortest path problem** finds a path from an origin $s$ to a destination $t$ (or to every node) with the smallest total length. As a [[Minimum-Cost Flow Problem]] it sends one unit of flow:
$$\min\sum c_{ij}x_{ij}\quad\text{s.t.}\quad\text{outflow}-\text{inflow}=\begin{cases}1&i=s\\-1&i=t\\0&\text{otherwise}\end{cases},\quad x_{ij}\ge0 .$$
Total unimodularity gives a 0/1 optimum, so $x_{ij}=1$ marks the arcs of the path.

## Properties
### Dijkstra's algorithm (nonnegative lengths)
1. Set the labels $d(s)=0$ and $d(v)=\infty$ for every other node. Start with all nodes unsettled.
2. Repeatedly settle the unsettled node $u$ with the smallest label.
3. For each arc $(u,v)$, set $d(v)\leftarrow\min(d(v),d(u)+c_{uv})$, recording $u$ as $v$'s predecessor when the label improves.

When a node is settled, its label is its true distance.
*Proof idea.* Any other path to $u$ leaves the settled set through some unsettled node whose label is already $\ge d(u)$, and the remaining arcs have nonnegative length. Following predecessors back from $t$ gives the path.

With a binary heap the running time is $O((\lvert V\rvert+\lvert A\rvert)\log\lvert V\rvert)$. Dijkstra **fails with negative arc lengths**.

### Other cases
- **Negative lengths, no negative cycles:** Bellman–Ford, $O(\lvert V\rvert\lvert A\rvert)$, which also detects negative cycles.
- **All pairs:** Floyd–Warshall, $O(\lvert V\rvert^3)$.
- **Unit lengths:** [[Breadth First Search]].
- **Acyclic networks** (project scheduling, multi-stage decisions): process nodes in topological order; longest paths there give critical paths.

All of these rest on the same optimality principle, $d(v)=\min_u\{d(u)+c_{uv}\}$, the deterministic [[Bellman equation]] of [[Dynamic programming]].

### Duality
The dual of the LP assigns node potentials $\pi$ with $\pi_v-\pi_u\le c_{uv}$ on every arc, and maximizes $\pi_t-\pi_s$. The shortest-path distances are optimal potentials: each arc on the path is tight.

## Examples
Arcs (lengths): $s\to a$ 4, $s\to b$ 2, $b\to a$ 1, $a\to c$ 5, $b\to c$ 8, $b\to d$ 10, $c\to d$ 2, $c\to t$ 6, $d\to t$ 2. Dijkstra settles the nodes in this order:
- $s$: $0$.
- $b$: $2$.
- $a$: $3$, via $b$; this beats the direct $4$.
- $c$: $8$, via $a$.
- $d$: $10$, via $c$; this beats $12$ via $b$.
- $t$: $12$, via $d$; this beats $14$ via $c$.

The shortest path is $s\to b\to a\to c\to d\to t$ with length $12$.

## See also
[[Minimum-Cost Flow Problem]], [[Maximum Flow Problem]], [[Breadth First Search]], [[Dynamic programming]], [[Bellman equation]], [[Vehicle Routing Problem]], [[Graph (Topology)]], [[Uniform-Cost Search]], [[A-Star Search]], [[IP Routing]]
