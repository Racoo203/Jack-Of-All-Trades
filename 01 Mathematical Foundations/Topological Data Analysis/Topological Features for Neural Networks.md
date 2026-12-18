---
title: "Topological Features for Neural Networks"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 6 - Features topologicas para redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 6 slides and notebook; Hofer et al. (2017); Carriere et al. (2020); Moor et al. (2020); Rieck et al. (2019); Hensel et al. (2021)"
tags: [tda, models-tda, persistent-homology, neural-networks]
---

## Definition
**Topological features for neural networks** means using [[Persistent Homology|persistent homology]] inside a [[Neural Networks|neural network]] pipeline. Sesion 6 lists four strategies:

| Strategy | What enters the network | Typical tool |
|---|---|---|
| 1. Features as input | a fixed vector from [[Persistence Diagram Vectorization]] | any classifier (MLP) |
| 2. Learnable topological layer | the diagram itself, as a set of points | DeepSets, PersLay (PyTorch) |
| 3. Topological loss | a penalty on the diagrams of the outputs or latent codes | topological autoencoders, `torch-topological` |
| 4. Topology of the network | persistent homology of the weight graph | neural persistence |

## Properties
### Why topology helps
- Diagrams do not change under rotations and translations, and after scale normalisation not under scaling either. Smooth deformations change them only a little.
- The [[Bottleneck Distance|stability theorem]] bounds how far noise can move a diagram, so diagrams are robust to noise.
- A few numbers summarise the shape: components, loops and cavities.

Raw coordinates have none of these properties. The order of the points is arbitrary, and a rotation changes every coordinate.

### Strategy 1: diagram, then vector, then classifier
The pipeline is point cloud, then diagram, then feature vector, then MLP. It is the simplest option and the easiest to debug, and it works with any library. Topological features can be concatenated with geometric ones.

### Strategy 2: DeepSets and PersLay
Treat the diagram as a set of points $(b,d-b)$ and learn the vectorization:
$$
f(D)=\rho\Big(\sum_{(b,d)\in D} w(b,d)\,\phi(b,\,d-b)\Big),
$$
where $\phi$ and $\rho$ are small networks and $w$ weights each point. Addition is commutative, so reordering the points of $D$ does not change $f(D)$: the layer is permutation invariant. Diagrams of different sizes are padded to a common length and multiplied by a $0/1$ mask, so padding contributes nothing to the sum.

### Strategy 3: topological losses
$$
\mathcal L=\mathcal L_{\text{task}}+\lambda\,\mathcal L_{\text{top}} .
$$
Examples: force a segmentation output to have a single connected component, or make an autoencoder's latent space keep the diagrams of the input (topological autoencoders, Moor et al., 2020). Each birth or death value equals the filtration value of one simplex, which is a distance between two specific points. The loss is therefore differentiable almost everywhere with respect to the point positions, and gradients flow back to those two points.

### Strategy 4: neural persistence
Compute persistent homology on the graph of the network's weights, filtered by weight magnitude (Rieck et al., 2019). The result measures the network's complexity. The slides note it can drive early stopping without a validation set.

### Good practice (Sesion 6)
1. Normalise the scale, because persistence is measured in the data's units.
2. Choose the filtration for the data: Rips or alpha for point clouds, cubical for images, sublevel for time series (see [[Simplicial Filtration]]).
3. Control cost: Rips grows fast, so use landmarks, Delaunay or alpha complexes, or a radius cap.
4. Always compare with a non-topological baseline. TDA wins when shape is what separates the classes.

## Examples
**Course experiment (Sesion 6 notebook).**
- Data: four classes of planar point clouds: circle, open arc (75% of a circle), figure eight and filled disk. There are 80 clouds per class with 80 points each, Gaussian noise $0.05$, and random rotation and scale. Every cloud is recentred and rescaled.
- Model: the same MLP (hidden layers 64 and 32) for every input, scored with stratified 5-fold cross-validation.
- Results: raw coordinates reach about $0.22$ accuracy, near the $0.25$ of guessing. A geometric baseline (histogram of distances to the centroid) reaches about $0.95$ but confuses circle and arc. Every topological representation (statistics, Betti curves, image plus statistics) reaches $0.997$ to $1.000$.
- Unsupervised: K-means with 4 clusters on the standardised topological statistics recovers the classes exactly, with ARI $=$ NMI $=1.0$ and silhouette $0.548$ (see [[Clustering Evaluation Metrics]]). Compressing with an autoencoder first did not always help.

The circle and the arc differ only by one persistent loop, which is invisible to the radius histogram but obvious in $H_1$.

## See also
[[Persistence Diagram Vectorization]], [[Persistent Homology]], [[Persistence Diagram]], [[Neural Networks]], [[Fully-connected Neural Networks]], [[Loss function]], [[Clustering Evaluation Metrics]]
