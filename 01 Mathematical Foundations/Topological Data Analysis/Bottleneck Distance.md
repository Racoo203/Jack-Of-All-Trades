---
title: "Bottleneck Distance"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 3 - Diagramas de persistencia"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 3 Tarea 3 (distances between diagrams), Sesion 6 slides (stability theorem); Cohen-Steiner, Edelsbrunner and Harer (2007); Chazal et al. (2009)"
tags: [tda, models-tda, persistent-homology]
---

## Definition
Let $X$ and $Y$ be [[Persistence Diagram|persistence diagrams]], each including the diagonal $\Delta$ with infinite multiplicity. The **bottleneck distance** is
$$
d_B(X,Y)=\inf_{\eta:X\to Y}\ \sup_{x\in X}\ \lVert x-\eta(x)\rVert_\infty ,
$$
where $\eta$ ranges over bijections. Because of the diagonal, a point may be matched to its nearest diagonal point, at cost $(d-b)/2$.

The **$p$-Wasserstein distance** sums the costs instead of taking the worst one:
$$
W_p(X,Y)=\Big(\inf_{\eta:X\to Y}\sum_{x\in X}\lVert x-\eta(x)\rVert_\infty^{\,p}\Big)^{1/p},\qquad 1\le p<\infty ,
$$
and $d_B=W_\infty$. Some libraries use the Euclidean norm instead of $\lVert\cdot\rVert_\infty$ for the point costs.

## Properties
### Essential classes
Points with $d=\infty$ can only be matched to each other, at cost $\lvert b-b'\rvert$. If the two diagrams have different numbers of them, the distance is $\infty$. In practice, each dimension is compared separately and infinite bars are dropped or capped.

### Stability theorem
For tame functions $f,g:\mathbb X\to\mathbb R$ and their sublevel-set filtrations (Cohen-Steiner, Edelsbrunner and Harer, 2007),
$$
d_B\big(\operatorname{Dgm}_k(f),\operatorname{Dgm}_k(g)\big)\le\lVert f-g\rVert_\infty .
$$
**Consequence for point clouds.** For finite $X,Y\subset\mathbb R^n$, the Čech filtration of $X$ (radius convention) has the same diagram as the sublevel sets of the distance function $d_X(z)=\min_{x\in X}\lVert z-x\rVert$, by the nerve theorem (see [[Nerve Complex]]). For any $z$ and any $y\in Y$,
$$
d_X(z)\le\lVert z-y\rVert+d_X(y)\le\lVert z-y\rVert+d_H(X,Y).
$$
Taking the minimum over $y$ gives $d_X(z)\le d_Y(z)+d_H(X,Y)$, and by symmetry $\lVert d_X-d_Y\rVert_\infty\le d_H(X,Y)$, the [[Hausdorff Distance]]. Hence
$$
d_B\big(\operatorname{Dgm}_k(\check C(X)),\operatorname{Dgm}_k(\check C(Y))\big)\le d_H(X,Y).
$$
<!-- ADDED: canonical, not in course sources -->
For Rips filtrations of arbitrary finite metric spaces, indexed by edge length, $d_B\le 2\,d_{GH}(X,Y)$ (Chazal et al., 2009), with the [[Gromov-Hausdorff Distance]]. In the radius convention the factor $2$ disappears.

In words, close datasets have close diagrams, so moving each point a little moves the diagram a little. The slides list this as the reason topological features are robust to noise.

### Bottleneck or Wasserstein
<!-- ADDED: canonical, not in course sources -->
$d_B$ only sees the worst-matched point, so it ignores many small differences. $W_1$ and $W_2$ add up every displacement, including the near-diagonal noise points, and are more sensitive. The choice of distance (and of $p$) is itself a modelling decision. Both are optimal matching problems between the points and their diagonal projections. $W_p$ is solved as an [[Assignment Problem]] (Hungarian algorithm), and $d_B$ by binary search over the threshold with bipartite matching. `persim.bottleneck` and `persim.wasserstein` implement them.

## Examples
$X=\{(0,1)\}$ and $Y=\{(0,1.2),(0.5,0.6)\}$, both in $H_1$.
- Matching A: $(0,1)\leftrightarrow(0,1.2)$ costs $0.2$, and $(0.5,0.6)$ goes to the diagonal at cost $0.1/2=0.05$. Worst cost: $0.2$.
- Matching B: $(0,1)\leftrightarrow(0.5,0.6)$ costs $\max(0.5,0.4)=0.5$, and $(0,1.2)$ goes to the diagonal at cost $0.6$. Worst cost: $0.6$.

So $d_B=0.2$. With $\lVert\cdot\rVert_\infty$ costs, $W_1=0.2+0.05=0.25$. `persim.wasserstein` returns $0.2707$, because it charges the diagonal match by Euclidean distance, $0.1/\sqrt2\approx0.0707$. `persim.bottleneck` returns $0.2$.

## See also
[[Persistence Diagram]], [[Persistent Homology]], [[Hausdorff Distance]], [[Gromov-Hausdorff Distance]], [[Persistence Diagram Vectorization]], [[Assignment Problem]]
