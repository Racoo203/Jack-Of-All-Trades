---
title: "Self-Organizing Map"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Aprendizaje competitivo"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 05 Aprendizaje competitivo (mapas autoorganizados, algoritmo SOM, observaciones, ventajas y desventajas, aplicaciones); deck 06 (SOM); notebook som.ipynb (Stackabuse SOM tutorial); Kohonen, Biol. Cybern. 43 (1982)"
tags: [neural-networks-deep-learning, unsupervised-learning, clustering, dimension-reduction]
---
## Definition
A **self-organizing map (SOM)**, or **Kohonen map**, is a neural network trained by unsupervised soft [[Competitive Learning|competitive learning]]. It produces a discrete, low-dimensional (usually 2-D) representation of the input space, called the map. It has a grid of $R\times C$ cells, and cell $(i,j)$ holds a weight vector $\mathbf w_{ij}\in\mathbb R^m$ in the input space. Training preserves topology: cells that are neighbours on the grid end up with similar weights, so similar inputs map to nearby cells.

**Algorithm:**
1. Initialise all weights, randomly or from data samples.
2. At step (epoch) $t$, pick a random training example $\mathbf x$.
3. Find the **best matching unit** (BMU) $c=\arg\min_{(i,j)}\lVert\mathbf x-\mathbf w_{ij}\rVert$.
4. Update every cell according to its grid distance $d_{ij,c}$ to the BMU:
$$
\mathbf w_{ij}\leftarrow\mathbf w_{ij}+\eta(t)\,N\!\big(d_{ij,c},\sigma(t)\big)\,(\mathbf x-\mathbf w_{ij}),\qquad N(d,\sigma)=\exp\!\Big(-\frac{d^2}{2\sigma^2}\Big).
$$
5. Shrink the learning rate and the neighbourhood radius, for example $\eta(t)=\eta_0e^{-t/\lambda}$ and $\sigma(t)=\sigma_0e^{-t/\beta}$.
6. Repeat from step 2 for $N$ iterations.

## Properties
### Two phases
Early on, $\sigma$ is large and $\eta$ high: the whole map unfolds and orders itself globally (the ordering phase). Later, $\sigma$ covers only the BMU's immediate neighbours and $\eta$ is small, so each cell fine-tunes to the local density (the convergence phase). With $\sigma\to0$ the update reduces to hard competitive learning, that is, online k-means with $R\cdot C$ prototypes.

### What the map shows
- Each cell's weight is a prototype. Data points are assigned to their BMU, giving a clustering into up to $RC$ groups.
- The **U-matrix** (the average distance from each cell's weight to its neighbours' weights) shows cluster boundaries as ridges.
- The map is a nonlinear projection of $\mathbb R^m$ onto the grid. Like [[Principal Component Analysis]] it reduces dimension, but it follows curved data manifolds. Unlike PCA it gives no explicit coordinates, only grid positions.

### Practical notes (course list)
- The result depends on the initial weights; different runs find different (equally valid) maps.
- Finding the BMU means computing a distance to every cell, $O(RCm)$ per example, which is expensive for large maps. Euclidean distance is the default, but any metric or similarity can be used.
- Every input needs a value for every feature: missing data must be imputed.
- Features should be scaled first (see [[Data Scaling and Standardization]]), or large-range features dominate the distance.
- Advantages: simple to understand and works well. Disadvantages: computationally costly, and no unique solution.

### Applications
Image segmentation and compression, character and speech recognition, process monitoring and fault detection, robot navigation, document and word maps, financial data exploration, clustering, and approximate solutions to the travelling salesman problem (a 1-D ring SOM).

## Examples
**Colour map (course classic).** Train a $10\times10$ SOM on random RGB vectors in $[0,1]^3$. After training, neighbouring cells hold similar colours, and the grid shows smooth patches of red, green, blue and their mixtures: a 3-D colour cube laid out on a 2-D grid.

**One update.** $\eta_0=0.5$, $\lambda=100$, $\sigma_0=3$, $\beta=50$, at $t=10$: $\eta=0.5e^{-0.1}=0.452$ and $\sigma=3e^{-0.2}=2.456$. A cell 2 grid steps from the BMU gets $N=\exp(-4/(2\cdot2.456^2))=0.718$, so it moves $0.452\cdot0.718=32\%$ of the way towards $\mathbf x$. The BMU itself moves $45\%$.

## See also
[[Competitive Learning]], [[Learning Vector Quantization]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Principal Component Analysis]], [[UMAP]], [[Neural Networks]]
