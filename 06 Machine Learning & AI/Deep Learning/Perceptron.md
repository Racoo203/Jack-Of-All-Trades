---
title: "Perceptron"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 2 - Redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 02 Redes neuronales (modelo del perceptrón); notebook Perceptron.ipynb (regla de aprendizaje del perceptrón); Novikoff (1962) convergence proof"
tags: [neural-networks-deep-learning, deep-learning, classification]
---
## Definition
The **perceptron** (Rosenblatt, 1958) is a single neuron with a step activation used as a binary linear classifier:
$$
y=\begin{cases}1,& \mathbf w^\top\mathbf x\ge 0\\ 0,&\text{otherwise}\end{cases}\qquad \mathbf x=(1,x_1,\dots,x_m),
$$
with the bias $w_0$ as the weight of the constant input (see [[Neural Networks]]).

**Perceptron learning rule.** Present training pairs $(\mathbf x,t)$ with $t\in\{0,1\}$ one at a time and update
$$
\mathbf w\leftarrow\mathbf w+\eta\,(t-y)\,\mathbf x ,
$$
with learning rate $\eta>0$. The weights change only on a mistake: $t-y=+1$ pushes $\mathbf w$ towards $\mathbf x$, and $t-y=-1$ pushes it away. One pass through the data is an epoch. Stop after an epoch with no mistakes or after a maximum number of epochs.

## Properties
### Convergence theorem
<!-- ADDED: canonical, not in source notes -->
Use labels $t\in\{-1,+1\}$ and the rule $\mathbf w\leftarrow\mathbf w+t\mathbf x$ on a mistake (that is, when $t\,\mathbf w^\top\mathbf x\le0$), starting from $\mathbf w_0=\mathbf 0$. Suppose the data are **linearly separable with margin** $\gamma>0$: some unit vector $\mathbf u$ has $t_i\,\mathbf u^\top\mathbf x_i\ge\gamma$ for all $i$. Suppose also that $\lVert\mathbf x_i\rVert\le R$. Then the perceptron makes at most $(R/\gamma)^2$ mistakes.

*Proof.* After $k$ mistakes:
- $\mathbf u^\top\mathbf w_k=\mathbf u^\top\mathbf w_{k-1}+t\,\mathbf u^\top\mathbf x\ge\mathbf u^\top\mathbf w_{k-1}+\gamma$, so $\mathbf u^\top\mathbf w_k\ge k\gamma$.
- $\lVert\mathbf w_k\rVert^2=\lVert\mathbf w_{k-1}\rVert^2+2t\,\mathbf w_{k-1}^\top\mathbf x+\lVert\mathbf x\rVert^2\le\lVert\mathbf w_{k-1}\rVert^2+R^2$, because the middle term is $\le0$ on a mistake. So $\lVert\mathbf w_k\rVert^2\le kR^2$.
- By Cauchy-Schwarz, $k\gamma\le\mathbf u^\top\mathbf w_k\le\lVert\mathbf w_k\rVert\le\sqrt k\,R$, hence $k\le R^2/\gamma^2$. ∎

The bound does not depend on the number of training points or on the dimension.

### Limitations
- If the data are not linearly separable, the rule never settles: the weights keep cycling. The pocket algorithm keeps the best weights seen so far.
- **XOR** is not linearly separable: no $(w_0,w_1,w_2)$ satisfies $w_0<0$, $w_0+w_1\ge0$, $w_0+w_2\ge0$ and $w_0+w_1+w_2<0$, because adding the middle two gives $2w_0+w_1+w_2\ge0$, so $w_0+w_1+w_2\ge-w_0>0$. Minsky and Papert (1969) made this famous. One hidden layer fixes it (see [[Fully-connected Neural Networks]]).
- The step function has zero derivative almost everywhere, so the perceptron cannot be trained by gradient descent. Replacing the step with a sigmoid and the mistake count with [[Cross-Entropy Loss]] gives [[Logistic Regression]], the course's "logistic regression as a neural network" (Actividad 1).

## Examples
**Learning AND** with $\eta=1$, $\mathbf w=(w_0,w_1,w_2)=\mathbf 0$, and inputs in the order $(0,0),(0,1),(1,0),(1,1)$:
- Epoch 1: $(0,0)$ gives $y=1$ but $t=0$, so $\mathbf w=(-1,0,0)$. Then $(1,1)$ gives $y=0$ but $t=1$, so $\mathbf w=(0,1,1)$.
- The following epochs keep correcting: $(-1,2,1)$, $(-2,2,1)$, $(-2,2,2)$, $(-3,2,1)$.
- Epoch 6 makes no mistakes: $-3+2x_1+x_2\ge0$ only at $(1,1)$.

The final line $2x_1+x_2=3$ separates $(1,1)$ from the other three points.

## See also
[[Neural Networks]], [[Fully-connected Neural Networks]], [[Logistic Regression]], [[Activation functions]], [[Support Vector Machine]], [[Learning Vector Quantization]]
