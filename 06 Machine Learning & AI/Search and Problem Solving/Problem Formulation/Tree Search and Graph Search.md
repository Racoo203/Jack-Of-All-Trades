---
title: "Tree Search and Graph Search"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
unit: "Problem Formulation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S04 (Búsqueda sin información); Russell & Norvig, AIMA 4e, §3.3-3.4"
tags: [intelligent-agents, search, algorithms]
---
## Definition
Both are general schemes for solving a [[Search Problem]]. They grow a **search tree** from the initial state, and differ in whether they remember the states already visited.

A **node** is a record: state, parent node, action that produced it, depth and path cost $g(n)$. Nodes are not states: one state can appear in many nodes, one for each path that reaches it. **Expanding** a node generates its successors. The **frontier** holds the nodes generated and not yet expanded.

```
function GRAPH-SEARCH(problem, strategy):
    frontier = {node(initial state)};  explored = {}
    loop:
        if frontier is empty: return failure
        n = remove a node from frontier, chosen by strategy
        if n.state is a goal: return the path to n
        add n.state to explored                          # graph search only
        for each successor m of n:
            if m.state is not in explored or frontier:   # graph search only
                add m to frontier
            else if m.state is in frontier with a higher path cost:
                replace that node with m                 # for cost-based strategies
```
**Tree search** omits the lines marked "graph search only". The **strategy**, that is, the order of the frontier, is what distinguishes one algorithm from another:

| Algorithm | Next node |
|---|---|
| [[Breadth First Search]] | oldest (FIFO queue) |
| [[Depth First Search]] | newest (LIFO stack) |
| [[Uniform-Cost Search]] | smallest $g(n)$ |
| [[Greedy Best-First Search]] | smallest $h(n)$ |
| [[A-Star Search]] | smallest $g(n)+h(n)$ |

## Properties
### Separation property
In graph search the frontier separates the explored states from the unexplored ones: every path from the initial state to an unexplored state passes through the frontier. *Proof.* True at the start, when the frontier is the initial state. Expanding $n$ moves it to explored and puts every unvisited successor in the frontier, so no arc goes directly from an explored state to an unseen one. $\blacksquare$ Hence a finite space is explored systematically, and failure means that no solution exists.

### The cost of forgetting
With reversible actions the search tree is infinite even when the space is finite: Paris, Bordeaux, Paris, and so on. On a grid with 4 moves per cell, a tree of depth $d$ has $4^d$ leaves but only about $2d^2$ distinct states. Graph search pays memory to avoid that repetition. A compromise is to check only the current path for cycles, which costs $O(d)$ memory.

### Measuring performance
- **Completeness**: does it find a solution whenever one exists?
- **Optimality**: is the solution found the cheapest?
- **Time**: nodes generated.
- **Space**: nodes held in memory.

These are expressed with $b$ (branching factor), $d$ (depth of the shallowest goal), $m$ (maximum depth), $\ell$ (depth limit), $C^*$ (optimal cost) and $\varepsilon$ (smallest action cost).

### Comparison of uninformed strategies (tree search)
| | Breadth-first | Uniform-cost | Depth-first | Depth-limited | Iterative deepening | Bidirectional |
|---|---|---|---|---|---|---|
| Complete | yes (1) | yes (1,2) | no | no | yes (1) | yes (1,4) |
| Optimal | yes (3) | yes | no | no | yes (3) | yes (3,4) |
| Time | $O(b^d)$ | $O(b^{1+\lfloor C^*/\varepsilon\rfloor})$ | $O(b^m)$ | $O(b^\ell)$ | $O(b^d)$ | $O(b^{d/2})$ |
| Space | $O(b^d)$ | $O(b^{1+\lfloor C^*/\varepsilon\rfloor})$ | $O(bm)$ | $O(b\ell)$ | $O(bd)$ | $O(b^{d/2})$ |

(1) $b$ finite, and the space is finite or has a solution. (2) All costs $\ge\varepsilon>0$. (3) All actions cost the same. (4) Both directions breadth-first or uniform-cost.

### When to test for the goal
Testing a node when it is **generated** is safe for breadth-first search with equal costs and saves a whole level. For cost-based strategies the test must wait until the node is **selected for expansion**, because a cheaper path to the goal may still be in the frontier.

## Examples
**Tour of Europe** (the course's running example, Paris to Cannes). Road distances: Paris-Bordeaux 300, Paris-Strasbourg 320, Bordeaux-San Sebastián 250, Bordeaux-Lyon 350, Strasbourg-Lyon 340, Strasbourg-Geneva 510, San Sebastián-Barcelona 430, Lyon-Grenoble 125, Geneva-Cannes 630, Barcelona-Cannes 485, Grenoble-Cannes 680.

| Strategy | Route found | Cost |
|---|---|---|
| Breadth-first | Paris, Strasbourg, Geneva, Cannes | 1460 |
| Depth-first | Paris, Bordeaux, San Sebastián, Barcelona, Cannes | 1465 |
| Uniform-cost, A* | Paris, Bordeaux, Lyon, Grenoble, Cannes | **1455** |

Breadth-first finds the route with the fewest roads, which is not the shortest one.

## See also
[[Search Problem]], [[Breadth First Search]], [[Depth First Search]], [[Uniform-Cost Search]], [[Iterative Deepening Search]], [[Bidirectional Search]], [[A-Star Search]]
