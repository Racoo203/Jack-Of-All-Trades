---
title: "Learning Vector Quantization"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Aprendizaje competitivo"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 05 Aprendizaje competitivo (Learning Vector Quantization, algoritmo de entrenamiento LVQ); notebook LVQ.ipynb with ionosphere.csv (Machine Learning Mastery LVQ tutorial); Kohonen, Self-Organizing Maps (3e) ch. 6"
tags: [neural-networks-deep-learning, classification, competitive-learning]
---
## Definition
**Learning vector quantization (LVQ)** is a supervised prototype classifier built on [[Competitive Learning|competitive learning]]. Its architecture is like a [[Self-Organizing Map]] without the grid topology. There are output neurons $j$ with weight vectors $\mathbf w_j\in\mathbb R^m$, and each neuron is pre-assigned a class $C_j$. Several neurons may share a class. A new input is classified by its nearest prototype:
$$
\hat y(\mathbf x)=C_J,\qquad J=\arg\min_j D(j),\quad D(j)=\lVert\mathbf x-\mathbf w_j\rVert^2 .
$$

**LVQ1 training:**
1. Initialise the weights, for example with the first $m$ training vectors (one per class), or with random training points of each class.
2. Until the stopping condition holds, for each training pair $(\mathbf x,T)$:
   1. Find the winning neuron $J=\arg\min_j D(j)$.
   2. If $T=C_J$, move the prototype towards the input: $\mathbf w_J\leftarrow\mathbf w_J+\alpha(\mathbf x-\mathbf w_J)$.
   3. If $T\ne C_J$, move it away: $\mathbf w_J\leftarrow\mathbf w_J-\alpha(\mathbf x-\mathbf w_J)$.
3. Decrease the learning rate $\alpha$, for example linearly to 0 over the epochs.

Stop after a fixed number of epochs, or when $\alpha$ is small enough.

## Properties
### Geometry
The decision regions are the Voronoi cells of the prototypes, merged by class. With one prototype per class the boundary is piecewise linear, the same rule as a nearest-centroid classifier. More prototypes per class give more flexible boundaries. LVQ is like a compressed [[k-Nearest Neighbors|1-nearest-neighbour]] classifier: a few learned prototypes replace the whole training set, so prediction costs $O(Pm)$ for $P$ prototypes.

### What the updates do
The attract/repel rule pulls each prototype towards the centre of its own class's points that it wins and pushes it away from other classes' points. It therefore moves boundaries towards the Bayes boundary between classes. LVQ1 has no explicit cost function. Generalised LVQ (Sato and Yamada, 1996) derives a similar rule as gradient descent on a smooth margin-based cost, which guarantees convergence.

### Variants
- **LVQ2.1** updates the two nearest prototypes (one correct, one wrong) only when $\mathbf x$ falls in a window around the boundary between them.
- **LVQ3** adds a small update when both are correct, for stability.

### Practical notes
- Scale the features first, because the rule is distance-based (see [[Data Scaling and Standardization]]).
- Results depend on the initialisation and on the learning-rate schedule.
- The prototypes are interpretable: each is a typical example of its class.

## Examples
Prototype $\mathbf w=(1,1)$ of class A, input $\mathbf x=(2,3)$, $\alpha=0.5$, and $\mathbf w$ is the winner. If $T=$ A, then $\mathbf w\leftarrow(1,1)+0.5(1,2)=(1.5,\ 2)$. If $T=$ B, then $\mathbf w\leftarrow(1,1)-0.5(1,2)=(0.5,\ 0)$.

The course notebook trains LVQ on the ionosphere data set (34 radar features, good/bad returns), with several prototypes per class and a decaying $\alpha$, and scores it by k-fold [[Cross-Validation]].

## See also
[[Competitive Learning]], [[Self-Organizing Map]], [[k-Nearest Neighbors]], [[Perceptron]], [[Cross-Validation]]
