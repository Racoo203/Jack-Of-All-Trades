---
title: "t-SNE"
domain: "Probability & Statistics"
course: "Multivariate Statistics"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 4 - Algoritmo Mapper"
unit: "Dimension Reduction"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 4 slides, DimensionReduction notebook; van der Maaten and Hinton (2008)"
tags: [dimensionality-reduction, models-tda]
---

## Definition
**t-distributed stochastic neighbour embedding (t-SNE)** maps points $x_1,\dots,x_n$ to a low-dimensional $y_1,\dots,y_n$ (usually 2-D) so that neighbours stay neighbours.

1. **High-dimensional affinities.** For each $i$,
$$
p_{j\mid i}=\frac{\exp(-\lVert x_i-x_j\rVert^2/2\sigma_i^2)}{\sum_{k\ne i}\exp(-\lVert x_i-x_k\rVert^2/2\sigma_i^2)},
$$
with $\sigma_i$ chosen by bisection so that the **perplexity** $2^{H(P_i)}$ equals a user-set target. Here $H(P_i)$ is the [[Shannon entropy]] of $p_{\cdot\mid i}$ in bits. Symmetrise with $p_{ij}=(p_{j\mid i}+p_{i\mid j})/2n$.
2. **Low-dimensional affinities**, using a Student $t$ kernel with one degree of freedom (see [[Student's t distribution]]):
$$
q_{ij}=\frac{(1+\lVert y_i-y_j\rVert^2)^{-1}}{\sum_{k\ne l}(1+\lVert y_k-y_l\rVert^2)^{-1}} .
$$
3. **Fit** by minimising $C=\mathrm{KL}(P\,\Vert\,Q)=\sum_{i\ne j}p_{ij}\log(p_{ij}/q_{ij})$ (see [[KL-divergence]]) with gradient descent, using
$$
\frac{\partial C}{\partial y_i}=4\sum_j (p_{ij}-q_{ij})(y_i-y_j)\,(1+\lVert y_i-y_j\rVert^2)^{-1}.
$$

## Properties
### What it preserves and what it does not
KL divergence is asymmetric. A pair with large $p_{ij}$ placed far apart (small $q_{ij}$) is penalised heavily, while a far pair placed close costs little. So t-SNE keeps local neighbourhoods (Sesion 4: "good at preserving local structure"), but the distances between clusters, the clusters' sizes and their densities in the map carry little meaning.

### Why a heavy-tailed kernel
In 2-D there is not enough room for all moderately distant points: this is the crowding problem. The $t$ kernel decays polynomially, so moderately distant points can be placed far apart without a large penalty, and clusters separate clearly.

### Hyperparameters
- **Perplexity**: roughly the effective number of neighbours, usually 5 to 50, and it must be smaller than $n$.
- Learning rate, number of iterations and early exaggeration.
- Initialisation: PCA initialisation is more stable than random.
- Metric.

The objective is non-convex and the method is stochastic, so different seeds give different maps; rerun with several seeds before reading structure into one map. scikit-learn's `TSNE` has no `transform` for new points. The exact method costs $O(n^2)$, and Barnes-Hut reduces it to $O(n\log n)$.

## Examples
**Kernel tails.** For two pairs at low-dimensional distance $1$ and $3$, the $t$ kernel ratio is $(1+1)^{-1}/(1+9)^{-1}=5$. A Gaussian kernel would give $e^{-1/2}/e^{-9/2}=e^{4}\approx54.6$. The $t$ kernel lets the far pair sit far away at about a tenth of the relative cost.

**Perplexity as neighbour count.** If point $i$ has exactly $k$ equidistant neighbours and all other points are far, $p_{\cdot\mid i}$ is uniform on $k$ points, $H=\log_2k$, and the perplexity is $k$.

In the course, t-SNE was one of the four projections compared on the 68-sample microbiome data and used as a Mapper lens (see [[Mapper Hyperparameter Ranking]]).

## See also
[[UMAP]], [[Multidimensional Scaling]], [[Principal Component Analysis]], [[KL-divergence]], [[Mapper Filter Functions]]
