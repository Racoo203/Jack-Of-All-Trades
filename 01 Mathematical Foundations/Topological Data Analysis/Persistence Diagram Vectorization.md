---
title: "Persistence Diagram Vectorization"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 6 - Features topologicas para redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 3 slides (landscapes), Sesion 6 slides and notebook; Adams et al. (2017); Bubenik (2015)"
tags: [tda, models-tda, persistent-homology]
---

## Definition
A **vectorization** is a map $\Phi$ from [[Persistence Diagram|persistence diagrams]] to $\mathbb R^m$ for a fixed $m$. Diagrams have a variable number of points and no natural order, but most models need inputs of fixed length. A vectorization fixes the length, and a good one is also stable: diagrams that are close in [[Bottleneck Distance|bottleneck or Wasserstein distance]] map to close vectors.

For a diagram $D=\{(b_i,d_i)\}_{i=1}^n$ write $p_i=d_i-b_i$ for the persistences. Infinite points are dropped or capped first.

## Properties
### Summary statistics
The count $n$, the sum, mean, maximum and standard deviation of the $p_i$, the top-$k$ persistences (zero-padded), and the **persistent entropy**
$$
E(D)=-\sum_{i=1}^n q_i\log q_i,\qquad q_i=\frac{p_i}{\sum_j p_j}.
$$
$E$ is the [[Shannon entropy]] of the normalised lifetimes. It equals $\log n$ when all bars have the same length and tends to $0$ when one bar dominates. Statistics are simple and interpretable but lose the location of the points.

### Betti curves
$\beta_k(t)=\#\{i: b_i\le t<d_i\}$, the number of features alive at scale $t$ (see [[Betti Numbers]]), sampled on a grid $t_1<\cdots<t_G$. This gives a vector of length $G$ per homology dimension.

### Persistence images
Map each point to birth-persistence coordinates $(b_i,p_i)$, place a Gaussian of width $\sigma$ there with weight $w(p_i)$, and sample or integrate the sum on an $r\times r$ grid:
$$
\rho(x,y)=\sum_i w(p_i)\exp\!\Big(-\frac{(x-b_i)^2+(y-p_i)^2}{2\sigma^2}\Big).
$$
The image is flattened to a vector of length $r^2$. A weight with $w(0)=0$, such as $w(p)=p$, makes points near the diagonal (noise) contribute almost nothing. This is what makes the image stable with respect to $W_1$ (Adams et al., 2017).

### Persistence landscapes
Give each point a tent function $\Lambda_i(t)=\max\big(0,\min(t-b_i,\ d_i-t)\big)$. The $k$-th landscape is
$$
\lambda_k(t)=k\text{-th largest value of }\{\Lambda_i(t)\}_i ,
$$
so $\lambda_1\ge\lambda_2\ge\cdots\ge0$. Landscapes are sampled on a grid for each of the first $K$ layers. They live in a vector space of functions, so means, confidence bands and hypothesis tests make sense ("good statistical properties" in the slides).
<!-- ADDED: canonical, not in course sources -->
Each tent is 1-Lipschitz in $t$, and $\lVert\lambda_k(D)-\lambda_k(D')\rVert_\infty\le d_B(D,D')$ (Bubenik, 2015).

### Learned vectorizations
Instead of a fixed recipe, a network can learn the map, as in DeepSets or PersLay. See [[Topological Features for Neural Networks]].

### Hyperparameters and how to set them
| Vectorization | Hyperparameters | Values in the Sesion 6 notebook |
|---|---|---|
| Statistics | $k$ for top-$k$; which dimensions ($H_0$, $H_1$) | $k=3$; both $H_0$ and $H_1$ |
| Betti curve | grid range $[t_{\min},t_{\max}]$ and size $G$ | 15 points on $[0,t_{\max}]$, $t_{\max}$ the largest death |
| Persistence image | resolution $r$, width $\sigma$, weight $w$, grid range | $r=6$, $\sigma=0.08$, $w(p)=p$, range $=1.05\times$ the largest birth and persistence in $H_1$ |
| Landscape | number of layers $K$, sampling resolution, range | not run in the notebook |

<!-- ADDED: canonical, not in course sources -->
Practical rules:
- Choose $\sigma$ on the order of one pixel width of the grid. Much smaller makes the image spiky and unstable, and much larger blurs separate points together.
- Fix grids and ranges once, from training data only. Computing them on the full dataset leaks information into the validation folds, just as in [[Time Series Cross-Validation]]. The notebook computes them on all clouds, which is harmless for that demo but worth avoiding in a real study.
- Tune the remaining choices by cross-validation on the downstream task, like any model hyperparameter, and always compare against a non-topological baseline.

## Examples
$D=\{(0.2,1.0),(0.4,0.6)\}$ in $H_1$, so $p=(0.8,0.2)$.
- Statistics: $n=2$, sum $1.0$, max $0.8$, top-3 $=(0.8,0.2,0)$. With $q=(0.8,0.2)$, the entropy is $E=-(0.8\ln0.8+0.2\ln0.2)\approx0.500$, against $\ln2\approx0.693$ for two equal bars.
- Betti curve: $\beta_1(0.3)=1$, $\beta_1(0.5)=2$, $\beta_1(0.7)=1$.
- Landscape: at $t=0.5$ the tents are $\min(0.3,0.5)=0.3$ and $\min(0.1,0.1)=0.1$, so $\lambda_1(0.5)=0.3$ and $\lambda_2(0.5)=0.1$. At $t=0.6$, $\lambda_1=0.4$ and $\lambda_2=0$.
- Image with $\sigma=0.08$ and $w(p)=p$: the pixel at $(b,p)=(0.2,0.8)$ has value $\approx0.80$. The pixel at $(0.4,0.2)$ has $\approx0.20$. The pixel at $(0.3,0.5)$, between the two points, has only $\approx0.0004$, because $\sigma$ is small compared with the gap.

## See also
[[Persistence Diagram]], [[Bottleneck Distance]], [[Topological Features for Neural Networks]], [[Betti Numbers]], [[Shannon entropy]]
