---
title: "DBSCAN"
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
source_ref: "MA3001B module presentation page (clustering topic list); scikit-learn user guide; Ester, Kriegel, Sander and Xu (1996)"
tags: [models-tda, cluster-analysis, unsupervised-learning]
---

## Definition
**DBSCAN** (density-based spatial clustering of applications with noise) groups points that lie in dense regions and labels points in sparse regions as noise. It has two parameters, a radius $\varepsilon$ and a count `min_samples` $m$. With $N_\varepsilon(x)=\{y:d(x,y)\le\varepsilon\}$ (including $x$ itself):
- $x$ is a **core point** if $\lvert N_\varepsilon(x)\rvert\ge m$;
- $y$ is **directly density-reachable** from a core point $x$ if $y\in N_\varepsilon(x)$;
- $y$ is **density-reachable** from $x$ if there is a chain of core points $x=p_1,\dots,p_r$ with each $p_{i+1}$ directly reachable from $p_i$ and $y$ directly reachable from $p_r$;
- a **cluster** is a maximal set of points that are density-connected (both reachable from a common core point); **border points** are non-core points inside some core point's neighbourhood; all remaining points are **noise**.

Algorithm: for each unvisited core point, start a new cluster and expand it by breadth-first search through the $\varepsilon$-neighbourhoods of the core points it reaches.

## Properties
### What it does well
- The number of clusters is not fixed in advance (unlike [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)|k-means]]).
- Clusters can have arbitrary shape, since they follow chains of dense points rather than distances to a centre.
- Outliers are explicitly labelled as noise (label $-1$ in scikit-learn).

### Limitations
- A single $\varepsilon$ cannot fit clusters of very different densities (HDBSCAN and OPTICS address this).
- Results depend on the [[Distance and Similarity Measures in Data Science|distance]] and on feature scaling; in high dimensions distances concentrate and density loses meaning.
- Core points and noise are deterministic, but a border point within reach of two clusters is assigned to whichever cluster reaches it first.

### Choosing parameters
A common heuristic: set $m$ to about $2\times$ the number of features, compute each point's distance to its $(m-1)$-th nearest neighbour, sort these distances, and choose $\varepsilon$ at the elbow of the curve.

### Complexity
With a spatial index the neighbourhood queries cost about $O(n\log n)$ in total in low dimensions, and $O(n^2)$ in the worst case.

### Link to single linkage
<!-- ADDED: canonical, not in course sources -->
With $m\le2$ every point with a neighbour is core, and the DBSCAN clusters are the connected components of the $\varepsilon$-neighbourhood graph: exactly the clusters obtained by cutting a [[Single Linkage Clustering and Dendrograms|single-linkage dendrogram]] at height $\varepsilon$.

## Examples
Points on a line $0,0.5,1,1.5,5,5.5,6,10$ with $\varepsilon=0.6$, $m=3$. Neighbourhood sizes are $2,3,3,2,2,3,2,1$, so the core points are $0.5$, $1$ and $5.5$. Cluster A is $\{0,0.5,1,1.5\}$ ($0$ and $1.5$ are border points), cluster B is $\{5,5.5,6\}$, and $10$ is noise. scikit-learn returns the labels $(0,0,0,0,1,1,1,-1)$.

## See also
[[Mean Shift Clustering]], [[Gaussian Mixture Model]], [[Spectral Clustering]], [[Hierarchical Cluster Analysis]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Clustering Evaluation Metrics]]
