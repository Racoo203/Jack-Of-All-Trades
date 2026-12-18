---
title: "Mapper Hyperparameter Ranking"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 5 - Ranking de hiperparametros en Mapper"
unit: "Mapper and Applications"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 5 slides, ranking_hiperparametros_mapper notebook and Actividad Sesion 5 notebook"
tags: [tda, models-tda, mapper, hyperparameter-tuning]
---

## Definition
The [[Mapper Algorithm]] has no single correct output: the graph changes with the lens, the cover and the clusterer. **Mapper hyperparameter ranking** (Sesion 5) compares configurations objectively in four steps.
1. **Grid**: list the values to try for each hyperparameter.
2. **Metrics**: score each resulting graph for coverage, parsimony, homogeneity and stability.
3. **Combine**: normalise the metrics and merge them into a composite score, an average rank, or a Pareto front.
4. **Two rankings**: A ranks the configurations, and B ranks the hyperparameters by how much they move the score.

## Properties
### The hyperparameters
| Stage | Hyperparameters |
|---|---|
| Lens (filter) | which function (coordinate, PCA, PCoA, UMAP, t-SNE, density, eccentricity) and its output dimension; see [[Mapper Filter Functions]] |
| Metric | Euclidean, Bray-Curtis, ... (used by the lens and the clusterer) |
| Cover | number of intervals $n$ and overlap fraction $p$ |
| Clusterer | algorithm ([[DBSCAN]], hierarchical, k-means) and its setting: `eps` and `min_samples`, a distance threshold, or $k$ |

### Cover geometry
With lens range $R=\max f-\min f$, $n$ intervals of equal width $w$ and overlap fraction $p$, consecutive intervals start $w(1-p)$ apart. The last one must end at $\max f$:
$$
w+(n-1)\,w(1-p)=R\quad\Longrightarrow\quad w=\frac{R}{1+(n-1)(1-p)},\qquad \text{step}=w(1-p).
$$
More intervals give finer nodes. More overlap gives more edges.

### Metrics for one graph
For a graph with $V$ nodes, $E$ edges and $C$ connected components, built on $N$ points:
- **Graph Betti numbers.** $\beta_0=C$ and $\beta_1=E-V+C$. A spanning forest has $V-C$ edges, and each further edge closes exactly one new independent cycle, so $\beta_1$ counts the independent cycles.
- **Coverage** (higher is better): the fraction of points in at least one node. It drops when DBSCAN's `eps` is so small that many points become noise.
- **Parsimony** (fewer nodes is better): $V/N$. It penalises graphs almost as large as the data.
- **Homogeneity** (higher is better): how much of the variance of an external variable $z$ the nodes explain,
$$
H=1-\frac{\sum_{v} n_v\operatorname{Var}(z_v)}{\big(\sum_v n_v\big)\operatorname{Var}(z)},
$$
where $n_v$ is the size of node $v$ and $z_v$ the values of $z$ in it. It is a within-group to total variance ratio, as in [[One-Way ANOVA]].
- **Stability** (higher is better): draw $B$ subsamples of 80% of the data, rerun Mapper with the same configuration, record each signature $(\beta_0,\beta_1)$, and report the fraction of runs that match the most frequent signature. When the true structure is unknown, this is the key metric: an attractive but unstable graph is not evidence of real structure.

### Ranking A: configurations
Min-max normalise each metric to $[0,1]$, oriented so that higher is better (parsimony becomes $1-$ normalised $V/N$). Then combine them in one of three ways:
- **Composite score** $s=\sum_m w_m M_m$ with weights that are declared up front (the course uses $0.4$ for stability and $0.2$ for each of the other three).
- **Average rank (Borda)**: average each configuration's rank across the metrics. It does not depend on the metrics' scales or on weights.
- **Pareto front**: keep the configurations that no other configuration beats on every metric at once. It needs no weights but usually keeps many configurations.

### Ranking B: which hyperparameter matters
The main effect of hyperparameter $h$ is the correlation ratio $\eta^2$: the share of the score's variance explained by grouping the configurations by the value of $h$,
$$
\eta^2_h=\frac{\sum_{v} n_v(\bar s_v-\bar s)^2}{\sum_i (s_i-\bar s)^2},
$$
which is the between-group over total sum of squares of a one-way ANOVA. Main effects miss interactions; `n_intervals` and `eps`, for example, act together. To capture those, the notebook uses permutation importance from a random forest fitted to the table of (configuration, score). A regression with cross terms, or Sobol indices when evaluations are cheap, also work.

### Uncertainty of the ranking
A ranking without error bars misleads. Repeat the whole evaluation with several resampling seeds and report each configuration's mean rank $\pm$ standard deviation, or how often it lands in the top 5.

### Good practice (Sesion 5)
1. Declare the weights and check that the ranking survives other weights (sensitivity analysis).
2. Prioritise stability, which is the best guide when the truth is unknown.
3. Coverage and parsimony trade off: a large `eps` covers everything but merges branches.
4. The lens is a hyperparameter too, so include it in the grid.
5. Report uncertainty with several seeds, and use the Pareto front when no weighting is convincing.

Without ground truth there is no single optimum, only configurations that are defensible under declared criteria. The notebook also points to statistical alternatives, confidence regions for Mapper graphs (Carrière, Michel and Oudot, 2018) and Multiscale Mapper (Dey, Mémoli and Wang).

## Examples
**Noisy circle (course notebook).**
- Setup: $N=400$ points on the unit circle with noise $0.05$. The lens is the $x$ coordinate, $z$ is the $y$ coordinate, and the clusterer is DBSCAN with `min_samples` $=5$.
- Grid: $n\in\{5,8,10,15,20\}$, $p\in\{0.2,0.3,0.4,0.5\}$, `eps` $\in\{0.10,0.15,0.20\}$, for $60$ configurations. Stability uses $B=12$ subsamples.
- Cover: with $R\approx2$, $n=8$ and $p=0.3$ give $w=2/5.9\approx0.339$ and step $\approx0.237$.
- Ranking A: the best configuration is $n=8$, $p=0.3$, `eps` $=0.20$. Its graph has $14$ nodes and $14$ edges, so $\beta=(1,1)$, the circle. It has coverage $1$, homogeneity $0.841$, stability $1$ and score $0.890$. $25$ of the $60$ configurations are on the Pareto front. KeplerMapper (`km.Cover(n_cubes=8, perc_overlap=0.3)` with the same DBSCAN) gives the same graph.
- Ranking B: $\eta^2$ is $0.543$ for `eps`, $0.229$ for $n$ and $0.064$ for $p$. Permutation importance keeps the order ($1.26$, $0.68$, $0.31$). Here `eps` decides whether the arcs fragment or merge.

**Sesion 5 activity (microbiome data).**
- Data: $68$ samples described by TF-IDF weights over about $15\,000$ genomes.
- Grid: lens projection (PCA, PCoA, UMAP, t-SNE) $\times$ metric (Euclidean, Bray-Curtis) $\times$ clusterer (DBSCAN, hierarchical, k-means) $\times$ clusterer setting $\times$ cover. That is $448$ configurations, each run $6$ times.
- Score: node purity for two sample labels, adjusted against a permutation baseline ($(\text{obs}-\text{perm})/(1-\text{perm})$), times coverage.
- Ranking B: $\eta^2$ is $0.34$ for the clusterer setting, $0.11$ for the projection, about $0.04$ each for $n$ and $p$, and about $0.02$ each for clusterer and metric. The rest of the variance is interactions and noise.
- Implementation points: PCA equals PCoA on Euclidean distances (see [[Multidimensional Scaling]]), so those two lenses coincide there. K-means with Bray-Curtis runs on PCoA coordinates, because k-means needs Euclidean geometry. DBSCAN and hierarchical thresholds are set as quantiles of the pairwise distances, so they adapt to each metric's scale. UMAP and t-SNE are stochastic, so seeds are repeated.

## See also
[[Mapper Algorithm]], [[Mapper Filter Functions]], [[DBSCAN]], [[One-Way ANOVA]], [[UMAP]], [[t-SNE]], [[Multidimensional Scaling]]
