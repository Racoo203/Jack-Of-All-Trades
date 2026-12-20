---
title: "Softmax Function"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 2 - Redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 02 Redes neuronales (función Softmax, ejercicio de 4 clases); deck 07 (última capa de salida)"
tags: [neural-networks-deep-learning, deep-learning, classification]
---
## Definition
The **softmax function** maps a score vector $\mathbf z\in\mathbb R^M$ (the *logits*) to a probability vector:
$$
s_k=S(\mathbf z)_k=\frac{e^{z_k}}{\sum_{j=1}^{M}e^{z_j}},\qquad k=1,\dots,M .
$$
Every $s_k>0$ and $\sum_k s_k=1$, so $\mathbf s$ lies in the probability simplex. It is the standard output activation of a network that classifies into $M$ mutually exclusive classes, where $s_k$ is read as $P(\text{class }k\mid\mathbf x)$. It generalises the logistic function (see [[Activation functions]]).

## Properties
### Shift invariance and numerical stability
For any constant $c$, $S(\mathbf z+c\mathbf 1)=S(\mathbf z)$, because the factor $e^c$ cancels. Implementations therefore compute $S(\mathbf z-\max_j z_j)$, which avoids overflow in $e^{z_k}$ without changing the result. Only differences of logits matter.

### Two classes give the sigmoid
For $M=2$: $s_1=\dfrac{e^{z_1}}{e^{z_1}+e^{z_2}}=\dfrac1{1+e^{-(z_1-z_2)}}=\sigma(z_1-z_2)$. So binary softmax with logits $(z_1,z_2)$ is [[Logistic Regression]] on the difference $z_1-z_2$.

### Jacobian
$$
\frac{\partial s_k}{\partial z_j}=s_k(\delta_{kj}-s_j),\qquad\text{i.e. } J=\operatorname{diag}(\mathbf s)-\mathbf s\mathbf s^\top .
$$
*Derivation.* For $j=k$, the quotient rule gives $\frac{e^{z_k}\Sigma-e^{z_k}e^{z_k}}{\Sigma^2}=s_k-s_k^2$. For $j\ne k$, only the denominator depends on $z_j$, giving $-\frac{e^{z_k}e^{z_j}}{\Sigma^2}=-s_ks_j$. Combined with the [[Cross-Entropy Loss]] this collapses to the simple gradient $\mathbf s-\mathbf y$.

### Temperature and the "soft" argmax
$S(\mathbf z/T)$ with temperature $T>0$ tends to the one-hot vector of $\arg\max_k z_k$ as $T\to0$, and to the uniform distribution as $T\to\infty$. Softmax is a smooth, differentiable stand-in for argmax, which is why it is used inside [[Self-Attention]] and in contrastive losses such as [[InfoNCE Loss]].

### Monotone in each logit
Since $\partial s_k/\partial z_k=s_k(1-s_k)>0$, raising one class's logit raises its probability and lowers all the others. The predicted class $\arg\max_k s_k=\arg\max_k z_k$ is unchanged by softmax itself.

## Examples
Course exercise, 4 classes with output-layer input $\mathbf z=(2,\ 1,\ 0.1,\ -1)$: $e^{\mathbf z}\approx(7.389,\ 2.718,\ 1.105,\ 0.368)$, sum $\approx11.58$, so
$$
\mathbf s\approx(0.638,\ 0.235,\ 0.095,\ 0.032).
$$
Subtracting $\max z=2$ first gives logits $(0,-1,-1.9,-3)$ and the same $\mathbf s$.

## See also
[[Activation functions]], [[Cross-Entropy Loss]], [[Logistic Regression]], [[Fully-connected Neural Networks]], [[Convolutional Neural Networks]], [[Self-Attention]]
