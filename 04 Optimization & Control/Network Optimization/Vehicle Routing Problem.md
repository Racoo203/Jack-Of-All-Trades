---
title: "Vehicle Routing Problem"
domain: "Optimization & Control"
course: "Network Optimization"
course_code: "MA2001B"
course_name: "Deterministic Optimization"
course_unit: "Reto - Tema 1. Introducción al reto"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2001B Reto (ruteo de vehículos para reforestación; Entregables 1-3, Reto ejercicio)"
tags: [deterministic-optimization, network-optimization, combinatorial-optimization, heuristics]
---
## Definition
The **capacitated vehicle routing problem** (CVRP): a fleet of identical vehicles with capacity $Q$ starts and ends at a depot $0$ and must visit customers $1,\dots,n$ with demands $q_i\le Q$, each exactly once. Travel costs or times $c_{ij}$ are given. The goal is to find routes that minimize total cost (and often the number of vehicles), with each route's load at most $Q$.

Common extensions:
- a maximum route duration (a working day);
- time windows;
- several depots;
- pickups and deliveries;
- asymmetric costs.

With one vehicle and unlimited capacity, the CVRP is the [[Traveling Salesman Problem|travelling salesman problem]] (TSP).

## Properties
<!-- ADDED: canonical, not in course sources -->
### Formulation (two-index, outline)
Let $x_{ij}\in\{0,1\}$ mean that some vehicle travels from $i$ to $j$. Minimize $\sum c_{ij}x_{ij}$ subject to:
- each customer is entered once and left once;
- $K$ vehicles leave and return to the depot;
- capacity and subtour elimination constraints such as
$$\sum_{i\in S}\sum_{j\notin S}x_{ij}\ge\left\lceil\frac{\sum_{i\in S}q_i}{Q}\right\rceil\quad\text{for all customer subsets }S,$$
which force enough vehicles into every group of customers.

There are exponentially many such constraints. Exact methods ([[Branch and Bound]] with cuts, column generation over routes) work up to a few hundred customers. The problem is [[NP-Hardness|NP-hard]], so practice relies on heuristics.

<!-- ADDED: canonical, not in course sources -->
### Constructive heuristics
- **Nearest neighbour:** from the depot, go to the closest unvisited customer that still fits (capacity and time). Return when nothing fits and start a new route. It is simple but myopic: the last legs of a route tend to be long.
- **Clarke–Wright savings:**
  1. Start with one route $0\to i\to0$ per customer.
  2. Compute the **saving** $s_{ij}=c_{0i}+c_{0j}-c_{ij}$ of serving $i$ and $j$ consecutively on one route instead of separately.
  3. Process the pairs in decreasing order of saving. Merge the two routes when $i$ and $j$ are at the ends of different routes and the merged route respects capacity and duration.
- **Sweep:** sort customers by polar angle around the depot and cut the sequence into feasible clusters. Then solve a TSP within each cluster.

<!-- ADDED: canonical, not in course sources -->
### Improvement heuristics
- **2-opt:** remove two arcs of a route and reconnect the other way when that shortens it; with asymmetric costs, check that reversing a segment does not make it longer.
- **Relocate and exchange moves** between routes.
- **[[Metaheuristic|Metaheuristics]]** (tabu search, [[Simulated Annealing|simulated annealing]], [[Genetic Algorithm|genetic algorithms]]) built on these moves.

## Examples
<!-- ADDED: canonical, not in course sources -->
**Savings on a small symmetric instance.** Depot distances $c_{01},\dots,c_{04}=4,5,4,6$. Customer distances $c_{12}=3$, $c_{13}=7$, $c_{14}=8$, $c_{23}=6$, $c_{24}=5$, $c_{34}=3$. Demands $4,3,3,4$, capacity $10$.
1. **Savings:** $s_{34}=7$, $s_{12}=6$, $s_{24}=6$, $s_{23}=3$, $s_{14}=2$, $s_{13}=1$.
2. **Merges:** merge 3–4 (load $7$), then 1–2 (load $7$). Every later merge would give a load of $14>10$ and is rejected.
3. **Routes:** $0\to1\to2\to0$ (length $12$) and $0\to3\to4\to0$ (length $13$). The total is $25$, against $38$ for four separate trips, a saving of $6+7=13$.

**Course reto.** Reforestation seedling delivery in the Mexican high plateau, with customer volumes and asymmetric travel times, an 8-hour working day and a vehicle capacity. Required: build the graph, design and program a route-construction algorithm, then improve the routes.

## See also
[[Shortest Path Problem]], [[Integer Programming]], [[Branch and Bound]], [[Minimum-Cost Flow Problem]], [[Graph (Topology)]]
