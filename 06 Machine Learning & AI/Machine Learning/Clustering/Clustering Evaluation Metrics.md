---
title: "Clustering Evaluation Metrics"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 6 - Features topologicas para redes neuronales"
unit: "Clustering"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 6 notebook (ARI, NMI, silhouette), Actividad Sesion 5 (adjusted purity); Hubert and Arabie (1985); Rousseeuw (1987); scikit-learn user guide"
tags: [models-tda, cluster-analysis, unsupervised-learning]
---

## Definition
**Clustering evaluation metrics** score a partition of the data. There are two kinds:
- **External** metrics compare the partition with reference labels: Rand index, adjusted Rand index (ARI), normalised mutual information (NMI), purity.
- **Internal** metrics use only the data and the partition: silhouette, Davies-Bouldin, Calinski-Harabasz.

## Properties
### Adjusted Rand index
Let $n_{ij}$ be the number of points in true class $i$ and cluster $j$, with row sums $a_i$, column sums $b_j$ and total $n$. The Rand index counts the pairs of points on which the two partitions agree (together in both, or apart in both). ARI corrects it for chance:
$$
\mathrm{ARI}=\frac{\sum_{ij}\binom{n_{ij}}2-E}{\tfrac12\big[\sum_i\binom{a_i}2+\sum_j\binom{b_j}2\big]-E},\qquad E=\frac{\sum_i\binom{a_i}2\sum_j\binom{b_j}2}{\binom n2}.
$$
ARI is $1$ for identical partitions up to relabelling and $0$ in expectation for random labels, and it can be negative. Sesion 6 describes it as the agreement of the clustering with the known partition.

### Normalised mutual information
$$
\mathrm{NMI}(U,V)=\frac{I(U;V)}{\tfrac12\big(H(U)+H(V)\big)},
$$
using the [[Shannon entropy]] $H$ and the mutual information $I$. scikit-learn uses the arithmetic mean by default. NMI lies in $[0,1]$ but is not corrected for chance: it rises with the number of clusters. The adjusted version (AMI) fixes this.

### Purity
Each cluster votes for its majority class, and purity is the fraction of points matching their cluster's vote. It is trivially $1$ with one cluster per point. The Sesion 5 activity therefore adjusted it against a permutation baseline, $(\text{obs}-\text{perm})/(1-\text{perm})$ (see [[Mapper Hyperparameter Ranking]]).

### Silhouette
For point $i$, let $a(i)$ be the mean distance to its own cluster and $b(i)$ the smallest mean distance to another cluster. Then
$$
s(i)=\frac{b(i)-a(i)}{\max\{a(i),b(i)\}}\in[-1,1],
$$
and the score is the mean of the $s(i)$. Values near $1$ mean tight, well-separated clusters. Values near $0$ mean points on a boundary, and negative values mean points probably in the wrong cluster. It needs no labels, but it favours compact, convex clusters and penalises the elongated shapes that [[DBSCAN]] or [[Spectral Clustering]] find.

### Other internal indices
<!-- ADDED: canonical, not in course sources -->
- **Davies-Bouldin** (lower is better): the average, over clusters, of the worst ratio of within-cluster scatter to between-centroid distance.
- **Calinski-Harabasz** (higher is better): the between-cluster to within-cluster dispersion ratio, scaled by degrees of freedom, as in an ANOVA $F$.

The Sesion 6 notebook mentions both for comparing representations.

### How to use them
External metrics validate a method on data with known structure, as in the Sesion 6 experiment. Internal metrics choose $k$ or compare feature spaces when no labels exist. A good representation should do well on both.

## Examples
Truth $(0,0,0,1,1,1)$ against clusters $(0,0,1,1,2,2)$.
- Contingency: class 0 splits $2+1$ over clusters 0 and 1, and class 1 splits $1+2$ over clusters 1 and 2.
- $\sum\binom{n_{ij}}2=1+1=2$, $\sum\binom{a_i}2=3+3=6$, $\sum\binom{b_j}2=1+1+1=3$ and $\binom62=15$.
- So $E=18/15=1.2$ and $\mathrm{ARI}=(2-1.2)/(4.5-1.2)\approx0.242$.
- $H(U)=\ln2$, $H(V)=\ln3$ and $I\approx0.462$, so $\mathrm{NMI}\approx0.516$.
- Relabelling the truth as $(1,1,1,0,0,0)$ still gives ARI $=1$ against itself.

Silhouette of the 1-D points $0,1,5,6$ with clusters $\{0,1\}$ and $\{5,6\}$:
- Point $0$: $a=1$ and $b=5.5$, so $s=0.818$. Point $1$: $a=1$ and $b=4.5$, so $s=0.778$.
- By symmetry the mean is $0.798$.

Sesion 6: K-means on topological features gave ARI $=$ NMI $=1$ with silhouette $0.548$, so the clusters were exactly the true shapes yet not tightly separated in feature space (see [[Topological Features for Neural Networks]]).

## See also
[[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[DBSCAN]], [[Gaussian Mixture Model]], [[Spectral Clustering]], [[Hierarchical Cluster Analysis]], [[Shannon entropy]]
