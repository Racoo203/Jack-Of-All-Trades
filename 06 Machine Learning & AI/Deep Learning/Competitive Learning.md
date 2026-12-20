---
title: "Competitive Learning"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Aprendizaje competitivo"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 05 Aprendizaje competitivo (aprendizaje competitivo, redes competitivas, competencia dura y blanda); Haykin, Neural Networks and Learning Machines (3e) ch. 9"
tags: [neural-networks-deep-learning, unsupervised-learning, clustering]
---
## Definition
**Competitive learning** is a form of unsupervised learning in neural networks in which the output units compete for the right to respond to each input. Each output unit $j$ has a weight (prototype) vector $\mathbf w_j$ in the input space. For an input $\mathbf x$ the **winner** is the closest prototype,
$$
c=\arg\min_j\lVert\mathbf x-\mathbf w_j\rVert
$$
(equivalently the largest $\mathbf w_j^\top\mathbf x$ when all vectors are normalised), and learning moves the winner towards the input:
$$
\mathbf w_c\leftarrow\mathbf w_c+\eta\,(\mathbf x-\mathbf w_c).
$$
Over time each unit specialises in one region of the input space, so the set of prototypes summarises the data's structure. It is well suited to clustering and to vector quantisation, which compresses data by representing each point by its nearest prototype.

**Kinds of competition:**
- **Hard (winner-take-all):** only the winner is active and updated.
- **Soft:** the winner dominates, but its neighbours are also active and updated a little, with less update the further they are from the winner. In networks this is done with lateral connections whose weights depend on distance. It gives a metric on the output layer, so that nearby outputs represent nearby inputs: a topology-preserving map.

## Properties
### Relation to Hebbian learning
Hebb's rule $\Delta\mathbf w=\eta\,y\,\mathbf x$ strengthens weights from co-active inputs, but it grows without bound. Competitive learning is a normalised Hebbian variant: $\Delta\mathbf w_j=\eta\,y_j(\mathbf x-\mathbf w_j)$ with $y_j=1$ for the winner and $0$ otherwise. The $-y_j\mathbf w_j$ term is a forgetting term that keeps $\mathbf w_j$ bounded.

### Online k-means
Winner-take-all with learning rate $\eta_j=1/n_j$, where $n_j$ counts the inputs unit $j$ has won, makes $\mathbf w_j$ the running mean of the points assigned to it. That is exactly the online (MacQueen) version of k-means, with centroids as prototypes (see [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]]). The fixed points of hard competitive learning are the centroids of the Voronoi cells of the prototypes.

### Dead units
A prototype initialised far from the data may never win and never learn. Remedies:
- initialise the prototypes at randomly chosen data points;
- add a "conscience" bias that handicaps frequent winners;
- use soft competition, so losers near the winner still move.

### Family of models
- Grossberg's adaptive resonance theory (continuous-time competitive networks).
- [[Self-Organizing Map]] (Kohonen, 1982): soft competition on a grid.
- [[Learning Vector Quantization]]: a supervised version with labelled prototypes.

## Examples
Prototypes $\mathbf w_1=(0,0)$ and $\mathbf w_2=(5,5)$, $\eta=0.5$. Input $\mathbf x=(1,2)$: distances $\sqrt5$ and $5$, so unit 1 wins and $\mathbf w_1\leftarrow(0,0)+0.5(1,2)=(0.5,\ 1)$. Unit 2 is unchanged under hard competition. Under soft competition it would move by a smaller factor, for example $0.1$, giving $(4.6,\ 4.7)$.

## See also
[[Self-Organizing Map]], [[Learning Vector Quantization]], [[Non-Hierarchical Cluster Analysis (K-Means and K-Medoids)]], [[Neural Networks]], [[Clustering Evaluation Metrics]]
