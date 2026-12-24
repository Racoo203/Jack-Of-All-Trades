---
title: "Niching Methods"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "4. Algoritmos evolutivos avanzados (opcional)"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Multimodal and Multi-objective Optimization (Multimodal Optimisation); Mahfoud, Niching Methods for Genetic Algorithms (1995)"
tags: [bioinspired-algorithms, metaheuristics, evolutionary-algorithms, multimodal-optimization]
---
## Definition
**Multimodal optimisation** looks for several optima of the same objective, not just one: all global optima, or also the good local ones. **Niching methods** change selection or replacement in an evolutionary algorithm so that the population stays spread over several peaks. A **niche** is a region of the search space around a peak, and a **species** is the group of individuals that occupies it.

They need a distance $d(x,y)$, for example the Hamming distance on strings or the Euclidean distance on real vectors.

**Fitness sharing** divides the fitness of an individual by how crowded its surroundings are:
$$
f_{sh}(x)=\frac{f(x)}{\sum_{y\in P}sh(x,y)},\qquad
sh(x,y)=\begin{cases}1-\left(\dfrac{d(x,y)}{\sigma}\right)^{\alpha}&d(x,y)<\sigma\\0&\text{otherwise,}\end{cases}
$$
with sharing radius $\sigma$. The denominator is the **niche count**. It is at least 1, because $x$ counts itself.

## Properties
### Why a plain genetic algorithm loses peaks
Even with two peaks of equal height, random sampling makes the proportions drift until one peak has no individuals left (**genetic drift**). Selection speeds this up when the heights differ. Crossover between two peaks usually lands in the valley between them.

### Methods
| Method | Rule |
|---|---|
| Fitness sharing | fitness divided by the niche count |
| Clearing | in each niche of radius $\sigma$ only the best $\kappa$ keep their fitness, the others get 0 |
| Clustering | $k$-means defines the niches, and sharing is done within each cluster |
| Standard crowding | the child replaces the most similar of $CF$ random individuals |
| Restricted tournament | the same with $w$ random individuals, but only if the child is at least as good |
| Deterministic crowding | the child competes with its most similar parent, the better one stays |
| Probabilistic crowding | the child replaces that parent with probability $\frac{f(\text{child})}{f(\text{child})+f(\text{parent})}$ |

**Generalised crowding** multiplies the fitness of the loser by $\varphi\in[0,1]$: $\varphi=0$ is the deterministic version (except that ties are decided at random) and $\varphi=1$ the probabilistic one.

For the clustering step see [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]].

### Matching parents and children in crowding
With parents $x_1,x_2$ and children $y_1,y_2$, compare $d(x_1,y_1)+d(x_2,y_2)$ with $d(x_1,y_2)+d(x_2,y_1)$ and use the pairing with the smaller sum. Each contest is then between similar individuals, so one peak does not replace another.

### Sharing splits the population in proportion to the heights
Suppose the niches do not overlap and that individuals in the same niche are almost equal. If niche $i$ has height $f_i$ and $n_i$ individuals, each has shared fitness about $f_i/n_i$. Selection stops moving individuals between niches when these values are equal:
$$\frac{f_i}{n_i}=\frac{f_j}{n_j}\ \Rightarrow\ n_i=N\,\frac{f_i}{\sum_jf_j}.$$
If a niche has fewer individuals than this, its members have more shared fitness than the rest and it grows. The equilibrium is therefore stable.

### Costs
Sharing needs $O(N^2)$ distances per generation, and $\sigma$ supposes that the distance between peaks is known. Deterministic crowding needs neither, and it adds no parameters.

## Examples
**TwoMax with 10 bits**, $f(x)=\max\{\text{ones},\text{zeros}\}$, with $\sigma=5$, $\alpha=1$ and Hamming distance. Six individuals:

| Individual | Copies | $f$ | Niche count | $f_{sh}$ |
|---|---|---|---|---|
| 1111111111 | 3 | 10 | $3(1)+0.8=3.8$ | 2.63 |
| 1111111110 | 1 | 9 | $1+3(0.8)=3.4$ | 2.65 |
| 0000000000 | 1 | 10 | $1+0.8=1.8$ | 5.56 |
| 0000000001 | 1 | 9 | $1+0.8=1.8$ | 5.00 |

Both peaks have height 10, but the individuals on the less populated one have about twice the shared fitness. Selection sends copies there and the second peak is not lost.

## See also
[[Genetic Algorithm]], [[Metaheuristic]], [[Deceptive Problem]], [[NSGA-II]], [[Multi-Objective Optimization]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]]
