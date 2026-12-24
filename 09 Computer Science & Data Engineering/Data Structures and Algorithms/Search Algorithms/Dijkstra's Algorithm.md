---
title: "Dijkstra's Algorithm"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, §22.3"
tags: [data-structures-algorithms]
---
## Definition
Dijkstra's algorithm finds the shortest paths from one vertex to all the others in a weighted [[Graph (Topology)|graph]] whose weights are **not negative**.

### Algorithm step by step
Input: Weighted Graph $G$, Initial vertex $A$.
Output: Dictionary with the distances from $A$ and dictionary with the precedents.

Step 1: Assign a distance $0$ to the origin $A$ and mark the rest of the vertices with distance $\infty$. Assign the predecessor of all vertices as `NULL`. Add $A$ to the visited list $z$.

```
L = {
	"A": [("B", 6), ("C", 2), ("D", 1)],
	"B": [("A", 6), ("D", 4)],
	"C": [("A", 2), ("D", 8)],
	"D": [("A", 1), ("B", 4), ("C", 8), ("E", 2)],
	"E": [("D", 2)]
}
```
So the distance dictionary and predecessor dictionary look as follows:
```
dist = {
	"A": 0,
	"B": ∞,
	"C": ∞,
	"D": ∞,
	"E": ∞
}
```

```
pred = {
	"A": NULL,
	"B": NULL,
	"C": NULL,
	"D": NULL,
	"E": NULL
}
```
Step 2: For all vertices that haven't been marked as complete, select the one with the smallest distance and mark as complete.

Step 3: Starting from the vertex just marked as complete, calculate the total distance to each neighbor. If this distance is smaller than the one previously calculated, modify the distance and predecessor.

Step 4: Repeat until marking all vertices as complete.
$$\text{marked} = [A]$$
With $v = A$,
```
dist = {
	"A": 0,
	"B": 6,
	"C": 2,
	"D": 1,
	"E": ∞
}
```

```
pred = {
	"A": NULL,
	"B": "A",
	"C": "A",
	"D": "A",
	"E": NULL
}
```
Then we have $$\text{marked} = [A, D]$$Then $v = D$,
```
dist = {
	"A": 0,
	"B": 5,
	"C": 2,
	"D": 1,
	"E": 3
}
```

```
pred = {
	"A": NULL,
	"B": "D",
	"C": "A",
	"D": "A",
	"E": "D"
}
```
<!-- CORRECTED: original had pred B = "A" and pred D = "B"; changed because dist[B] fell from 6 to 5 through D (1 + 4), and D itself was reached from A. -->
Then we have $$\text{marked} = [A, D, C]$$Then $v = C$. We note the total distance can't be smaller than any of the ones we already have, and so one marks all the vertices and the algorithm is done.

The predecessors give the paths. For $B$: $B\leftarrow D\leftarrow A$, with cost $1+4=5$, less than the direct edge of 6.

## Properties
### Correctness
<!-- ADDED: canonical, not in source notes -->
When a vertex is marked as complete, its `dist` is the length of the shortest path to it.

*Proof.* Suppose $u$ is the first vertex marked with `dist[u]` greater than the true distance. Take a shortest path from $A$ to $u$, and let $y$ be the first vertex on it not yet complete, with $x$ the one before. $x$ was marked correctly, and when it was marked the edge $x\to y$ was examined, so `dist[y]` is already the true distance of $y$. Since the weights are not negative, $y$ is no farther than $u$:
$$
\text{dist}[y]=d(A,y)\le d(A,u)<\text{dist}[u].
$$
Then the algorithm would have chosen $y$ before $u$, a contradiction. $\blacksquare$

### Why negative weights fail
<!-- ADDED: canonical, not in source notes -->
Edges $A\to B$ (2), $A\to C$ (3), $C\to B$ ($-2$). The algorithm marks $B$ with 2, but going through $C$ costs $3-2=1$. Whatever is reached through $B$ is then calculated from the wrong value. The proof fails at "no farther". For negative weights use the Bellman-Ford algorithm, $O(VE)$, which examines every edge $V-1$ times.

### Complexity
<!-- ADDED: canonical, not in source notes -->
There are $V$ selections of the minimum and at most one update per edge direction.

| How the minimum is found | Time |
|---|---|
| Reading all the vertices | $O(V^2)$, good for dense graphs |
| [[Binary Heap]] | $O((V+E)\log V)$, good for sparse graphs |

```python
import heapq

def dijkstra(graph, source):
    dist, pred, heap = {source: 0}, {source: None}, [(0, source)]
    done = set()
    while heap:
        d, v = heapq.heappop(heap)
        if v in done: continue            # old entry, already improved
        done.add(v)
        for w, weight in graph[v]:
            if d + weight < dist.get(w, float("inf")):
                dist[w], pred[w] = d + weight, v
                heapq.heappush(heap, (dist[w], w))
    return dist, pred
```
Instead of changing an entry of the heap, the code adds a new one and ignores the old one when it comes out.

### Relation to other searches
<!-- ADDED: canonical, not in source notes -->
- If all the weights are 1 it visits the vertices in the same order of distance as [[Breadth First Search]], which needs only a [[Queue]].
- If only one destination matters, stop when it is marked: this is [[Uniform-Cost Search]]. Adding an estimate of the remaining distance gives [[A-Star Search]].

## Examples
<!-- ADDED: canonical, not in source notes -->
Result for the graph above:

| Vertex | Distance | Path |
|---|---|---|
| A | 0 | A |
| D | 1 | A, D |
| C | 2 | A, C |
| E | 3 | A, D, E |
| B | 5 | A, D, B |

## See also
[[Dynamic programming]], [[Graph (Topology)]], [[Shortest Path Problem]], [[Breadth First Search]], [[Uniform-Cost Search]], [[A-Star Search]], [[Binary Heap]], [[Graph Codifying]], [[IP Routing]]
