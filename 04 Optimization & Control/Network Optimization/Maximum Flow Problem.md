---
title: "Maximum Flow Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Tema 2. Formulación de modelos de redes"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Reto Tema 2 (problemas de máximo flujo); Actividad redes (flujo máximo)"
tags: [deterministic-optimization, network-optimization, graph-algorithms]
---
## Definition
In a directed network with arc capacities $u_{ij}\ge0$, a source $s$ and a sink $t$, the **maximum flow problem** finds the largest flow value $f$ that can be sent from $s$ to $t$:
$$\max f\quad\text{s.t.}\quad\text{outflow}(i)-\text{inflow}(i)=\begin{cases}f&i=s\\-f&i=t\\0&\text{otherwise}\end{cases},\qquad0\le x_{ij}\le u_{ij}.$$
An **$s$–$t$ cut** $(S,\bar S)$ is a partition of the nodes with $s\in S$ and $t\in\bar S$. Its **capacity** is the sum of $u_{ij}$ over the arcs from $S$ to $\bar S$.

## Properties
<!-- ADDED: canonical, not in course sources -->
### Max-flow min-cut theorem
The maximum flow value equals the minimum cut capacity.
*Weak direction.* For any feasible flow and any cut, $f=\sum_{S\to\bar S}x_{ij}-\sum_{\bar S\to S}x_{ji}\le\operatorname{cap}(S,\bar S)$. Sum the conservation equations over $S$.
*Equality.* Run augmenting paths until none is left. Let $S$ be the set of nodes still reachable from $s$ in the residual network. Every arc from $S$ to $\bar S$ is then saturated and every arc from $\bar S$ to $S$ is empty, so $f=\operatorname{cap}(S,\bar S)$.

The theorem is [[LP Duality]] for this LP. The minimum cut identifies the bottleneck.

<!-- ADDED: canonical, not in course sources -->
### Ford–Fulkerson (augmenting paths)
The **residual network** has, for each arc, a forward residual capacity $u_{ij}-x_{ij}$ and a backward residual $x_{ij}$, which allows flow to be cancelled.
1. Find an $s\to t$ path with positive residual capacity on every arc.
2. Push the bottleneck amount along it.
3. Repeat until no augmenting path exists.

With integer capacities each augmentation adds at least $1$, so the method terminates with an **integral** maximum flow. Choosing shortest augmenting paths ([[Breadth First Search]]; the Edmonds–Karp variant) bounds the work by $O(\lvert V\rvert\lvert A\rvert^2)$.

### Bipartite matching
Connect $s$ to each worker and each task to $t$ with capacity $1$, and add an arc from each worker to every task they accept. An integral maximum flow is a **maximum matching**: the largest number of tasks that can be done respecting preferences (the course's "five children, five chores" activity). König's theorem, used in the [[Assignment Problem]], is the min-cut side of this model.

<!-- ADDED: canonical, not in course sources -->
## Examples
Arcs (capacities): $s\to a$ 4, $s\to b$ 3, $a\to b$ 2, $a\to t$ 2, $b\to t$ 4.
- **Augmenting paths:** $s\to a\to t$ carries $2$; $s\to b\to t$ carries $3$; $s\to a\to b\to t$ carries $1$, which saturates $b\to t$. Total flow $6$.
- **Cuts:**
  - $(\{s,a,b\},\{t\})$ has capacity $2+4=6$, so the flow is maximum.
  - $(\{s\},\{a,b,t\})$ has capacity $7$.
  - $(\{s,a\},\{b,t\})$ has capacity $3+2+2=7$.
- **Bottleneck:** the arcs into $t$.

## See also
[[Minimum-Cost Flow Problem]], [[Shortest Path Problem]], [[Assignment Problem]], [[LP Duality]], [[Breadth First Search]], [[Graph (Topology)]]
