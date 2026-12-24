---
title: "Spectral Clustering"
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
source_ref: "MA3001B module presentation page (clustering topic list); scikit-learn user guide; von Luxburg, A Tutorial on Spectral Clustering (2007)"
tags: [models-tda, cluster-analysis, unsupervised-learning]
---

## Definition
**Spectral clustering** clusters the points of a similarity graph using eigenvectors of its Laplacian. Given $n$ points:
1. Build a symmetric similarity matrix $W$ (e.g. Gaussian $w_{ij}=\exp(-\lVert x_i-x_j\rVert^2/2\sigma^2)$, or a $k$-nearest-neighbour graph). Let $D=\operatorname{diag}(d_i)$ with degrees $d_i=\sum_jw_{ij}$.
2. Form the graph Laplacian $L=D-W$ (or the normalised $L_{\text{sym}}=I-D^{-1/2}WD^{-1/2}$).
3. Compute the eigenvectors $u_1,\dots,u_K$ of the $K$ smallest [[Eigenvalues and Eigenvectors|eigenvalues]] and stack them as columns of $U\in\mathbb R^{n\times K}$ (for $L_{\text{sym}}$, normalise the rows of $U$ to unit length).
4. Run [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)|k-means]] on the rows of $U$; point $i$ gets the cluster of row $i$.

## Properties
<!-- ADDED: canonical, not in course sources -->
### The quadratic form
For any $f\in\mathbb R^n$,
$$
f^\top Lf=\frac12\sum_{i,j}w_{ij}(f_i-f_j)^2\ \ge 0 .
$$
Proof: $f^\top Df=\sum_id_if_i^2=\frac12\sum_{i,j}w_{ij}(f_i^2+f_j^2)$ and $f^\top Wf=\sum_{i,j}w_{ij}f_if_j$; subtracting gives the sum of squares. So $L$ is symmetric positive semidefinite, its eigenvalues are real and non-negative ([[Spectral Theorem]]), and the constant vector $\mathbf 1$ has eigenvalue 0.

<!-- ADDED: canonical, not in course sources -->
### Zero eigenvalues count connected components
$f^\top Lf=0$ forces $f_i=f_j$ whenever $w_{ij}>0$, so $f$ is constant on each connected component. Hence the multiplicity of eigenvalue 0 equals the number of connected components, and the eigenspace is spanned by their indicator vectors. If the graph has $K$ well-separated groups, the first $K$ eigenvectors are close to these indicators, and k-means on the rows of $U$ recovers the groups.

### Relaxed graph cut
Minimising the ratio cut or normalised cut of a partition is [[NP-Hardness|NP-hard]] (see [[Graph Partitioning]]). Allowing the indicator vectors to take real values turns the problem into minimising $f^\top Lf$ subject to orthogonality constraints, whose solution is the bottom eigenvectors. Spectral clustering is this relaxation followed by rounding with k-means.

### In practice
It finds non-convex clusters (concentric rings, interleaved moons) that defeat k-means. Results depend on the graph construction ($\sigma$ or $k$). An eigendecomposition costs $O(n^3)$, or less with sparse graphs and iterative eigensolvers. $K$ can be read from the eigengap, a large jump after the $K$-th smallest eigenvalue.

## Examples
Two disjoint triangles on vertices $\{1,2,3\}$ and $\{4,5,6\}$ with unit weights: the Laplacian has eigenvalues $0,0,3,3,3,3$; two zero eigenvalues mean two components. Adding one edge between vertices 3 and 4 gives eigenvalues $0,0.438,3,3,3,4.562$. The second eigenvector (the Fiedler vector) is $(-0.465,-0.465,-0.261,0.261,0.465,0.465)$, and its sign splits the graph back into the two triangles.

## See also
[[Eigenvalues and Eigenvectors]], [[Spectral Theorem]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[DBSCAN]], [[Graph (Topology)]]
