---
title: "Fully-connected Neural Networks"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 4 - Evaluacion de modelos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M4 slides (Deep learning y redes neuronales: neurona, MLPs, hiperparametros importantes, ventajas y desventajas, early stopping); notebook NNs (MLPClassifier, RandomizedSearchCV); Goodfellow, Bengio and Courville, Deep Learning (2016) ch. 6; TC2035 deck 02 Redes neuronales (conteo de parámetros, ejercicio 7-64-32-8-5, salida de Keras)"
tags: [data-science-analysis, neural-networks, deep-learning]
---

## Definition
A **fully-connected (feed-forward) neural network**, or **multi-layer perceptron (MLP)**, maps an input $\mathbf x\in\mathbb R^{d}$ through $L$ layers in which every unit is connected to every unit of the previous layer:
$$
\mathbf h^{(0)}=\mathbf x,\qquad
\mathbf z^{(\ell)}=W^{(\ell)}\mathbf h^{(\ell-1)}+\mathbf b^{(\ell)},\qquad
\mathbf h^{(\ell)}=g\big(\mathbf z^{(\ell)}\big),\quad \ell=1,\dots,L,
$$
where $W^{(\ell)}$ and $\mathbf b^{(\ell)}$ are the weights and biases and $g$ is a nonlinear [[Activation functions|activation function]] applied element-wise (ReLU, tanh, sigmoid). The output layer uses an activation matched to the task: identity for regression, sigmoid for binary and softmax for multiclass classification.

A single **neuron** computes $g(\mathbf w^\top\mathbf x+b)$: a weighted sum followed by a nonlinearity. With a sigmoid output and no hidden layer, the network is exactly [[Logistic Regression]].

The parameters $\theta$ are fitted by minimising a loss, mean squared error for regression or cross-entropy $-\sum_k y_k\log\hat y_k$ for classification (the negative log-[[Likelihood function|likelihood]]), with gradient-based optimisation (see [[Steepest Descent]]; in practice [[Stochastic Gradient Descent|stochastic mini-batch]] variants such as [[Adam Optimizer|Adam]]).

## Properties
### Why the nonlinearity is needed
Without $g$, the composition of affine maps is affine: $W^{(2)}(W^{(1)}\mathbf x+\mathbf b^{(1)})+\mathbf b^{(2)}=(W^{(2)}W^{(1)})\mathbf x+\dots$, so depth would add nothing. With a nonlinear $g$, the **[[Universal Approximation Theorem|universal approximation theorem]]** states that one hidden layer with enough units can approximate any continuous function on a compact set to any accuracy (Cybenko 1989 for sigmoids; Leshno et al. 1993 for any non-polynomial activation). It guarantees existence, not that training will find the weights or that the needed width is small.
<!-- ADDED: canonical, not in course sources -->

### Backpropagation
[[Backpropagation]] computes all gradients of the loss in one backward pass with the [[Chain Rule (Multivariable)]]. Define $\boldsymbol\delta^{(\ell)}=\partial\mathcal L/\partial\mathbf z^{(\ell)}$. Then
$$
\begin{aligned}
\boldsymbol\delta^{(L)}&=\nabla_{\mathbf h^{(L)}}\mathcal L\odot g'\big(\mathbf z^{(L)}\big),\\
\boldsymbol\delta^{(\ell)}&=\big(W^{(\ell+1)\top}\boldsymbol\delta^{(\ell+1)}\big)\odot g'\big(\mathbf z^{(\ell)}\big),\\
\frac{\partial\mathcal L}{\partial W^{(\ell)}}&=\boldsymbol\delta^{(\ell)}\,\mathbf h^{(\ell-1)\top},\qquad
\frac{\partial\mathcal L}{\partial\mathbf b^{(\ell)}}=\boldsymbol\delta^{(\ell)} .
\end{aligned}
$$
*Derivation.* $z^{(\ell+1)}_k=\sum_j W^{(\ell+1)}_{kj}g(z^{(\ell)}_j)+b^{(\ell+1)}_k$, so $\partial z^{(\ell+1)}_k/\partial z^{(\ell)}_j=W^{(\ell+1)}_{kj}g'(z^{(\ell)}_j)$, and the chain rule gives $\delta^{(\ell)}_j=\sum_k\delta^{(\ell+1)}_kW^{(\ell+1)}_{kj}g'(z^{(\ell)}_j)$, the second line. Since $\partial z^{(\ell)}_j/\partial W^{(\ell)}_{ji}=h^{(\ell-1)}_i$, the weight gradient is $\delta^{(\ell)}_jh^{(\ell-1)}_i$. For a sigmoid or softmax output with cross-entropy loss, the first line simplifies to $\boldsymbol\delta^{(L)}=\hat{\mathbf y}-\mathbf y$. The cost of the backward pass is of the same order as the forward pass. Repeated multiplication by $g'$ and $W$ is the source of the [[Vanishing Gradient Problem]] in deep stacks of sigmoid or tanh units.

### Important hyperparameters (course list)
- number of neurons per layer and number of layers (width and depth: capacity);
- activation function;
- loss function;
- number of epochs (passes through the training data);
- in practice also the learning rate, batch size, $L_2$ penalty `alpha` and the optimiser.

In the course these were tuned with `RandomizedSearchCV` ($n_{\text{iter}}=500$, `cv=5`); see [[Hyperparameter Search]].

### Advantages and drawbacks (course summary)
- They handle very complex data, but need a lot of it.
- They parallelise well on GPUs, which is needed because training is slow.
- There are techniques for most ML problems, but overfitting is a constant risk. Validation is essential: monitor a validation metric and use **early stopping** (stop when it worsens), weight decay or dropout; see [[Regularization]] and [[Bias-Variance Tradeoff]].
- Inputs should be standardised (see [[Data Scaling and Standardization]]): gradient descent converges poorly when features have very different scales.
- The loss is non-convex, so results depend on the random initialisation.

### Parameter counting (TC2035)
A dense layer from $n_{\ell-1}$ to $n_\ell$ units has $n_{\ell-1}n_\ell$ weights and $n_\ell$ biases. The input layer has no parameters, so a network with layer sizes $n_0,n_1,\dots,n_L$ has
$$
P=\sum_{\ell=1}^{L}(n_{\ell-1}+1)\,n_\ell
$$
parameters. The course writes one node's computation in homogeneous coordinates as $z^{(k)}_j=\mathbf w^{(k)\top}_j\mathbf z^{(k-1)}$, with the bias as the weight of a constant 1. It collects a layer's weights in $W^{(k)}$ and the whole network's in the tensor $W=(W^{(1)},\dots,W^{(L)})$.
- **2-4-3-1** (the course figure): $(2+1)4+(4+1)3+(3+1)1=12+15+4=31$.
- **7-64-32-8-5** (course exercise): weights $7\cdot64+64\cdot32+32\cdot8+8\cdot5=448+2048+256+40=2{,}792$; biases $64+32+8+5=109$; total $2{,}901$.
- **784-1024-10** (Keras summary for flattened $28\times28$ images): $784\cdot1024+1024=803{,}840$ and $1024\cdot10+10=10{,}250$, total $814{,}090$.

Almost all the parameters sit in the first dense layer. This is why images go through a [[Convolutional Neural Networks|CNN]] instead.

## Examples
One hidden ReLU layer, sigmoid output, $\mathbf x=(1,2)$, target $y=1$, $W^{(1)}=\begin{pmatrix}1&-1\\0.5&0.5\end{pmatrix}$, $\mathbf b^{(1)}=\mathbf 0$, $\mathbf w^{(2)}=(2,-1)$, $b^{(2)}=1$.
- Forward: $\mathbf z^{(1)}=(-1,\ 1.5)$, $\mathbf h^{(1)}=(0,\ 1.5)$, $z^{(2)}=2\cdot0-1\cdot1.5+1=-0.5$, $\hat y=\sigma(-0.5)\approx0.378$; loss $-\log0.378\approx0.974$.
- Backward: $\delta^{(2)}=\hat y-y\approx-0.622$. $\partial\mathcal L/\partial\mathbf w^{(2)}=\delta^{(2)}\mathbf h^{(1)}\approx(0,\ -0.934)$. $\boldsymbol\delta^{(1)}=\delta^{(2)}\mathbf w^{(2)}\odot\mathbf 1[\mathbf z^{(1)}>0]\approx(-1.245,\ 0.622)\odot(0,1)=(0,\ 0.622)$, so $\partial\mathcal L/\partial W^{(1)}=\boldsymbol\delta^{(1)}\mathbf x^\top\approx\begin{pmatrix}0&0\\0.622&1.245\end{pmatrix}$.
- The first hidden unit is inactive (ReLU at a negative input), so its incoming weights get no gradient for this example.

```python
from sklearn.neural_network import MLPClassifier
mlp = make_pipeline(StandardScaler(),
                    MLPClassifier(hidden_layer_sizes=(64, 32), activation='relu',
                                  alpha=1e-4, early_stopping=True, max_iter=500,
                                  random_state=0))
mlp.fit(X_tr, y_tr)
```

## See also
[[Neural Networks]], [[Perceptron]], [[Backpropagation]], [[Universal Approximation Theorem]], [[Activation functions]], [[Vanishing Gradient Problem]], [[Logistic Regression]], [[Regularization]], [[Hyperparameter Search]], [[Chain Rule (Multivariable)]]
