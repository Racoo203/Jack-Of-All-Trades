---
title: "UMAP"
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
source_ref: "MA3001B TDA Review: Sesion 4 slides, DimensionReduction notebook, Actividad Sesion 5; McInnes, Healy and Melville (2018)"
tags: [dimensionality-reduction, models-tda]
---

## Definition
**Uniform Manifold Approximation and Projection (UMAP)** builds a weighted neighbour graph of the data and finds a low-dimensional layout whose own neighbour graph matches it.

1. **k-nearest-neighbour graph** with $k=$ `n_neighbors`. For each point let $\rho_i$ be the distance to its nearest neighbour, and solve for $\sigma_i$ in
$$
\sum_{j\in\text{kNN}(i)}\exp\!\Big(-\frac{d(x_i,x_j)-\rho_i}{\sigma_i}\Big)=\log_2 k .
$$
The directed weights are $w_{j\mid i}=\exp(-(d(x_i,x_j)-\rho_i)/\sigma_i)$, so every point's nearest neighbour gets weight $1$.
2. **Symmetrise** by fuzzy union: $w_{ij}=w_{j\mid i}+w_{i\mid j}-w_{j\mid i}\,w_{i\mid j}$.
3. **Low-dimensional similarity** $v_{ij}=\big(1+a\lVert y_i-y_j\rVert^{2b}\big)^{-1}$, with $a,b$ fitted from `min_dist`.
4. **Fit** by minimising the fuzzy-set cross-entropy
$$
\sum_{i<j}\Big[w_{ij}\log\frac{w_{ij}}{v_{ij}}+(1-w_{ij})\log\frac{1-w_{ij}}{1-v_{ij}}\Big]
$$
with stochastic gradient descent and negative sampling, starting from a spectral embedding.

## Properties
### Local and global structure
The first term pulls graph neighbours together, like t-SNE's KL term. The second term pushes apart pairs with small $w_{ij}$, which t-SNE barely does. That repulsion is why UMAP usually keeps more of the global arrangement (Sesion 4: it "preserves both local and global structure better").

### New points
A fitted UMAP has `transform`: new points can be placed into an existing embedding (Sesion 4). t-SNE in scikit-learn cannot do this.

### Connection with topology
<!-- ADDED: canonical, not in course sources -->
The weights come from a theory of fuzzy simplicial sets: the graph is the 1-skeleton of a weighted [[Simplicial Complex]] built from local metric balls, close in spirit to the [[Čech Complex]] and the [[Nerve Complex]]. This is why the vault's [[Mapper Filter Functions]] note describes UMAP in terms of metric spaces and simplicial complexes.

### Hyperparameters
- `n_neighbors`: small values focus on fine local structure, large values on the global shape.
- `min_dist`: how tightly points may pack in the embedding.
- `n_components`.
- `metric`: any metric works, including Bray-Curtis for count data.
- `random_state`: UMAP is stochastic. Fixing the seed makes a run reproducible but disables parallelism. Compare several seeds before trusting a structure.

## Examples
**Solving for $\sigma_i$.** With $k=3$ and neighbour distances $1,2,3$: $\rho_i=1$, and $\sigma_i$ must satisfy $1+e^{-1/\sigma}+e^{-2/\sigma}=\log_23\approx1.585$. Bisection gives $\sigma_i\approx1.133$, so the weights are $1,\ 0.414,\ 0.171$.

**Fuzzy union.** If $w_{j\mid i}=0.8$ and $w_{i\mid j}=0.5$, then $w_{ij}=0.8+0.5-0.4=0.9$.

**Course notebook.** `umap.UMAP(n_neighbors=5, n_components=3, min_dist=0.12, metric='braycurtis', random_state=42)` on the TF-IDF microbiome matrix (68 samples). `n_neighbors` is small because $n$ is small.

## See also
[[t-SNE]], [[Multidimensional Scaling]], [[Principal Component Analysis]], [[Mapper Filter Functions]], [[Mapper Hyperparameter Ranking]], [[Simplicial Complex]], [[Graph (Topology)]], [[Metric Space]], [[Stochastic Gradient Descent]]
