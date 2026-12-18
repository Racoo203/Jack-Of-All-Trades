---
title: "Betti Numbers"
domain: "Mathematical Foundations"
course: "Algebraic Topology"
course_code: "MA2007B"
course_name: "Geometry and Topology for Data Science"
unit: "Homology"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2007B course notes; MA3001B TDA Review, Sesion 2 slides, scanned notes and exercise list"
tags: [tda, homology]
---
## Definition
Let $K$ be a [[Simplicial Complex]]. The **$n$-th Betti number** of $K$ is the dimension of the $n$-th [[Homology Group]] as a $\mathbb Z_2$-vector space:
$$
\beta_n(K) = \dim H_n(K) = \dim\ker\partial_n - \dim\operatorname{Im}\partial_{n+1}.
$$

## Properties
### Computing via the rank-nullity theorem
Since $\partial_n$ is a linear map with matrix representation (see [[Boundary Operator]]), $\dim\operatorname{Im}\partial_n$ equals the rank of that matrix, and rank-nullity gives $\dim\ker\partial_n = \dim\mathcal C_n(K) - \operatorname{rank}(\partial_n)$. So computing $\beta_n$ reduces to Gauss-Jordan elimination (over $\mathbb Z_2$) on the boundary-operator matrices.

**Worked example.** For $K=\{a,b,c,ab,bc,ca\}$ (triangle outline): $\dim\mathcal C_0=3$, and $\partial_0$ is the zero map (rank $0$), so $\dim\ker\partial_0=3$. The matrix of $\partial_1$ (see [[Boundary Operator]]) has rank $2$ over $\mathbb Z_2$, so $\dim\ker\partial_1 = 3-2=1$ and $\dim\operatorname{Im}\partial_1=2$. There are no $2$-simplices, so $\operatorname{Im}\partial_2=\{0\}$. Hence
$$
\beta_0(K) = \dim\ker\partial_0 - \dim\operatorname{Im}\partial_1 = 3-2=1, \qquad
\beta_1(K) = \dim\ker\partial_1 - \dim\operatorname{Im}\partial_2 = 1-0=1.
$$
(This matches the circle: one connected component, one loop.)

### Interpretation of $\beta_n$
- $\beta_0$: number of connected components (see [[Connectedness]]).
- $\beta_1$: number of independent $1$-dimensional holes ("tunnels").
- $\beta_2$: number of $2$-dimensional voids ("cavities").
- In general, $\beta_n$ counts independent $n$-dimensional holes. $\beta_1$ is also connected to the presence of periodicity in the underlying topological space (relevant to time-series applications via [[Takens' Embedding Theorem]]).

Together, $(\beta_0,\beta_1,\beta_2,\dots)$ and the [[Triangulation and Euler Characteristic|Euler characteristic]] are the two standard combinatorial invariants used to recognize a triangulated space; unlike $\chi$, the individual Betti numbers give dimension-by-dimension information rather than a single alternating sum.

### Ranks for the hollow tetrahedron (MA3001B)
The boundary of a tetrahedron has $4$ vertices, $6$ edges and $4$ triangles. Its edge graph is connected, so $\operatorname{rank}\partial_1=4-1=3$. Over $\mathbb Z_2$ the boundaries of the four triangles add up to $0$, because every edge lies in exactly two triangles, while any three of them are independent, so $\operatorname{rank}\partial_2=3$. Then
$$
\beta_0=4-3=1,\qquad \beta_1=(6-3)-3=0,\qquad \beta_2=(4-3)-0=1 .
$$

### Betti numbers of standard spaces over $\mathbb Z_2$ (MA3001B)
The Sesion 2 exercise list. Each row was checked by computing the ranks of a triangulation in code (see [[Triangulation and Euler Characteristic]]), and each satisfies $\chi=\beta_0-\beta_1+\beta_2$.

| Space | $\beta_0$ | $\beta_1$ | $\beta_2$ | $\chi$ |
|---|---|---|---|---|
| circle $S^1$ | 1 | 1 | 0 | 0 |
| annulus | 1 | 1 | 0 | 0 |
| figure eight | 1 | 2 | 0 | $-1$ |
| cylinder | 1 | 1 | 0 | 0 |
| Möbius band | 1 | 1 | 0 | 0 |
| sphere $S^2$ | 1 | 0 | 1 | 2 |
| torus $T^2$ | 1 | 2 | 1 | 0 |
| Klein bottle | 1 | 2 | 1 | 0 |
| projective plane $\mathbb{RP}^2$ | 1 | 1 | 1 | 1 |

The annulus, cylinder and Möbius band all deformation-retract to a circle (see [[Homotopy and Homotopy Equivalence]]), so they share its Betti numbers.
<!-- ADDED: canonical, not in course sources -->
The last two rows depend on the coefficients. With rational or real coefficients the Klein bottle has $(1,1,0)$ and $\mathbb{RP}^2$ has $(1,0,0)$. The extra $\mathbb Z_2$ classes come from torsion in integer homology, which $\mathbb Z_2$ coefficients detect. $\chi$ is the same either way. All computations in this course use $\mathbb Z_2$, as `ripser` does by default.

Persistent versions of these numbers, which track how $\beta_k$ changes along a filtration, are in [[Persistent Homology]].

## Examples
For the tetrahedron-boundary triangulation of $S^2$ (see [[Triangulation and Euler Characteristic]]): $\beta_0=1$ (connected), $\beta_1=0$ (no independent loops — every loop bounds a disk on the sphere), $\beta_2=1$ (one enclosed void). Consistent with $\chi = \beta_0-\beta_1+\beta_2 = 1-0+1=2$.

## See also
[[Homology Group]], [[Boundary Operator]], [[Triangulation and Euler Characteristic]], [[Connectedness]], [[Basis and Dimension]], [[Persistent Homology]]
