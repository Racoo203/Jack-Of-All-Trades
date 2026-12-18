---
title: "Calculus of Variations"
domain: "Optimization & Control"
course: "Optimal Control"
course_code: "MA1002B"
course_name: "Modeling Systems with Differential Equations"
course_unit: "Seminario - Cálculo variacional"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1002B Seminario: Cálculo Variacional (handwritten lecture notes, 20 pp.); canonical (Gelfand & Fomin)"
tags: [calculus-of-variations, optimal-control, optimization]
---
## Definition
The calculus of variations optimizes **functionals**: maps $J:\mathcal G\to\mathbb R$ from a space of functions to the reals. The basic problem is
$$J[y]=\int_a^bF\big(x,\,y(x),\,y'(x)\big)\,dx\ \to\ \text{extremum},\qquad y(a)=A,\ y(b)=B,$$
over continuously differentiable curves. The motivating question of the seminar: among all curves joining two points $a,b$ of a space, which one minimizes the length $J[y]=\int_a^b\sqrt{1+y'^2}\,dx$?

## Properties
### Normed function spaces
Closeness of curves needs a norm ([[Normed Vector Space]]). On $C[a,b]$, $\lVert y\rVert_0=\max_{a\le x\le b}\lvert y(x)\rvert$; on $C^1[a,b]$, $\lVert y\rVert_1=\max\lvert y\rvert+\max\lvert y'\rvert$. A functional is **continuous at** $\hat y$ if for every $\varepsilon>0$ there is $\delta>0$ with $\lvert J[y]-J[\hat y]\rvert<\varepsilon$ whenever $\lVert y-\hat y\rVert<\delta$. Arc length is not continuous in $\lVert\cdot\rVert_0$ (a tiny zig-zag changes length a lot) but is in $\lVert\cdot\rVert_1$, which is why the choice of norm matters.

### Extrema: weak and strong
$\hat y$ is a (relative) minimum if $J[y]\ge J[\hat y]$ for all admissible $y$ near $\hat y$. **Weak** extremum: nearness in $\lVert\cdot\rVert_1$; **strong**: nearness in $\lVert\cdot\rVert_0$. Every strong extremum is weak, not conversely.

### First variation and the necessary condition
For a perturbation $h$ with $h(a)=h(b)=0$, the **first variation** is the linear part of $J[\hat y+h]-J[\hat y]$:
$$\delta J[h]=\frac{d}{d\varepsilon}J[\hat y+\varepsilon h]\Big|_{\varepsilon=0}.$$
As in calculus ($\nabla f=0$ at an interior extremum, cf. the finite-dimensional extremum definition of the seminar), a necessary condition for an extremum is $\delta J[h]=0$ for every admissible $h$. For the basic problem this yields the [[Euler-Lagrange Equation]].

### Constrained problems
The seminar opens with a finite-dimensional warm-up: fence a rectangle against a wall with 100 m of fencing and maximize the area ($2x+y=100$, area $xy$, optimum $x=25$, $y=50$), solved with [[Lagrange Multipliers]]. The variational analogue (**isoperimetric problems**: extremize $J$ subject to $K[y]=\int G\,dx=\ell$) applies Euler–Lagrange to $F+\lambda G$; Dido's problem (maximum area for given perimeter) gives a circle.
<!-- ADDED: canonical, not in source notes -->

### Relation to optimal control
With dynamics $\dot x=u$, an [[Optimal Control]] problem $\int F(t,x,u)\,dt$ is exactly a variational problem; [[Pontryagin's Maximum Principle]] generalizes Euler–Lagrange to arbitrary dynamics and bounded controls.

## Examples
Shortest curve in the plane: $F=\sqrt{1+y'^2}$ gives $\frac{y'}{\sqrt{1+y'^2}}=$ const, so $y'$ is constant and the extremal is the straight line.
Brachistochrone: $J[y]=\int\frac{\sqrt{1+y'^2}}{\sqrt{2gy}}dx$ (time of descent under gravity); its extremal is a cycloid.
<!-- ADDED: canonical, not in source notes -->

## See also
[[Euler-Lagrange Equation]], [[Optimal Control]], [[Pontryagin's Maximum Principle]], [[Lagrange Multipliers]], [[Normed Vector Space]]
