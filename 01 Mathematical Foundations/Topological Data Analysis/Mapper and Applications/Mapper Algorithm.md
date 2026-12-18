---
title: "Mapper Algorithm"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA2007B"
course_name: "Geometry and Topology for Data Science"
unit: "Mapper and Applications"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2007B course notes; MA3001B TDA Review, Sesion 4 and Sesion 5 slides and notebooks"
tags: [tda, mapper]
---
## Definition
The **Mapper algorithm** produces a graph-shaped summary of the topological structure of a dataset $X$. Given a **filter function** $f: X \to \mathbb R^d$ (see [[Mapper Filter Functions]]), Mapper proceeds as:

1. Project the data via $f$ into $\mathbb R^d$.
2. Cover the image $f(X)$ with a finite collection $\{U_i\}_{i\le n}$ of overlapping intervals/regions, typically of equal size and uniformly distributed, with a chosen percentage of overlap between neighbors.
3. For each preimage $f^{-1}(U_i)$, run a clustering algorithm to split it into clusters $C_{i,j}$, $j \le m_i$.
4. Build the (undirected) **Mapper graph**: one node per cluster $C_{i,j}$, with an edge between two nodes iff their underlying clusters intersect (share at least one data point).

In the resulting graph, each node represents a subset of the original data, and each edge represents a proximity/connectivity relationship — in theory, the topological properties of the original dataset persist in this compressed representation.

## Properties
### Mapper as an approximate nerve
The cover-then-cluster-then-connect construction is, informally, an instance of building a [[Nerve Complex]] out of a cover of $X$ induced by pulling back a cover of $f(X)$ — the overlap between adjacent regions $U_i$ is what allows two different clusters (from different preimages) to be connected when they share data points, mirroring the nerve's rule of connecting sets with non-empty intersection.

### Sensitivity to filter and cover choice
Different filter functions (see [[Mapper Filter Functions]]) reveal different structure in the same dataset — since Mapper only sees the data through $f$ and the chosen cover/clustering, its output graph is not a canonical topological invariant of $X$ but a summary that depends on these modeling choices. Combining several filters (e.g. density + eccentricity + UMAP) can reveal structure that no single filter shows alone, at the cost of a more complex, harder-to-interpret graph.

### When to use Mapper (MA3001B)
The Sesion 4 slides give three situations:
- the dataset is very large and needs a compressed summary;
- the question is about a property of the data, carried by the lens, rather than only about distances, as in [[Single Linkage Clustering and Dendrograms|single linkage]] or [[Persistence Diagram|persistence diagrams]];
- the lens sends the data to a lower dimension.

### The steps and their hyperparameters (MA3001B)
1. **Lens.** Choose the projection: a coordinate, PCA, PCoA ([[Multidimensional Scaling]]), [[t-SNE]], [[UMAP]], density or eccentricity (see [[Mapper Filter Functions]]).
2. **Cover.** Choose $n$ intervals with overlap fraction $p$. On a lens range $R$ each interval has width $w=R/(1+(n-1)(1-p))$, and consecutive intervals start $w(1-p)$ apart.
3. **Preimages.** Take the points whose lens value falls in each interval.
4. **Clustering.** Cluster each preimage with k-means, a density method ([[DBSCAN]]) or [[Hierarchical Cluster Analysis|hierarchical clustering]].
5. **Output.** Build the nerve of the clusters up to dimension $1$, the Mapper graph.

Every choice in steps 1, 2 and 4, plus the metric, is a hyperparameter, and the graph can change a lot with them. Sesion 5 turns this into a systematic search, covered in [[Mapper Hyperparameter Ranking]]. It scores each graph for coverage, parsimony, homogeneity and stability under resampling, combines the scores, and measures which hyperparameter matters most.

```python
import kmapper as km
from sklearn.cluster import DBSCAN
mapper = km.KeplerMapper()
lens = mapper.fit_transform(X, projection=[0])            # lens: first coordinate
graph = mapper.map(lens, X, cover=km.Cover(n_cubes=8, perc_overlap=0.3),
                   clusterer=DBSCAN(eps=0.2, min_samples=5))
```

## Examples
In a course project applying Mapper to European football statistics with the density and UMAP filters, the resulting graph split into four connected components; the largest ones organized players along axes such as "goals scored" and "passing/ball-touch volume," while a lone isolated node captured a small group of statistically atypical player-seasons. Different filter-pair choices (PCA+density, eccentricity+PCA, density+eccentricity+UMAP) produced visibly different groupings of the same underlying dataset, illustrating the filter-dependence above.

## See also
[[Mapper Filter Functions]], [[Nerve Complex]], [[Takens' Embedding Theorem]], [[Hierarchical Cluster Analysis]], [[Mapper Hyperparameter Ranking]]
