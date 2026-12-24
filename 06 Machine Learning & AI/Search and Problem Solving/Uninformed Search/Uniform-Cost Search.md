---
title: "Uniform-Cost Search"
domain: "Machine Learning & AI"
course: "Search and Problem Solving"
course_code: "TC2032"
course_name: "Intelligent Agents"
course_unit: "3. Agentes inteligentes de búsqueda"
unit: "Uninformed Search"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2032 deck S04; Russell & Norvig, AIMA 4e, §3.4.2"
tags: [intelligent-agents, search, uninformed-search, graph-algorithms]
---
## Definition
**Uniform-cost search** (UCS) is [[Tree Search and Graph Search|graph search]] that always expands the frontier node with the lowest path cost $g(n)$, using a priority queue. A successor already in the frontier with a higher cost is replaced by the cheaper copy. The goal test is applied when a node is *selected*, not when it is generated.

It is [[Dijkstra's Algorithm]] written for a [[Search Problem]]: it starts with one node instead of the whole graph, builds the graph as it goes and stops at the first goal.

## Properties
### Optimality
If all action costs are nonnegative, UCS returns an optimal solution.

*Proof.* (i) Path costs never decrease along a path, so nodes are selected in nondecreasing order of $g$. (ii) When $n$ is selected, $g(n)$ is the optimal cost to its state. Otherwise there is a cheaper path to that state. By the separation property it crosses the frontier at some node $m$, and taking the first such node, $m$ is reached with $g(m)\le$ the cost of the cheaper path $<g(n)$. Then $m$ would have been selected before $n$, a contradiction. (iii) So the first goal selected has the lowest cost of all goals. $\blacksquare$

### Completeness
It needs every cost to be at least some $\varepsilon>0$. With zero-cost cycles, or costs that shrink like $1/2^k$, it can expand infinitely many nodes without passing a finite cost.

### Complexity
UCS expands every node with $g(n)<C^*$. Such a node has depth at most $C^*/\varepsilon$, so time and space are $O(b^{1+\lfloor C^*/\varepsilon\rfloor})$. This can be much worse than $b^d$: the search explores long chains of cheap actions before trying one expensive useful one. When all costs are equal it behaves like [[Breadth First Search]], with one more level because of the late goal test.

### Limits
It spreads in all directions from the start, because it knows nothing about where the goal is. Adding an estimate of the remaining cost gives [[A-Star Search]]; UCS is A* with $h=0$.

## Examples
**Paris to Cannes** (distances in [[Tree Search and Graph Search]]). Order of expansion, with $g$:

| # | City | $g$ | What happens |
|---|---|---|---|
| 1 | Paris | 0 | adds Bordeaux 300, Strasbourg 320 |
| 2 | Bordeaux | 300 | adds San Sebastián 550, Lyon 650 |
| 3 | Strasbourg | 320 | Lyon at 660 is discarded; adds Geneva 830 |
| 4 | San Sebastián | 550 | adds Barcelona 980 |
| 5 | Lyon | 650 | adds Grenoble 775 |
| 6 | Grenoble | 775 | adds Cannes 1455 |
| 7 | Geneva | 830 | Cannes at 1460 is discarded |
| 8 | Barcelona | 980 | Cannes at 1465 is discarded |
| 9 | Cannes | 1455 | goal selected: optimal |

Cannes was generated at step 6, and UCS still had to rule out Geneva and Barcelona before accepting it.

## See also
[[Dijkstra's Algorithm]], [[Shortest Path Problem]], [[A-Star Search]], [[Breadth First Search]], [[Tree Search and Graph Search]]
