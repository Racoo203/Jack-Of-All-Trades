---
title: "Unsupervised Learning"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2034"
course_name: "Modeling Learning with AI"
course_unit: "III. Aprendizaje no supervisado"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2034 deck 05 Aprendizaje No Supervisado; Hastie, Tibshirani and Friedman, ESL (2e) ch. 14"
tags: [modeling-learning-with-ai, machine-learning, unsupervised-learning, clustering]
---

## Definition
**Unsupervised learning** works with a data set $\{x_i\}_{i=1}^n$ that has no output labels. The algorithm looks for intrinsic patterns, hidden structure or relationships in the data, such as groups, a lower-dimensional description, or points that do not fit. Statistically, supervised learning estimates a conditional $p(y\mid x)$, while unsupervised learning studies properties of the joint density $p(x)$ itself.

## Properties
### The five task types
1. **Clustering**: partition the data so that points in the same cluster are more similar to each other than to points in other clusters. See [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Hierarchical Cluster Analysis]], [[DBSCAN]], [[Gaussian Mixture Model]], [[Spectral Clustering]].
2. **Dimension reduction**: represent the data in fewer dimensions while keeping as much relevant information as possible. See [[Principal Component Analysis]], [[Multidimensional Scaling]], [[t-SNE]], [[UMAP]], [[Non-negative Matrix Factorization]].
3. **Association**: find relationships between variables, such as frequent itemsets in shopping baskets ("customers who buy $A$ also buy $B$").
4. **Anomaly (outlier) detection**: flag observations that are unusual. They may be data errors, unusual behaviour or important events. See [[Outlier Detection]].
5. **Generation**: create new samples that resemble the data. See [[Autoencoder]], [[Variational Autoencoder]], [[Generative Adversarial Network]].

### The clustering process
The course's six steps:
1. Select the data.
2. Select the features used to measure similarity, and scale them ([[Data Scaling and Standardization]]).
3. Choose an algorithm that matches the expected cluster shape and the data type.
4. Fix the number of clusters, if the algorithm needs it.
5. Run the algorithm.
6. Interpret and visualise the clusters in the context of the problem.

Similarity is usually measured by a distance: Euclidean by default, and Manhattan, Chebyshev or Hamming where they fit better (see [[Distance and Similarity Measures in Data Science]]).

### Families of clustering methods
| Family | Idea | Examples |
|---|---|---|
| Partitioning | choose $k$ prototypes and assign each point to the nearest | k-means, PAM/CLARA/CLARANS (k-medoids), BFR |
| Density-based | clusters are dense regions separated by sparse ones | DBSCAN, OPTICS, DENCLUE |
| Hierarchical | a nested sequence of partitions, drawn as a dendrogram | AGNES/DIANA, BIRCH, CURE, Chameleon, ROCK |

<!-- ADDED: canonical, not in source notes -->
Model-based clustering ([[Gaussian Mixture Model]]) and graph-based clustering ([[Spectral Clustering]]) are two further families that the course did not list.

### Why clustering is uncertain
Without labels there is no ground truth to check against. The right number of clusters is part of the question, and what a cluster *means* must be read from its members afterwards. Clusterings are therefore judged by internal criteria (cohesion and separation, the silhouette: see [[Clustering Evaluation Metrics]]), by stability, and by whether they are useful for the application. The aim is small intra-cluster distances (cohesion) and large inter-cluster distances (separation).

### Applications from the course
Market segmentation, communities in social networks, content recommendation, grouping gene-expression profiles, image segmentation, fraud and intrusion detection, and grouping delivery points in logistics.

## Examples
A retailer has, for each customer, yearly spend and number of visits, and no labels. Scaling both features and running k-means with $k$ chosen by the elbow and the silhouette might give three segments: frequent low spenders, occasional big spenders, and lapsed customers. The labels are the analyst's reading of the centroids, not an output of the algorithm.

## See also
[[Machine Learning]], [[Supervised Learning]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Hierarchical Cluster Analysis]], [[Clustering Evaluation Metrics]], [[Principal Component Analysis]]
