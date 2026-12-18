---
title: "Non-negative Matrix Factorization"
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
source_ref: "MA3001B TDA Review: DimensionReduction notebook; Lee and Seung (1999, 2001)"
tags: [dimensionality-reduction, models-tda]
---

## Definition
Given a non-negative matrix $V\in\mathbb R_{\ge0}^{n\times m}$ (for example samples by features, or documents by terms) and a rank $k$, **non-negative matrix factorization (NMF)** finds
$$
V\approx WH,\qquad W\in\mathbb R_{\ge0}^{n\times k},\ H\in\mathbb R_{\ge0}^{k\times m},
$$
by minimising $\lVert V-WH\rVert_F^2$, or a generalised [[KL-divergence]], subject to $W,H\ge0$. Row $i$ of $W$ holds the reduced coordinates of sample $i$, and the rows of $H$ are the $k$ parts (topics, communities).

## Properties
### Parts-based representation
Every entry of $W$ and $H$ is non-negative, so each sample is an additive mix of parts, with no cancellation. Parts therefore tend to be interpretable: a topic is a group of words, a community is a group of species. [[Singular Value Decomposition|SVD]] and PCA factors mix signs and cancel each other.

### Multiplicative updates (Lee and Seung)
$$
H\leftarrow H\odot\frac{W^\top V}{W^\top WH},\qquad W\leftarrow W\odot\frac{VH^\top}{WHH^\top},
$$
with element-wise products and quotients. Starting from positive matrices the factors stay non-negative, and the Frobenius objective never increases. The problem is convex in $W$ for fixed $H$ and vice versa, but not jointly, so different initialisations (random, NNDSVD) can give different solutions.

### Non-uniqueness and error
$WH=(WS)(S^{-1}H)$ for any positive diagonal or permutation matrix $S$. Factors are therefore only defined up to scaling and reordering, and are usually normalised. At the same rank $k$, NMF's error is never below the truncated-SVD error, which is optimal (Eckart-Young). Some accuracy is traded for interpretability.

### Choosing $k$
Choose $k$ by reconstruction error against $k$ (an elbow), by the stability of the parts across initialisations, or by the downstream task. The course notebook used $50$ components on the TF-IDF microbiome matrix and plotted the first two.

## Examples
$V=\begin{pmatrix}1&2\\2&4\\3&6\end{pmatrix}$, rank $k=1$, starting from $W=(1,1,1)^\top$ and $H=(1,1)$, with initial error $\lVert V-WH\rVert_F^2=40$.
- Update $H$: $W^\top V=(6,12)$ and $W^\top WH=(3,3)$, so $H=(2,4)$.
- Update $W$: $VH^\top=(10,20,30)^\top$ and $WHH^\top=(20,20,20)^\top$, so $W=(0.5,1,1.5)^\top$.

Now $WH=V$ exactly and the error is $0$. The scaling ambiguity shows here: $(1,2,3)^\top(1,2)$ is the same factorization.

```python
from sklearn.decomposition import NMF
W = NMF(n_components=50, init='nndsvd', max_iter=500).fit_transform(V)
```

## See also
[[Singular Value Decomposition]], [[Principal Component Analysis]], [[Multidimensional Scaling]], [[KL-divergence]]
