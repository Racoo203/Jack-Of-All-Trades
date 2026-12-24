---
title: "Breadth First Search"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); TC2032 deck S04 (Búsqueda sin información); Russell & Norvig, AIMA 4e, §3.4.1"
tags: [data-structures-algorithms]
---
## Definition
**Breadth-first search** (BFS) explores a [[Graph (Topology)|graph]] level by level from a source: first the source, then its neighbours, then the neighbours of those. The pending vertices are kept in a **queue** (first in, first out). For a [[Search Problem]] it is [[Tree Search and Graph Search|graph search]] that always expands the oldest node of the frontier.

### Algorithm step by step
Input: Graph $G$, Initial vertex $A$.
Output: Dictionary with the distances from $A$ and dictionary with the precedents.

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
$$
z = [A]
$$
Step 2: While the row is not empty:
- Remove the first vertex $v$ of the row
- For each neighboring vertex $w$ of $v$ that hasn't been visited yet, 
	- Assign `dist[w] = dist[v] + 1`
	- Assign `pred[w] = v`
	- Add $w$ to the end of the visited list.

Step 3: Once the row is empty, return the dictionaries (distance and predecessors).

With $v = A$:
```
dist = {
	"A": 0,
	"B": 1,
	"C": 1,
	"D": ∞,
	"E": ∞,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "A",
	"D": NULL,
	"E": NULL,
	"F": NULL
}
```
$$
z = [A,B,C]
$$
With $v = B$:
```
dist = {
	"A": 0, # Already visited
	"B": 1,
	"C": 1,
	"D": 2, 
	"E": 2,
	"F": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "A",
	"D": "B",
	"E": "B",
	"F": NULL
}
```
$$
z = [A,B,C,D,E]
$$
With $v = C$:
```
dist = {
	"A": 0, # Already visited
	"B": 1,
	"C": 1,
	"D": 2,
	"E": 2,
	"F": 2
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "A",
	"D": "B",
	"E": "B",
	"F": "C"
}
```

## Properties
### It finds shortest paths in number of edges (TC2032)
<!-- ADDED: proof is canonical, not in source notes -->
`dist[v]` is the smallest number of edges from the source to $v$.

*Proof.* The queue always holds vertices of at most two consecutive levels, in nondecreasing order of `dist`: this is true at the start, and removing a vertex of level $k$ adds only vertices of level $k+1$ at the end. So vertices are removed level by level. By induction on the true distance $k$: a vertex $v$ at true distance $k$ has a neighbour $u$ at distance $k-1$ on a shortest path, and `dist[u]` $=k-1$. When $u$ is removed, $v$ is either unvisited and gets $k$, or it was visited earlier by a vertex of level at most $k-1$ and has `dist[v]` $\le k$. It cannot be less than $k$, because following `pred` back gives a real path of `dist[v]` edges. $\blacksquare$

So BFS is optimal when all edges cost the same. With different costs it is not, and [[Uniform-Cost Search]] or [[Dijkstra's Algorithm]] is needed.

### Completeness (TC2032)
If the branching factor $b$ is finite and there is a goal at depth $d$, BFS reaches it after finitely many expansions.

### Complexity (TC2032)
- On an explicit graph stored as adjacency lists: $O(\lvert V\rvert+\lvert E\rvert)$ time, since each vertex enters the queue once and each list is read once, and $O(\lvert V\rvert)$ memory.
- On an implicit search tree: $1+b+b^2+\dots+b^d=O(b^d)$ nodes in both time and memory.

Memory runs out before time does. With $b=10$, one million nodes per second and 1000 bytes per node:

| Depth | Time | Memory |
|---|---|---|
| 8 | 2 minutes | 103 GB |
| 12 | 13 days | 1 PB |
| 16 | 350 years | 10 EB |

[[Iterative Deepening Search]] gives the same guarantees with memory $O(bd)$.

## Examples
**Paris to Cannes (TC2032)**, map in [[Tree Search and Graph Search]]. The levels are {Paris}, {Bordeaux, Strasbourg}, {San Sebastián, Lyon, Geneva}, {Barcelona, Grenoble, Cannes}. Following the predecessors back from Cannes gives Paris, Strasbourg, Geneva, Cannes: 3 roads, the fewest possible, and 1460 km. The shortest route in kilometres has 4 roads and 1455 km.

## See also
[[Graph (Topology)]], [[Transition Graph]], [[Depth First Search]], [[Uniform-Cost Search]], [[Iterative Deepening Search]], [[Bidirectional Search]], [[Shortest Path Problem]], [[Tree Search and Graph Search]]
