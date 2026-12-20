---
title: "Kernel Trick"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2034"
course_name: "Modeling Learning with AI"
course_unit: "II. Aprendizaje supervisado"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2034 deck 04 Máquinas de Vectores de Soporte (slides 14-17, after StatQuest); Schölkopf and Smola, Learning with Kernels (2002) ch. 2; Hastie, Tibshirani and Friedman, ESL (2e) §12.3"
tags: [modeling-learning-with-ai, kernel-methods, classification]
---

## Definition
Let $\phi:\mathcal X\to\mathcal H$ map inputs into a higher-dimensional (possibly infinite-dimensional) [[Inner Product Space|inner product space]], the **feature space**. A **kernel** is a function
$$
K(a,b)=\langle\phi(a),\phi(b)\rangle_{\mathcal H}.
$$
The **kernel trick**: an algorithm that uses the data only through inner products $x_i^\top x_j$ can run in feature space by replacing every inner product with $K(x_i,x_j)$. It never computes $\phi(x)$ itself. A linear method in $\mathcal H$ then gives a non-linear method in the original space.

## Properties
### Why it is needed
The course's motivation: data that are not linearly separable can become separable after a non-linear map that adds dimensions. That raises two problems: which map to choose, and the cost of working in many dimensions. Kernels answer both. A kernel picks the map implicitly, and it computes the inner product without building the high-dimensional vectors.

### Which algorithms can be kernelised
Any method whose solution and predictions depend on the data only through inner products. The main case is the [[Support Vector Machine]]: its dual and its decision function $\operatorname{sign}\big(\sum_i\alpha_iy_iK(x_i,x)+b\big)$ use only inner products. Others are SVM regression, kernel ridge regression, kernel PCA ([[Principal Component Analysis]] on the centred Gram matrix) and [[Spectral Clustering]] with a Gaussian affinity.

<!-- ADDED: canonical, not in source notes -->
### Polynomial kernel as an explicit feature map
For $a,b\in\mathbb R^2$ and $K(a,b)=(a^\top b+1)^2$:
$$
\begin{aligned}
(a_1b_1+a_2b_2+1)^2&=a_1^2b_1^2+a_2^2b_2^2+2a_1a_2b_1b_2+2a_1b_1+2a_2b_2+1\\
&=\phi(a)^\top\phi(b),\qquad \phi(x)=\big(x_1^2,\ x_2^2,\ \sqrt2\,x_1x_2,\ \sqrt2\,x_1,\ \sqrt2\,x_2,\ 1\big).
\end{aligned}
$$
So one inner product in 2 dimensions plus a square replaces an inner product in 6 dimensions. For degree $p$ in $d$ dimensions, $\phi$ has $\binom{d+p}{p}$ coordinates, while $K$ still costs $O(d)$.

<!-- ADDED: canonical, not in source notes -->
### Which functions are kernels (Mercer's condition)
A symmetric $K$ is a valid kernel, meaning some $\phi$ exists, if and only if for every finite set $x_1,\dots,x_n$ the **Gram matrix** $G_{ij}=K(x_i,x_j)$ is positive semidefinite (see [[Definiteness of Quadratic Forms]]). Necessity is short:
$$
c^\top Gc=\sum_{i,j}c_ic_j\langle\phi(x_i),\phi(x_j)\rangle=\Big\lVert\sum_ic_i\phi(x_i)\Big\rVert^2\ge0 .
$$
Sufficiency is the Moore–Aronszajn theorem, which builds $\mathcal H$ from $K$. Positive semidefiniteness is what keeps the SVM dual a convex problem. Sums, positive multiples and products of kernels are again kernels.

### The kernels in the course
| Kernel | $K(x_1,x_2)$ | Notes |
|---|---|---|
| Linear | $x_1^\top x_2$ | $\phi$ is the identity; the plain linear SVM |
| Polynomial | $(x_1^\top x_2+1)^p$ | all monomials up to degree $p$ |
| RBF (Gaussian) | $\exp\!\big(-\lVert x_1-x_2\rVert^2/2\sigma^2\big)$ | infinite-dimensional $\phi$; $\sigma$ is the width, and scikit-learn uses $\gamma=1/2\sigma^2$ |
| Sigmoid | $\tanh(\beta_0x_1^\top x_2+\beta_1)$ | a valid (Mercer) kernel only for some $\beta_0,\beta_1$; it mimics a two-layer neural network |

The best kernel and its parameters are chosen by trial and [[Cross-Validation]] (see [[Hyperparameter Search]]).

### Cost
With $n$ training points, kernel methods work with the $n\times n$ Gram matrix: $O(n^2d)$ to build it and roughly $O(n^2)$ to $O(n^3)$ to train. That is cheap when the feature space is huge but $n$ is moderate, and expensive for very large $n$.

## Examples
The course's one-dimensional example (dosage data): small and large doses are one class and medium doses are the other, so no single threshold on $x$ separates them. Map $x\mapsto\phi(x)=(x,x^2)$, so the points move onto the parabola $y=x^2$. A line $y=mx+c$ lies above exactly the points whose $x$ falls between its two crossings with the parabola, so a suitable line separates the medium doses from the small and large ones. The matching kernel is
$$
K(a,b)=\phi(a)^\top\phi(b)=ab+a^2b^2,
$$
so an SVM using this $K$ finds that line without ever building the second coordinate.

## See also
[[Support Vector Machine]], [[Inner Product Space]], [[Definiteness of Quadratic Forms]], [[Principal Component Analysis]], [[Spectral Clustering]], [[Hyperparameter Search]]
