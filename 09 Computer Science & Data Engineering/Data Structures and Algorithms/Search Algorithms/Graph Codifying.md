---
title: "Graph Codifying"
domain: "Computer Science & Data Engineering"
course: "Data Structures and Algorithms"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
unit: "Search Algorithms"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Raúl's notes (MA3001B); Cormen et al., Introduction to Algorithms, 4e, §20.1"
tags: [data-structures-algorithms]
---
## Definition
Given a Graph, we define the adjacent matrix as:
$$
M = [m_{ij}]
$$
such that $$
m_{ij} = \begin{cases}
	1 & \text{if there is an edge connecting vertices i, j} \\
	0 & \text{otherwise} \\	
\end{cases}
$$
Example:
$$
M = \begin{bmatrix}
0 & 1 & 1 & 0 & 0 & 0 \\
1 & 0 & 0 & 1 & 1 & 0 \\
1 & 0 & 0 & 0 & 0 & 1 \\
0 & 1 & 0 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 & 0 & 1 \\
0 & 0 & 1 & 0 & 1 & 0 \\
\end{bmatrix}
$$

We define an adjacent list as the dictionary that assigns each vertex a list that contains all of the axis on which an edge is shared. For the same $M$ adjacent matrix, we have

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

## Properties
### Which one to use
<!-- ADDED: canonical, not in source notes -->
With $n$ vertices and $e$ edges:

| | Adjacency matrix | Adjacency list |
|---|---|---|
| Memory | $n^2$ | $n+2e$ (undirected), $n+e$ (directed) |
| Is there an edge $i,j$? | $O(1)$ | $O(\deg i)$ |
| List the neighbours of $i$ | $O(n)$ | $O(\deg i)$ |
| Visit every edge | $O(n^2)$ | $O(n+e)$ |
| Good for | dense graphs, matrix algebra | sparse graphs, [[Breadth First Search]], [[Depth First Search]] |

In an undirected graph the degrees add up to $2e$, since each edge is counted at both ends. Most real networks are sparse: with a million vertices and 10 neighbours each, the matrix has $10^{12}$ entries and the list about $10^7$.

### Weighted and directed graphs
<!-- ADDED: canonical, not in source notes -->
- **Weighted**: the matrix stores the weight, with $\infty$ where there is no edge, and the list stores pairs (neighbour, weight), as in [[Dijkstra's Algorithm]].
- **Directed**: $m_{ij}=1$ if there is an edge *from* $i$ *to* $j$. The matrix is symmetric when the graph is undirected.

### Powers of the matrix count walks
<!-- ADDED: canonical, not in source notes -->
$(M^k)_{ij}$ is the number of walks of length $k$ from $i$ to $j$. *Proof by induction.* For $k=1$ it is the definition. A walk of length $k+1$ is a walk of length $k$ to some vertex $l$ followed by an edge $l\to j$, so there are $\sum_l(M^k)_{il}m_{lj}=(M^{k+1})_{ij}$. $\blacksquare$ With probabilities instead of ones, this is the $k$-step [[Transition Matrix]].

## Examples
<!-- ADDED: canonical, not in source notes -->
In the graph above, $e=6$, so the list stores 6 vertices and 12 neighbours against 36 entries in the matrix. $(M^2)_{AA}=2$, the degree of $A$: go to $B$ or $C$ and come back. $(M^2)_{AF}=1$: the only walk of length 2 is $A,C,F$.

## See also
[[Graph (Topology)]], [[Transition Matrix]], [[Breadth First Search]], [[Depth First Search]], [[Dijkstra's Algorithm]], [[Dictionary]], [[Shortest Path Problem]], [[Graph (Discrete Mathematics)]], [[Binary Relation]]
