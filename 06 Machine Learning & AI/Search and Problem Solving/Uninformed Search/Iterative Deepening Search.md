---
title: "Iterative Deepening Search"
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
source_ref: "TC2032 deck S04 (Profundización iterativa y profundidad limitada); Russell & Norvig, AIMA 4e, §3.4.4"
tags: [intelligent-agents, search, uninformed-search]
---
## Definition
**Depth-limited search** (DLS) is [[Depth First Search]] that treats nodes at depth $\ell$ as if they had no successors. It returns a solution, *failure* (no solution at all) or *cutoff* (there may be one below the limit).

**Iterative deepening search** (IDS) runs DLS with $\ell=0,1,2,\dots$ until the result is not cutoff:
```
function ITERATIVE-DEEPENING(problem):
    for depth = 0 to infinity:
        result = DEPTH-LIMITED(problem, depth)
        if result != cutoff: return result
```
It combines the small memory of depth-first search with the guarantees of [[Breadth First Search]].

## Properties
### Completeness and optimality
With finite $b$, iteration $\ell=d$ explores every node of depth at most $d$, so it finds a goal at depth $d$, and no earlier iteration can have found one. So IDS is complete, and it returns a shallowest goal, which is optimal when all actions cost the same.

Depth-limited search alone is incomplete if $\ell<d$ and not optimal if $\ell>d$. A good fixed limit is the diameter of the state space, if known.

### Repeating the upper levels is cheap
Nodes at depth $i$ are generated $d-i+1$ times:
$$
N_{\text{IDS}}=\sum_{i=1}^{d}(d-i+1)\,b^{i}
\;\le\; b^d\sum_{k\ge1}k\,b^{1-k}
= b^{d}\left(\frac{b}{b-1}\right)^{2}.
$$
So the time is $O(b^d)$, the same order as breadth-first. For $b=10$ and $d=5$, IDS generates 123,450 nodes and breadth-first 111,110: only 11% more, because almost all the nodes are in the last level.

### Memory
Only the current path and the siblings along it are stored: $O(bd)$. For $b=10$, $d=16$ and 1000 bytes per node, that is about 160 kB, against about 10 exabytes for breadth-first search.

### When to use it
It is the default uninformed method when the state space is large and the depth of the solution is unknown. Its weakness is that, as tree search, it re-explores states reached by several paths. Using $f=g+h$ as the limit instead of the depth gives **IDA\***, the low-memory version of [[A-Star Search]].

## Examples
**Paris to Cannes** (map in [[Tree Search and Graph Search]]), visiting successors in alphabetical order.
- $\ell=0$: Paris. Cutoff.
- $\ell=1$: Paris, Bordeaux, Strasbourg. Cutoff.
- $\ell=2$: adds Lyon and San Sebastián under Bordeaux, Geneva and Lyon under Strasbourg. Cutoff.
- $\ell=3$: everything below Bordeaux fails, then Strasbourg, Geneva, **Cannes**. The solution has 3 roads and cost 1460, the same as breadth-first.

## See also
[[Depth First Search]], [[Breadth First Search]], [[Tree Search and Graph Search]], [[A-Star Search]]
