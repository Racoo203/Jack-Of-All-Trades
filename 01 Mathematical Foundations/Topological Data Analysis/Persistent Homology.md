---
title: "Persistent Homology"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 3 - Diagramas de persistencia"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 3 slides and scanned notes (square example); Sesion 6 slides and notebook; Zomorodian and Carlsson (2005); Edelsbrunner and Harer, Computational Topology (2010)"
tags: [tda, models-tda, persistent-homology]
---

## Definition
Let $K_0\subseteq K_1\subseteq\cdots\subseteq K_m$ be a [[Simplicial Filtration]] with scale values $t_0\le t_1\le\cdots\le t_m$. Each inclusion $K_i\hookrightarrow K_j$ ($i\le j$) induces a linear map on [[Homology Group|homology]] over $\mathbb Z_2$,
$$
f_k^{i,j}: H_k(K_i)\to H_k(K_j).
$$
The **$k$-th persistent homology group** is its image,
$$
H_k^{i,j}=\operatorname{Im} f_k^{i,j}\;\cong\; \frac{Z_k(K_i)}{B_k(K_j)\cap Z_k(K_i)},
$$
where $Z_k=\ker\partial_k$ and $B_k=\operatorname{Im}\partial_{k+1}$ (see [[Boundary Operator]]). Its dimension $\beta_k^{i,j}$ is the **persistent Betti number**: the number of independent $k$-dimensional features present at $K_i$ that are still present at $K_j$. For $i=j$ it is the ordinary [[Betti Numbers|Betti number]] of $K_i$.

A class $\gamma$ is **born** at $t_i$ if it is in $H_k(K_i)$ but not in the image of $H_k(K_{i-1})$. It **dies** at $t_j$ if it is still independent of older classes in $K_{j-1}$ but in $K_j$ it becomes a boundary or merges with an older class. Its **persistence** is $d-b$. Long-lived features are read as structure, short-lived ones as noise (Sesion 6).

## Properties
### Elder rule
When two classes merge (for $H_0$: two connected components joined by an edge), the younger one, with the larger birth value, dies and the older one survives. This makes the pairing of births with deaths well defined. Ties are broken by a fixed order of the simplices.

### Interval decomposition (barcode)
<!-- ADDED: canonical, not in course sources -->
Over a field, the sequence $H_k(K_0)\to H_k(K_1)\to\cdots\to H_k(K_m)$ (a persistence module) splits uniquely into a direct sum of interval pieces $[b,d)$ (Zomorodian and Carlsson, 2005). This list of intervals is the barcode, and its endpoints plotted as points $(b,d)$ give the [[Persistence Diagram]]. Persistent Betti numbers are counted from it:
$$
\beta_k^{i,j}=\#\{[b,d): b\le t_i,\ d>t_j\}.
$$

### The reduction algorithm
1. Sort the simplices by filtration value, breaking ties by dimension (faces first), and build the $\mathbb Z_2$ boundary matrix $D$ in that order.
2. Let $\operatorname{low}(j)$ be the row index of the lowest $1$ in column $j$. Going left to right, while some earlier column $j'$ has $\operatorname{low}(j')=\operatorname{low}(j)$, add column $j'$ to column $j$ (mod 2).
3. When column $j$ ends non-zero with $\operatorname{low}(j)=i$, simplex $\sigma_i$ created a class and $\sigma_j$ killed it: output the interval $[f(\sigma_i),f(\sigma_j))$ in dimension $\dim\sigma_i$.
4. A simplex that created a class (its own column reduced to zero) and was never paired gives an infinite interval $[f(\sigma_i),\infty)$.

Column additions never change which classes exist, only the basis used to describe them, so the pairs are an invariant of the filtration. The worst case is $O(n^3)$ in the number of simplices. The Sesion 6 notebook implements exactly these steps (`diagramas_persistencia`) on a Delaunay filtration, and `ripser`, `gudhi` and `giotto-tda` use optimised versions.

### $H_0$ persistence is single linkage
<!-- ADDED: canonical, not in course sources -->
In a Rips or Čech filtration every vertex is born at $0$, and an $H_0$ class dies when an edge first joins its component to an older one. Those death values are the merge heights of [[Single Linkage Clustering and Dendrograms|single-linkage clustering]] (halved in the radius convention). The dendrogram and the $H_0$ barcode carry the same information about components.

## Examples
**Four points at the corners of a square of side $3$ (Sesion 3), Čech filtration in the radius convention.**
- $0\le r<1.5$: four components, $\beta_0=4$.
- $r=1.5$: the balls of adjacent corners (distance $3$) touch, and the four side edges enter. Three components die at $1.5$ by the elder rule, and the cycle of sides creates a loop born at $1.5$.
- $r=3/\sqrt2\approx2.121$: the circumradius of each right triangle, which is half the diagonal $3\sqrt2$. All four balls share the centre, the diagonals, triangles and tetrahedron enter together, and the loop dies.

Result: $H_0=\{(0,1.5),(0,1.5),(0,1.5),(0,\infty)\}$ and $H_1=\{(1.5,\,2.121)\}$. The loop's persistence is $0.621$. `ripser` on the same four points returns these values after halving. For this configuration the Rips filtration gives the same intervals, because the diagonals and the triangles enter at the same radius.

## See also
[[Simplicial Filtration]], [[Persistence Diagram]], [[Bottleneck Distance]], [[Persistence Diagram Vectorization]], [[Persistent Set]], [[Homology Group]], [[Betti Numbers]]
