---
title: "Multidimensional Scaling"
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
source_ref: "MA3001B TDA Review: Sesion 4 slides, DimensionReduction notebook, Actividad Sesion 5; Borg and Groenen, Modern Multidimensional Scaling (2005)"
tags: [dimensionality-reduction, models-tda]
---

## Definition
**Multidimensional scaling (MDS)** takes an $n\times n$ matrix of dissimilarities $D=(d_{ij})$ and finds points $y_1,\dots,y_n\in\mathbb R^k$ whose distances $\lVert y_i-y_j\rVert$ reproduce $D$ as closely as possible. Only the dissimilarities are needed, not the original variables.

**Classical (metric) MDS**, also called **principal coordinate analysis (PCoA)**:
1. Square the entries, $D^{(2)}=(d_{ij}^2)$, and double-centre with $J=I-\tfrac1n\mathbf 1\mathbf 1^\top$:
$$
B=-\tfrac12\,J\,D^{(2)}J .
$$
2. Eigendecompose $B=U\Lambda U^\top$ with $\lambda_1\ge\lambda_2\ge\cdots$.
3. Take coordinates $Y=U_k\Lambda_k^{1/2}$ from the $k$ largest positive eigenvalues.

**Non-metric MDS** (Kruskal) keeps only the rank order of the dissimilarities (see below).

## Properties
### Why double centring recovers the points
If $d_{ij}=\lVert x_i-x_j\rVert$ for points with $\sum_i x_i=0$, then
$$
d_{ij}^2=\lVert x_i\rVert^2+\lVert x_j\rVert^2-2x_i^\top x_j .
$$
The first term is constant along each row and the second along each column, so $J$ removes both. The centring of the $x_i$ means $J$ leaves the last term unchanged. Hence $B=XX^\top$, the Gram matrix of the centred points. It is positive semidefinite with rank at most the dimension of the data, and $Y=U_k\Lambda_k^{1/2}$ reproduces $X$ up to a rotation or reflection.

### PCoA equals PCA on Euclidean distances
With $X=U\Sigma V^\top$ (see [[Singular Value Decomposition]]), $B=XX^\top=U\Sigma^2U^\top$, so the PCoA coordinates $U\Sigma$ are exactly the [[Principal Component Analysis|PCA]] scores $XV$. With Euclidean distances, PCA and PCoA give the same map. The difference only appears with other dissimilarities.

### Non-Euclidean dissimilarities
For dissimilarities such as Bray-Curtis (see [[Distance and Similarity Measures in Data Science]]), $B$ can have negative eigenvalues: no Euclidean configuration reproduces $D$ exactly. PCoA keeps the positive ones; `skbio`'s `pcoa` does this. Each axis explains the share $\lambda_j/\sum_{\lambda>0}\lambda$. Large negative eigenvalues signal that the map distorts $D$. Additive corrections (Lingoes, Cailliez) are an alternative.

> [!warning] Course wording
> The DimensionReduction notebook says PCoA eigendecomposes "a distance matrix". The matrix that is eigendecomposed is the double-centred $B$ above. A distance matrix itself has zero diagonal, hence trace $0$, so it always has negative eigenvalues and is never positive definite. `skbio.stats.ordination.pcoa` takes the distance matrix and forms $B$ internally.

### Non-metric MDS
Non-metric MDS looks for $Y$ whose distances have the same order as the $d_{ij}$. It minimises the stress
$$
S=\sqrt{\frac{\sum_{i<j}\big(\hat d_{ij}-\lVert y_i-y_j\rVert\big)^2}{\sum_{i<j}\lVert y_i-y_j\rVert^2}},
$$
where $\hat d_{ij}$ is the monotone (isotonic) regression of the map distances on the dissimilarities. It is fitted iteratively (SMACOF), so it can stop at a local minimum and needs several starts. In scikit-learn: `MDS(n_components=2, dissimilarity='precomputed', metric=False)`.

### When to use it (Sesion 4)
Use PCA for continuous, roughly linear data when interpretability, speed and determinism matter. Use PCoA when the data are not continuous numeric and a specific distance is needed: PCoA tries to keep the map's distances faithful to the dissimilarity matrix, while PCA maximises variance. For curved structure, see [[t-SNE]] and [[UMAP]].

## Examples
Unit square $a=(0,0)$, $b=(1,0)$, $c=(0,1)$, $d=(1,1)$, given only through distances (sides $1$, diagonals $\sqrt2$). Double centring gives
$$
B=\begin{pmatrix}0.5&0&0&-0.5\\0&0.5&-0.5&0\\0&-0.5&0.5&0\\-0.5&0&0&0.5\end{pmatrix},
$$
with eigenvalues $1,1,0,0$. The eigenvectors $(1,0,0,-1)/\sqrt2$ and $(0,1,-1,0)/\sqrt2$, scaled by $\sqrt1$, give coordinates $a=(0.707,0)$, $b=(0,0.707)$, $c=(0,-0.707)$, $d=(-0.707,0)$. That is the same square rotated by $45^\circ$: $\lVert a-b\rVert=1$ and $\lVert a-d\rVert=\sqrt2$.

## See also
[[Principal Component Analysis]], [[Singular Value Decomposition]], [[t-SNE]], [[UMAP]], [[Distance and Similarity Measures in Data Science]], [[Spectral Theorem]]
