---
title: "Minimum-Cost Flow Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Tema 2. Formulación de modelos de redes"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Reto Tema 2 (Formulación de modelos de redes); Actividad redes (costo mínimo)"
tags: [deterministic-optimization, network-optimization, linear-programming]
---
## Definition
A **network** is a directed graph $G=(V,A)$ (nodes and arcs; see [[Graph (Topology)]]). Each node $i$ has a **net supply** $b_i$: positive at a source (supply node), negative at a sink (demand node), and zero at a transshipment node. Each arc $(i,j)$ has a unit cost $c_{ij}$ and bounds $l_{ij}\le x_{ij}\le u_{ij}$. The **minimum-cost flow problem** is
$$\min\sum_{(i,j)\in A}c_{ij}x_{ij}\quad\text{s.t.}\quad\underbrace{\sum_{j:(i,j)\in A}x_{ij}-\sum_{j:(j,i)\in A}x_{ji}}_{\text{flow out}-\text{flow in}}=b_i\ \ \forall i\in V,\qquad l_{ij}\le x_{ij}\le u_{ij}.$$
The node equations are **flow conservation**. A feasible solution requires $\sum_ib_i=0$; otherwise add a dummy node to absorb the excess supply or demand.

## Properties
### It contains the classic network models
- [[Transportation Problem]]: only source and sink nodes, arcs from each source to each sink.
- **Transshipment problem:** sources, sinks and intermediate warehouses, with goods allowed to pass through nodes.
- [[Assignment Problem]]: a transportation problem with all supplies and demands equal to $1$.
- [[Shortest Path Problem]]: send one unit from $s$ to $t$ ($b_s=1$, $b_t=-1$) with arc lengths as costs.
- [[Maximum Flow Problem]]: add a return arc $t\to s$ with cost $-1$ and minimize, which maximizes the circulating flow.

<!-- ADDED: canonical, not in course sources -->
### Integrality theorem
The constraint matrix is the node–arc incidence matrix: each column has one $+1$ and one $-1$. It is **totally unimodular**. So if all $b_i$, $l_{ij}$ and $u_{ij}$ are integers, every basic feasible solution is integral, and the simplex method returns an integral optimal flow. This is why these models need no [[Integer Programming|integer constraints]].

<!-- ADDED: canonical, not in course sources -->
### Spanning-tree bases
The basic feasible solutions correspond to spanning trees of the network: the basic arcs form a tree, which has $\lvert V\rvert-1$ arcs because one conservation equation is redundant. The **network simplex method** pivots between trees. It uses node potentials $u_i$ with $u_i-u_j=c_{ij}$ on tree arcs (the dual variables) and reduced costs $c_{ij}-u_i+u_j$ on the non-tree arcs. It is the [[Simplex Method]] specialized to this structure and runs much faster in practice. The transportation algorithm's $u_i+v_j$ method is a special case (see [[Transportation Problem]]).

## Examples
**Distribution through warehouses** (course activity, structure only). Plants ship truckloads to two warehouses and the warehouses to three stores, with a capacity on every arc.
- Nodes: plants ($b_i$ = monthly production), warehouses ($b=0$, transshipment) and stores ($b=-$ demand).
- Arcs: plant→warehouse and warehouse→store, each with its cost per truckload and its maximum monthly loads.
- At each warehouse, conservation says inflow equals outflow.

One LP solve gives the whole distribution plan, and it is integral.

## See also
[[Transportation Problem]], [[Assignment Problem]], [[Shortest Path Problem]], [[Maximum Flow Problem]], [[Linear Programming]], [[LP Duality]], [[Graph (Topology)]]
