---
title: "Mean Shift Clustering"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Algoritmos de agrupamiento"
unit: "Clustering"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA3001B module presentation page (clustering topic list); scikit-learn user guide; Comaniciu and Meer (2002)"
tags: [models-tda, cluster-analysis, unsupervised-learning]
---

## Definition
**Mean shift** finds the modes of a kernel density estimate and assigns each point to the mode it climbs to. With data $x_1,\dots,x_n\in\mathbb R^p$, a kernel profile $k$ and bandwidth $h$, the [[Probability Density Function (PDF)|density]] estimate is $\hat f(x)\propto\sum_i k\big(\lVert (x-x_i)/h\rVert^2\big)$. Starting from each point, repeat
$$
x\leftarrow m(x)=\frac{\sum_{i}x_i\,g\!\left(\lVert (x-x_i)/h\rVert^2\right)}{\sum_i g\!\left(\lVert (x-x_i)/h\rVert^2\right)},\qquad g=-k',
$$
until $x$ stops moving. The vector $m(x)-x$ is the **mean shift**. Points that converge to the same mode (within a tolerance) form one cluster. With the flat kernel, $g$ is the indicator of the ball of radius $h$, and $m(x)$ is simply the mean of the data points within distance $h$ of $x$.

## Properties
<!-- ADDED: canonical, not in course sources -->
### It is gradient ascent on the density
Differentiating the kernel density estimate,
$$
\nabla\hat f(x)\propto\sum_i (x_i-x)\,g\!\left(\lVert (x-x_i)/h\rVert^2\right)=\Big[\sum_i g_i\Big]\big(m(x)-x\big),
$$
so the mean shift vector points along the density [[Gradient|gradient]], with a step that adapts automatically: long steps in low-density regions, short steps near a mode. For convex, monotone kernel profiles the sequence of density values increases and converges.

### Properties in practice
- The number of clusters is not fixed; it is determined by the bandwidth $h$. Small $h$ gives many modes, large $h$ merges them.
- Clusters can be non-convex, as their shape follows the basins of attraction of the density.
- Cost is $O(n^2)$ per iteration if every point is moved, which limits it to moderate $n$ (scikit-learn seeds from a grid with `bin_seeding=True` to reduce this).
- A single global bandwidth struggles with clusters of different scales, as does [[DBSCAN]]'s single $\varepsilon$.

## Examples
One-dimensional data $0,0.5,1,1.5,5,5.5,6$, flat kernel with $h=1$, starting at $x=0$: the points within distance 1 are $\{0,0.5,1\}$, mean $0.5$; from $0.5$ the window holds $\{0,0.5,1,1.5\}$, mean $0.75$; it then stays at $0.75$. Starting from any of the first four points ends at $0.75$, and the points $5,5.5,6$ converge to $5.5$. scikit-learn's `MeanShift(bandwidth=1.5)` on the same data plus the point $10$ returns the centres $0.75$, $5.5$ and $10$.

## See also
[[DBSCAN]], [[Gaussian Mixture Model]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Probability Density Function (PDF)]], [[Gradient]]
