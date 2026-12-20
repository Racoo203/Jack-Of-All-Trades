---
title: "Neural Networks"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 2 - Redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 decks 01 Introduccion, 02 Redes neuronales (fundamentos), 06 Aprendizaje profundo; Aggarwal, Neural Networks and Deep Learning (2018) ch. 1"
tags: [neural-networks-deep-learning, deep-learning, neural-networks]
---
## Definition
An **artificial neural network** is a parametric function built by composing simple units called **neurons**. A neuron with inputs $x_1,\dots,x_m$, **synaptic weights** $w_1,\dots,w_m$ and a **bias** (threshold) $w_0$ computes
$$
y=f\Big(\sum_{k=1}^{m}w_kx_k+w_0\Big)=f(\mathbf w^\top\mathbf x),\qquad \mathbf x=(x_0,x_1,\dots,x_m),\ x_0=1,
$$
where the **propagation rule** is the linear combination $\mathbf w^\top\mathbf x$ and $f$ is the [[Activation functions|activation function]]. Writing the bias as the weight of a constant input $x_0=1$ (the *homogeneous coordinate*; some texts use $x_0=-1$) gives $m+1$ weights per neuron. A weight $w_k>0$ is called excitatory and $w_k<0$ inhibitory.

A **feedforward network** arranges neurons in layers: an **input layer** (the raw features; it has no weights), one or more **hidden layers**, and an **output layer**. Each layer's outputs are the next layer's inputs, so the network is a composition of functions. A network with many hidden layers is a **deep** network.

| Biological term | Artificial network |
|---|---|
| neuron | unit |
| synapse | connection |
| synaptic strength | weight |
| firing frequency | unit output |

## Properties
### McCulloch-Pitts neuron (1943)
The first mathematical neuron: boolean inputs, each either excitatory or inhibitory, no weights, and a step activation that fires when the count of active excitatory inputs reaches a threshold (any active inhibitory input blocks firing). It can compute AND, OR and NOT, but it cannot learn. Learnable weights came with the [[Perceptron]] (Rosenblatt, 1958).

### Geometry of one neuron
With a step activation, a single neuron outputs 1 on one side of the hyperplane $\mathbf w^\top\mathbf x=0$ and 0 on the other. The weight vector $(w_1,\dots,w_m)$ is normal to that hyperplane. One neuron is therefore a linear classifier. Hidden layers combine several half-planes into non-convex regions, which is how a [[Fully-connected Neural Networks|multilayer perceptron]] separates classes that no single line can.

### How a network learns (course outline)
1. Pose a regression or classification problem.
2. Split the labelled data $\{(\mathbf x_j,t_j)\}$ into training and test sets (see [[Train-Validation-Test Split]]).
3. Propose an architecture: layers, units, activations.
4. Fit the weights $W$ and biases $\mathbf b$ on the training data by minimising a loss ([[Loss Functions (Neural Networks)]]) with [[Stochastic Gradient Descent|gradient descent]], computing gradients by [[Backpropagation]]; validate on held-out data.
5. Use the fitted model for prediction.

### Why deep learning took off
- Hardware: GPUs and TPUs.
- Data: deep models keep improving as data grows, where classical ML plateaus.
- Algorithms: fixes for the [[Vanishing Gradient Problem]] (ReLU activations, better initialisation, RMSprop and [[Adam Optimizer|Adam]], [[Batch Normalization]]).

### Popular architectures (course list)
- [[Fully-connected Neural Networks]] (MLP).
- [[Convolutional Neural Networks]] (CNN).
- [[Recurrent Neural Networks]] and [[Long Short-Term Memory]].
- [[Generative Adversarial Network]].
- [[Self-Organizing Map]].
- [[Autoencoder]].
- **Radial basis function network (RBFN).** One hidden layer whose units output a radial function of the distance to a centre, usually Gaussian $\exp(-\lVert\mathbf x-\mathbf c_j\rVert^2/2s_j^2)$. The output is a linear combination of these local bumps. Like the MLP it is a universal approximator. Centres are often placed by k-means, and the output weights are then a linear least-squares fit.
- **Restricted Boltzmann machine (RBM).** A stochastic energy-based model with a layer of visible units (the data) and a layer of hidden units (feature detectors). Every visible unit connects to every hidden unit, with no connections inside a layer. It learns a probability distribution over its inputs. A forward pass encodes the input into hidden activations, a backward pass reconstructs the input, and training (contrastive divergence) reduces the reconstruction gap. Uses: dimension reduction, collaborative filtering, feature learning.
- **Deep belief network (DBN).** A stack of RBMs trained greedily, one layer at a time. The top two layers form an undirected RBM and the lower layers are directed generative connections. Sampling runs Gibbs steps in the top RBM, then one ancestral pass down to the visible units.

## Examples
**Apples versus oranges (course example).** Two features: $x_1$ = shape, $x_2$ = texture. A single neuron with a step activation looks for weights $(w_0,w_1,w_2)$ such that $w_1x_1+w_2x_2+w_0>0$ for one fruit and $<0$ for the other, which is the equation of the separating line. If the classes overlap, no line works, and either a hidden layer or a softer activation with a probabilistic loss is needed.

## See also
[[Perceptron]], [[Fully-connected Neural Networks]], [[Activation functions]], [[Universal Approximation Theorem]], [[Backpropagation]], [[Convolutional Neural Networks]], [[Autoencoder]]
