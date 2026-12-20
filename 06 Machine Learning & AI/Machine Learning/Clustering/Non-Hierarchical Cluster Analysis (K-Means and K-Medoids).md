---
title: "Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA2003B"
course_name: "Multivariate Data Analysis"
course_unit: "Módulo I, Unit 5 - Análisis de Conglomerados"
unit: "Clustering"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2003B Módulo I slides (Análisis de Conglomerados); TC2035 deck 05 Aprendizaje competitivo (algoritmo K-means, función de costo, variantes)"
tags: [multivariate-data-analysis, cluster-analysis, interdependence-analysis]
---
## Definition
**Non-hierarchical ("partitioning") cluster methods** start from the raw data scores (not from a precomputed distance matrix, unlike [[Hierarchical Cluster Analysis]]) and produce groupings that are **not nested**: they are independent partitions directly into $k$ clusters, rather than a hierarchy. They are recommended when the researcher does not need the hierarchical structure itself, only the final grouping of individuals and each group's characteristics — and they require the number of clusters $k$ to be decided in advance (often taken from a prior hierarchical run). Non-hierarchical methods are used only to group individuals, never variables.

## Properties
### The general algorithm ("moving averages" / centroid-based)
Every non-hierarchical algorithm begins from some initial centroid or grouping (which can itself come from a hierarchical method) and iterates: compute the distance from every point to each current centroid/seed, assign each point to its nearest one, recompute centroids from the new assignments, and repeat until no point changes cluster. Different algorithms vary only in *how* the initial partition and the sequencing of updates are chosen:
- **Sequential threshold.** Clusters are formed one at a time; individuals already classified are not reconsidered for a new cluster once assigned.
- **Parallel threshold.** All cluster centroids are updated simultaneously; the process stops once no individual changes cluster.
- **Optimizing partition.** Individuals are reassigned iteratively so as to optimize some overall criterion (rather than simple nearest-centroid assignment).

### K-means
Each individual belongs to whichever of $k$ cluster centroids is closest (in Euclidean distance, by default). Centroids are recomputed as the mean of the points currently assigned to them, and the process repeats to convergence.

### K-means as cost minimisation, and its online form (TC2035)
For a partition $S_1,\dots,S_K$ of $N$ points $\mathbf x_i\in\mathbb R^m$ with centroids $\boldsymbol\mu_j$, k-means minimises the within-cluster sum of squares
$$
J=\sum_{i=1}^{N}\sum_{j=1}^{K}\delta_{ij}\lVert\mathbf x_i-\boldsymbol\mu_j\rVert^2,\qquad \delta_{ij}=\begin{cases}1&\mathbf x_i\in S_j\\0&\text{otherwise,}\end{cases}
$$
which is the trace of the within-cluster scatter matrix.
- **Update step.** For fixed assignments, $\partial J/\partial\boldsymbol\mu_j=-2\sum_i\delta_{ij}(\mathbf x_i-\boldsymbol\mu_j)=\mathbf 0$ gives $\boldsymbol\mu_j=\sum_i\delta_{ij}\mathbf x_i\big/\sum_i\delta_{ij}$, the cluster mean.
- **Assignment step.** For fixed centroids, assigning each point to its nearest centroid minimises $J$ over the $\delta_{ij}$. Ties can be broken at random.

Neither step increases $J$, and there are finitely many partitions, so the algorithm stops after finitely many iterations at a local minimum. It is not necessarily global, so it should be rerun from several initialisations: $K$ random points in the data's range, $K$ random data points, or $K$ mutually distant points (k-means++ randomises this last idea). Rescale the features first so that every coordinate counts comparably. One iteration costs $O(NKm)$. The course deck writes $O(KN)$, treating the dimension $m$ as fixed.

**Online (sequential) variant.** For each point $\mathbf x_j$ in turn, move only the nearest centroid:
$$
\boldsymbol\mu_q\leftarrow\boldsymbol\mu_q+\gamma_j(\mathbf x_j-\boldsymbol\mu_q),
$$
with a learning rate $\gamma_j$ that decreases as $j$ grows. Taking $\gamma=1/n_q$, where $n_q$ is the number of points the centroid has absorbed, makes $\boldsymbol\mu_q$ exactly their running mean. This is winner-take-all [[Competitive Learning]], and its soft-neighbourhood version is the [[Self-Organizing Map]]. Example: with $\boldsymbol\mu_q=(1,1)$, $\mathbf x=(3,5)$ and $\gamma=0.25$, the centroid moves to $(1.5,\ 2)$.

### K-medoids (Partitioning Around Medoids, PAM)
A **medoid** is defined as the object *within* a cluster whose average dissimilarity to all other objects in that same cluster is minimal — i.e. an actual observed data point located most centrally within the group, unlike a k-means centroid (which is an arithmetic average and need not correspond to any real observation). The **Voronoi iteration** method:
1. Select $k$ initial medoids.
2. While the average dissimilarity keeps decreasing: within each cluster, designate as the new medoid the point that minimizes the sum of within-cluster distances; then reassign every point to the cluster of its nearest medoid (using the updated medoids from the previous step).

K-medoids is generally preferred over K-means when the data contains outliers or when a "typical" real observation (rather than an averaged, possibly non-representative point) is wanted as the cluster's representative.

## Examples
A small PAM walk-through: with $k=2$ initial medoids $c_1=(3,4)$ and $c_2=(7,4)$ (using Manhattan/city-block distance rather than Euclidean), the algorithm checks whether reassigning the medoid role to a candidate alternative point improves the total within-cluster dissimilarity; in the worked instance, swapping $c_2$ for a nearby candidate point does not improve the objective, so the original medoids are retained.

## See also
[[Hierarchical Cluster Analysis]], [[Statistical Distance and Mahalanobis Distance]], [[Data Scaling and Standardization]], [[Competitive Learning]], [[Self-Organizing Map]]
