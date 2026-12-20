---
title: "Vietoris-Rips Complex"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA2007B"
course_name: "Geometry and Topology for Data Science"
level: BSc
status: drafted
confidence: 0
tags: [tda]
---
## Definition
Let $(P,d)$ be a finite [[Metric Space]] and $r>0$. The **Vietoris-Rips complex** (or **Rips complex**) $VR_r(P)$ is the abstract [[Simplicial Complex]] where a simplex $\sigma \in VR_r(P)$ is included iff
$$
d(p,q) \le 2r \qquad \text{for every pair of vertices } p,q \in \sigma.
$$

## Properties
### Determined entirely by its $1$-skeleton
Unlike the general [[Nerve Complex]] construction, $VR_r(P)$ is completely determined by its $0$-skeleton (the vertex set) and $1$-skeleton (which pairs are within $2r$ of each other): a higher-dimensional simplex is added automatically whenever *all* of its vertex pairs already satisfy the distance condition ("complete the clique"). This is a key practical advantage over the [[Čech Complex]], since only pairwise distances need to be checked.

### Agreement with the Čech complex
If, for every $r>0$ and every $p,q\in M$ with $d(p,q)\le 2r$, the balls $B_r(p)$ and $B_r(q)$ are guaranteed to intersect (a condition satisfied by Euclidean space), then the $1$-skeletons of the Čech and Vietoris-Rips complexes at that radius coincide. However, their higher-dimensional simplices can differ, since Vietoris-Rips only checks pairwise conditions while Čech checks genuine multi-way ball intersections.

### Combinatorial cost
For $n$ points in $\mathbb R^d$, the Rips complex can have $O(n^d)$ $d$-simplices, so in practice the complexes used in TDA pipelines are usually truncated at a fixed maximum dimension.

## Examples
For $X=\{a,b,c,d\}=\{(0,0),(1,0),(0,1),(1,1)\}\subset\mathbb R^2$ with $r=1$ (so the pairwise-distance threshold is $2r=2$): all six pairs, including the two diagonals $a$–$d$ and $b$–$c$ at distance $\sqrt2\approx1.41$, satisfy $d(p,q)\le2$, giving the full $3$-simplex $VR_1(X) = \{a,b,c,d,ab,ac,ad,bc,bd,cd,abc,abd,acd,bcd\}$.

Comparison with the [[Čech Complex]] (open balls) on the same points:
- At $r=0.1$ both complexes are the four isolated vertices.
- At $r=0.5$ the Rips threshold is $2r=1$, so the four sides $ab,ac,bd,cd$ enter and $VR_{0.5}(X)$ is the $4$-cycle. The open balls only touch, so the Čech complex still has no edges.
- For $0.5<r<\sqrt2/2$ both are the $4$-cycle, and for $r>\sqrt2/2$ both are the full $3$-simplex.
- At $r=\sqrt2/2$ exactly, Rips already contains the diagonals and is the full simplex, while the open-ball Čech complex is still the $4$-cycle.

So the two differ only at the endpoints $r=0.5$ and $r=\sqrt2/2$, which is the open-versus-closed convention: with closed balls the Čech complex would match Rips on this point set at every $r$.
<!-- CORRECTED: original said "all pairs except the two diagonal pairs (... so actually all six pairs qualify)" and that at r=0.1 and r=0.5 the Rips and Čech complexes coincide; changed because the diagonal wording contradicted itself, and at r=0.5 Rips (d <= 2r) contains the four sides while the open-ball Čech complex has none. -->

## See also
[[Nerve Complex]], [[Čech Complex]], [[Alpha Complex]], [[Metric Space]]
