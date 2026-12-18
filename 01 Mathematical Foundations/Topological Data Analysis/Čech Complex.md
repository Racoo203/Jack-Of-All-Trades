---
title: "Čech Complex"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA2007B"
course_name: "Geometry and Topology for Data Science"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2007B course notes; MA3001B TDA Review, Sesion 3 slides and scanned notes"
tags: [tda]
---
## Definition
Let $(M,d)$ be a metric space and $P\subset M$ a finite subset. Given $r>0$, the **Čech complex** $\check C_r(P)$ is the [[Nerve Complex|nerve]] of the cover $\{B_r(p)\}_{p\in P}$ by open balls of radius $r$ centered at the points of $P$ (see [[Balls and Spheres]]).

## Properties
### Homotopy equivalence in Euclidean space
If $M=\mathbb R^n$ with the Euclidean metric, every ball is convex, hence contractible, and so is every intersection of balls. By the [[Nerve Complex|Nerve Theorem]], $\check C_r(P)$ is homotopy equivalent to the union of balls $\bigcup_{p\in P} B_r(p)$ for every $r$.

### The Čech complex generates a filtration
Since $\check C_r(P)$ depends on the parameter $r$, varying $r$ produces a nested filtration $\check C_{r_1}(P) \subseteq \check C_{r_2}(P) \subseteq \cdots$ for $r_1 \le r_2 \le \cdots$ — the **Čech filtration**, a [[Persistent Set]] of simplicial complexes whose persistent homology is a central object of TDA.

### Open or closed balls (MA3001B)
With open balls, as in the definition above, a set of balls has a common point exactly when the radius of the smallest ball enclosing their centres is **strictly less** than $r$. With closed balls, as in the Sesion 3 notes and in software, the condition is $\le r$. The two conventions give the same intervals in a [[Persistence Diagram]] and differ only at the endpoints: the hole of the unit square below exists for $0.5<r\le\sqrt2/2$ with open balls and for $0.5\le r<\sqrt2/2$ with closed balls.

So the Čech filtration value of a simplex is the radius of the smallest ball enclosing its vertices. For a triangle this is the circumradius when the triangle is acute or right, and half the longest edge when it is obtuse. This is what makes Čech filtrations expensive in high dimension and motivates the [[Vietoris-Rips Complex]] and the [[Alpha Complex]] (see [[Simplicial Filtration]]).

### Course example: square of side 3 (MA3001B)
Sesion 3 grows the balls around the four corners of a square of side $3$. Three components die at $r=1.5$, when adjacent balls touch, and a loop is born. The loop dies at $r=3/\sqrt2\approx2.121$, when all four balls reach the centre. The full computation is in [[Persistent Homology]].

## Examples
Let $X=\{a,b,c,d\}=\{(0,0),(1,0),(0,1),(1,1)\}\subset\mathbb R^2$.

- At $r=0.5$: the balls do not overlap, so $\check C_{0.5}(X) = \{a,b,c,d\}$ — $4$ isolated vertices.
- For $0.5<r\le\sqrt2/2\approx0.707$: the balls of adjacent corners (distance $1$) overlap, but the diagonal pairs (distance $\sqrt2$) do not yet, so $\check C_r(X)=\{a,b,c,d,ab,ac,bd,cd\}$ — the $4$-cycle of sides, enclosing one hole.
- At $r=1$: every pair of balls overlaps, and all four balls contain the centre $(0.5,0.5)$, at distance $\sqrt2/2<1$ from each corner. So $\check C_1(X)$ is already the full $3$-simplex.
<!-- CORRECTED: original said "At r=1: adjacent (unit-distance) balls now overlap and one triple intersection appears, giving C_1(X) = {a,b,c,d,ab,bc,bd,cd,abc} - 4 edges and 1 filled triangle"; changed because at r=1 the diagonal balls (centres sqrt(2) apart) also overlap and all four balls contain the centre, so the full 3-simplex is present. Also bc is a diagonal, not a side. The one-hole stage is 0.5 < r <= sqrt(2)/2. -->
- At $r=2$: all balls mutually overlap, giving the full $3$-simplex $\check C_2(X) = \{a,b,c,d,ab,ac,ad,bc,bd,cd,abc,abd,acd,bcd\}$.

The snapshots at $r=0.5$, at $0.5<r\le\sqrt2/2$ and at $r\ge1$ read, respectively, as $4$ disconnected components, a connected space with one $1$-dimensional hole, and a connected space with no holes — a filtration approximating the underlying square (topologically a disk) with increasing fidelity as $r$ grows.

## See also
[[Nerve Complex]], [[Vietoris-Rips Complex]], [[Alpha Complex]], [[Balls and Spheres]], [[Persistent Set]], [[Simplicial Filtration]], [[Persistent Homology]]
