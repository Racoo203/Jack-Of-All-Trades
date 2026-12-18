---
title: "Simplicial Filtration"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 3 - Diagramas de persistencia"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 3 slides and scanned notes; Sesion 6 slides and notebook; Edelsbrunner and Harer, Computational Topology (2010), ch. VII"
tags: [tda, models-tda, persistent-homology]
---

## Definition
A **filtration** of a finite [[Simplicial Complex]] $K$ is a nested sequence of subcomplexes
$$
\emptyset \subseteq K_0 \subseteq K_1 \subseteq \cdots \subseteq K_m = K .
$$
It is usually produced by a **filtration function** $f:K\to\mathbb R$ that is monotone on faces,
$$
\tau \subseteq \sigma \implies f(\tau)\le f(\sigma),
$$
by setting $K_t=\{\sigma\in K: f(\sigma)\le t\}$. The parameter $t$ is the scale (a radius $r$ for point clouds). As $t$ grows, simplices are added and never removed.

Notation: this is the simplicial filtration of TDA, unrelated to the $\sigma$-algebra [[Filtration]] of martingale theory.

## Properties
### Every sublevel set of a monotone function is a subcomplex
Let $\sigma\in K_t$ and let $\tau$ be a face of $\sigma$. Monotonicity gives $f(\tau)\le f(\sigma)\le t$, so $\tau\in K_t$. Hence $K_t$ is closed under faces, i.e. a subcomplex. If $s\le t$ then $f(\sigma)\le s$ implies $f(\sigma)\le t$, so $K_s\subseteq K_t$. A monotone $f$ therefore always yields a filtration, and only finitely many distinct $K_t$ occur because $K$ is finite.

### Standard filtrations
For a point cloud $P$ with metric $d$, in the course's radius convention:

| Filtration | Value of a simplex $\sigma$ | Use |
|---|---|---|
| [[Čech Complex]] | smallest $r$ at which the balls $B_r(p)$, $p\in\sigma$, share a point (radius of the smallest enclosing ball) | exact union-of-balls topology; expensive |
| [[Vietoris-Rips Complex]] | $\tfrac12\max_{p,q\in\sigma} d(p,q)$ | point clouds; needs only pairwise distances |
| [[Alpha Complex]] | Čech value restricted to Delaunay simplices | low-dimensional Euclidean clouds |
| Lower-star (sublevel) | $\max_{v\in\sigma} g(v)$ for a function $g$ on the vertices | time series, functions on graphs or meshes |
| Cubical | grey value of a pixel or voxel cell | images |

The Sesion 6 notebook uses a simplified version: it keeps only the Delaunay triangulation of a planar cloud, gives vertices value $0$, edges half their length and triangles the largest value of their edges. That is the Rips value restricted to Delaunay simplices. It is cheap, but it fills loops earlier than Rips would, so the loops of a figure eight show lower persistence there.

### Radius versus diameter convention
The course and the vault's [[Vietoris-Rips Complex]] note use $d(p,q)\le 2r$. Software such as `ripser` indexes the Rips filtration by edge length $\varepsilon=2r$. Every birth and death value then doubles, so convert before comparing a hand computation with code output.

### Choosing the filtration and its scale (hyperparameters)
Persistence exists so that no single radius has to be chosen: the whole range of $r$ is scanned and features are judged by how long they survive. The choices that remain are these.
1. **Type of filtration**, matched to the data: Rips or alpha for point clouds, cubical for images, sublevel for time series and functions on graphs.
2. **Metric** on the data (Euclidean, Bray-Curtis, cosine; see [[Distance and Similarity Measures in Data Science]]). The filtration inherits all of its geometry from it.
3. **Scale normalisation.** Birth and death values are in the units of the data, so centre and rescale clouds before comparing them. The Sesion 6 notebook rescales every cloud to root-mean-square radius $1$.
4. **Truncation**: a maximum radius (`thresh` in `ripser`) and a maximum homology dimension (`maxdim`). Rips has $O(n^{k+1})$ simplices up to dimension $k$, so both are cost controls. Features that would die beyond the cutoff appear as infinite bars.
5. **Subsampling**: landmarks (greedy farthest-point sampling, `n_perm` in `ripser`) or a Delaunay or alpha complex when $n$ is large.

## Examples
Unit square $P=\{(0,0),(1,0),(0,1),(1,1)\}$, Rips values in the radius convention: vertices $0$; the four sides $0.5$; the two diagonals $\sqrt2/2\approx0.707$; all four triangles and the tetrahedron $0.707$. The filtration has three distinct stages:
- $K_0$ ($0\le t<0.5$): four isolated vertices.
- $K_{0.5}$ ($0.5\le t<0.707$): the 4-cycle of sides, one loop.
- $K_{0.707}$ ($t\ge0.707$): the full 3-simplex, contractible.

```python
import numpy as np, ripser
P = np.array([[0,0],[1,0],[0,1],[1,1]], float)
dgms = ripser.ripser(P, maxdim=1)['dgms']   # edge-length convention
print([d / 2 for d in dgms])                # radius convention
# H0: (0,0.5) x3 and (0,inf); H1: (0.5, 0.707)
```

## See also
[[Persistent Homology]], [[Persistence Diagram]], [[Čech Complex]], [[Vietoris-Rips Complex]], [[Alpha Complex]], [[Persistent Set]], [[Takens' Embedding Theorem]]
