---
title: "Eulerian and Hamiltonian Paths"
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
In a [[Graph (Discrete Mathematics)]]:
- an **Eulerian circuit** uses each **edge** exactly once and returns to the start; an **Eulerian trail** does it without returning;
- a **Hamiltonian cycle** visits each **vertex** exactly once and returns; a **Hamiltonian path** does it without returning.

They look alike, and are very different: one is decided by looking at the degrees, and for the other no efficient method is known.

## Properties
### Euler's theorem
A connected graph with edges has an Eulerian circuit if and only if every vertex has even degree.

*Necessary.* Each time the circuit goes through a vertex it uses two edge ends, one to enter and one to leave. At the start, the first exit is paired with the last arrival.

*Sufficient.* Suppose all the degrees are even. Walk from a vertex without repeating edges until it is no longer possible. On entering any vertex different from the start, an odd number of its ends has been used, so one is free. Therefore the walk can only stop at the start: it is a circuit $C$. If edges are missing, remove those of $C$. All the degrees are still even, and because $G$ is connected, some remaining edge touches a vertex $w$ of $C$. Build another circuit from $w$ and insert it in $C$. Repeat; the number of edges is finite. $\blacksquare$

That proof is **Hierholzer's algorithm**, and it runs in $O(\lvert E\rvert)$.

### Trail without returning
A connected graph has an Eulerian trail from $u$ to $v\ne u$ if and only if $u$ and $v$ are the only vertices of odd degree. *Proof*: add an edge $uv$ and apply the theorem. $\blacksquare$

| Vertices of odd degree | It has |
|---|---|
| 0 | a circuit |
| 2 | a trail, which starts at one and ends at the other |
| 4 or more | neither |

There cannot be exactly one, by the handshake lemma.

### Hamiltonian
Deciding whether there is a cycle is NP-complete ([[NP-Hardness]]). There are only conditions in one direction:
- **Necessary**: removing $k$ vertices leaves at most $k$ components, because a cycle splits into at most $k$ pieces.
- **Sufficient** (Dirac): a simple graph with $n\ge3$ vertices, all of degree at least $n/2$. It is not necessary: a cycle of 10 vertices has degrees 2.

With weights, looking for the shortest cycle is the [[Traveling Salesman Problem]].

## Examples
**The bridges of Königsberg** (Euler, 1736). Four zones of land joined by seven bridges, with degrees 5, 3, 3, 3. All four are odd, so there is no walk that crosses each bridge once, not even without returning. One more bridge between any two zones leaves two odd vertices, and there would be a trail.

**One without the other.**
- $K_4$ has a Hamiltonian cycle, and no Eulerian circuit (degrees 3).
- Two triangles that share one vertex have degrees 2, 2, 2, 2, 4, so an Eulerian circuit. They have no Hamiltonian cycle: removing the shared vertex leaves 2 components, more than 1.
- $K_5$ has both.

## See also
[[Graph (Discrete Mathematics)]], [[Traveling Salesman Problem]], [[NP-Hardness]], [[Graph Codifying]], [[Depth First Search]]
