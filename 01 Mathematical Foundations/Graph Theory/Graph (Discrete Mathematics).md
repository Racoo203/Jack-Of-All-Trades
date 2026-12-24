---
title: "Graph (Discrete Mathematics)"
domain: "Mathematical Foundations"
course: "Graph Theory"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Grafos y Caminos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck Sem4_c3 (Grafos); Epp, Discrete Mathematics with Applications (4th ed.)"
tags: [computational-mathematics, graph-theory, graphs]
---
## Definition
A **graph** $G=(V,E)$ is a set $V$ of **vertices** and a set $E$ of **edges**, each joining two vertices.
- **Undirected**: the edge is $\{u,v\}$. **Directed**: it is the pair $(u,v)$, so $E$ is a [[Binary Relation]] on $V$.
- **Loop**: an edge from a vertex to itself. **Parallel** edges join the same two vertices. A **simple** graph has neither.
- The **degree** $\deg(v)$ is the number of edge ends at $v$. A loop counts twice. In a directed graph one separates in-degree and out-degree.
- **Subgraph**: some of the vertices and some of the edges, where every chosen edge keeps its two ends.

| Name | Repeats edges | Repeats vertices | Closed |
|---|---|---|---|
| **Walk** | allowed | allowed | either |
| **Trail** | no | allowed | either |
| **Path** | no | no | no |
| **Circuit** | no | allowed | yes |
| **Cycle** (simple circuit) | no | only first = last | yes |

The names vary between authors. The course calls them, in order, *camino*, *recorrido*, *recorrido simple*, *circuito* and *circuito simple*.

$G$ is **connected** if there is a walk between every two vertices.

This is the combinatorial object. The same graph seen as a space of points and segments is in [[Graph (Topology)]], and how it is stored in a computer in [[Graph Codifying]].

## Properties
### Handshake lemma
$$
\sum_{v\in V}\deg(v)=2\lvert E\rvert .
$$
*Proof.* Each edge has two ends and adds 1 at each one (2 if it is a loop). $\blacksquare$

**Corollary**: the number of vertices with odd degree is even, because otherwise the sum would be odd.

### Families
- **Complete** $K_n$: simple, with all the pairs joined. It has $\binom n2=\frac{n(n-1)}2$ edges, and every vertex has degree $n-1$.
- **Bipartite**: $V=A\cup B$, disjoint, with edges only between $A$ and $B$. The complete one, $K_{m,n}$, has $mn$ edges.
- **Tree**: connected and without cycles. With $n$ vertices it has $n-1$ edges.

### Bipartite means without odd cycles
*Proof.* In a bipartite graph each step changes side, so returning takes an even number of steps. Conversely, if there are no odd cycles, choose $v$ in each component and separate the vertices by the parity of their distance to $v$. An edge between two of the same parity would close an odd walk, and every odd closed walk contains an odd cycle. $\blacksquare$ It is [[Graph Coloring]] with two colours.

### Powers of the adjacency matrix
If $M_{uv}$ is the number of edges from $u$ to $v$, then $(M^k)_{uv}$ is the number of **walks** of length $k$ from $u$ to $v$.
*Proof.* By induction: a walk of length $k+1$ is one of length $k$ to some $w$ and then an edge, so there are $\sum_w(M^k)_{uw}M_{wv}$. $\blacksquare$

In a simple undirected graph, $(M^2)_{vv}=\deg(v)$ and $\operatorname{tr}(M^3)$ is 6 times the number of triangles.

## Examples
**Is there a graph with degrees 1, 1, 2, 3?** The sum is 7, odd, so no. With 1, 1, 3, 3 the sum is 8. It exists with loops or parallel edges, but not simple: each vertex of degree 3 would be joined to all the others, so the first two would have degree at least 2.

**Counting walks.** For the triangle $K_3$,
$$
M=\begin{pmatrix}0&1&1\\1&0&1\\1&1&0\end{pmatrix},\qquad
M^2=\begin{pmatrix}2&1&1\\1&2&1\\1&1&2\end{pmatrix},\qquad \operatorname{tr}(M^3)=6 .
$$
One triangle, as expected.

## See also
[[Graph Codifying]], [[Graph (Topology)]], [[Eulerian and Hamiltonian Paths]], [[Breadth First Search]], [[Depth First Search]], [[Graph Coloring]], [[Binary Relation]]
