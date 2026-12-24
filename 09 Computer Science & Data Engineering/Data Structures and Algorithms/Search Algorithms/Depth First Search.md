---
title: "Depth First Search"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); TC2032 deck S04 (Búsqueda sin información); Russell & Norvig, AIMA 4e, §3.4.3"
tags: [data-structures-algorithms]
---
## Definition
**Depth-first search** (DFS) follows one path of a [[Graph (Topology)|graph]] as far as it can, and goes back to the last vertex with unvisited neighbours when it gets stuck. The pending vertices behave as a **stack** (last in, first out), usually the call stack of a recursive function. For a [[Search Problem]] it is [[Tree Search and Graph Search|tree or graph search]] that always expands the newest node.

### Algorithm step by step
Input: Graph $G$, Initial vertex $A$.
Output: Dictionary with the depth at which each vertex is found from $A$ and dictionary with the precedents.
<!-- CORRECTED: original said "Dictionary with the distances from A"; changed because DFS records depths along its own path, not distances (C gets 4 but is adjacent to A) -->

Step 1: Assign a distance $0$ to the origin $A$ and mark the rest of the vertices with distance $\infty$. Assign the predecessor of all vertices as `NULL`. Add $A$ to the visited list $z$.

```
L = {
	"A": ["B", "C"],
	"B": ["A", "D", "E"],
	"C": ["A", "F"],
	"D": ["B"],
	"E": ["B", "F"],
	"F": ["C", "E"]
}
```
So the distance dictionary and predecessor dictionary look as follows:
```
dist = {
	"A": 0,
	"B": ∞,
	"C": ∞,
	"D": ∞,
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": NULL,
	"C": NULL,
	"D": NULL,
	"E": NULL,
	"F": NULL
}
```
Step 2: For all neighbors $w$ of vertex $v$ in which we currently stand, if $w$ hasn't been visited yet:
- Assign `dist[w] = dist[v] + 1`
- Assign `pred[w] = v`
Continue exploring from $w$

Step 3: When $v$ doesn't have any neighbors to visit, return to the predecessor and continue with the next neighbor that hasn't been visited from this predecessor.

Step 4: Return the dictionary of the distances and predecessors.

With $v = A$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": ∞,
	"D": ∞,
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": NULL,
	"E": NULL,
	"F": NULL
}
```
With $v = w = B$:
```
dist = {
	"A": 0, # Already visited, skipped
	"B": 1,
	"C": ∞,
	"D": 2, # New w
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": NULL,
	"F": NULL
}
```
With $v = w = D$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": ∞,
	"D": 2, # Already visited, skipped
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": NULL,
	"F": NULL
}
```
All neighbors visited, so we return $v = B$
```
dist = {
	"A": 0,
	"B": 1,
	"C": ∞,
	"D": 2, # Already visited, skipped
	"E": 2, # New w
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": "B",
	"F": NULL
}
```
With $v = w = E$:
```
dist = {
	"A": 0,
	"B": 1, # Already visited, skipped
	"C": ∞,
	"D": 2,
	"E": 2,
	"F": 3, # New w
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": NULL,
	"D": "B",
	"E": "B",
	"F": "E"
}
```
With $v = w = F$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": 4, # New w
	"D": 2,
	"E": 2,
	"F": 3,
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "F",
	"D": "B",
	"E": "B",
	"F": "E"
}
```

> [!warning] `dist` is not the shortest distance
> Here `dist` is the depth at which DFS found each vertex. $C$ gets 4 (path $A,B,E,F,C$) although it is a neighbour of $A$. For shortest distances use [[Breadth First Search]].

## Properties
### Memory (TC2032)
As tree search, DFS stores only the current path and the untried siblings along it: $O(bm)$ nodes, with $b$ the branching factor and $m$ the maximum depth. With backtracking that generates one successor at a time and undoes it, $O(m)$ is enough. This is its great advantage over [[Breadth First Search]], which needs $O(b^d)$. Graph search loses the advantage, because it must also store the visited vertices.

### Time (TC2032)
- Explicit graph with adjacency lists: $O(\lvert V\rvert+\lvert E\rvert)$.
- Search tree: $O(b^m)$, which can be far worse than $O(b^d)$ if the tree is much deeper than the shallowest goal. If there are many solutions it may find one quickly.

### Neither complete nor optimal (TC2032)
- On infinite trees, or as tree search with cycles, it can follow one branch forever. Graph search on a finite space is complete.
- It returns the *first* goal it meets, which can be deep and expensive.

[[Iterative Deepening Search]] fixes both problems by raising a depth limit step by step, and keeps the small memory.

### Uses
<!-- ADDED: canonical, not in source notes -->
- Backtracking for constraints: [[Backtracking Search]].
- Detecting cycles: an edge to a vertex still on the current path closes a cycle.
- Topological order of a directed acyclic graph: the reverse of the order in which vertices finish.
- Connected components: one DFS from each unvisited vertex.

## Examples
**Paris to Cannes (TC2032)**, map in [[Tree Search and Graph Search]], taking the leftmost branch first: Paris, Bordeaux, San Sebastián, Barcelona, Cannes, with cost 1465. It expands only the nodes on its path, and the route is the most expensive of those compared there.

## See also
[[Graph (Topology)]], [[Irreducible Class]], [[Breadth First Search]], [[Iterative Deepening Search]], [[Backtracking Search]], [[Tree Search and Graph Search]]
