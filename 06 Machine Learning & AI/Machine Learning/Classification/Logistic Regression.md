---
title: "Logistic Regression"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 3 - Modelacion y visualizacion"
unit: "Classification"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M3 slides (Class4 Classifiers: logistic regression), syllabus week 3, notebook Article2_StudentStressLevel; Hastie, Tibshirani and Friedman, ESL sec. 4.4; TC2035 Actividad 1 notebook (Logistic Regression with a Neural Network); TC2034 deck 02 (slides 18-23), notebook LogisticRegression (from scratch, breast cancer)"
tags: [data-science-analysis, classification]
---

## Definition
**Logistic regression** models the probability of the positive class of a binary target $y\in\{0,1\}$ as the sigmoid of a linear score:
$$
P(y=1\mid x)=\sigma(\beta_0+\beta^\top x),\qquad \sigma(z)=\frac{1}{1+e^{-z}} .
$$
It classifies by comparing that probability with a threshold, $0.5$ by default. Equivalently, the **log-odds** are linear in the features:
$$
\log\frac{p}{1-p}=\beta_0+\beta^\top x .
$$
Despite its name it is a classifier, and the decision boundary $\beta_0+\beta^\top x=0$ is a hyperplane.

## Properties
### Fitting by maximum likelihood
With $p_i=\sigma(\beta_0+\beta^\top x_i)$, the [[Likelihood function|log-likelihood]] is
$$
\ell(\beta)=\sum_i\big[y_i\log p_i+(1-y_i)\log(1-p_i)\big],
$$
whose negative is the log-loss (binary cross-entropy). Using $\sigma'(z)=\sigma(z)(1-\sigma(z))$, the gradient is
$$
\nabla_\beta\,\ell=\sum_i (y_i-p_i)\,x_i
$$
(with $x_i$ including a leading $1$ for the intercept). The problem is concave, so there are no local optima, but there is no closed form. It is solved by Newton's method (IRLS) or gradient methods. See [[Maximum Likelihood Estimate]].

### Interpreting coefficients
A one-unit increase in $x_j$, holding the other features fixed, adds $\beta_j$ to the log-odds, which multiplies the odds by $e^{\beta_j}$ (the odds ratio). Coefficients are comparable across features only after [[Data Scaling and Standardization|standardisation]].

### Regularisation and separation
If a hyperplane separates the classes perfectly, the MLE does not exist: the coefficients grow without bound. scikit-learn applies an L2 penalty by default (`C` = inverse strength), which also controls overfitting with many features (see [[Regularization]]).

### Multiclass
**One-vs-rest** fits $K$ binary models. **Multinomial (softmax)** regression uses $P(y=k\mid x)=e^{\beta_k^\top x}/\sum_j e^{\beta_j^\top x}$.

### Thresholds
The probability output lets the analyst trade precision against recall by moving the threshold. The course example: answer "uncertain" below 80% confidence when errors are costly. See [[ROC Curve and AUC]].

### As a single neuron (TC2035)
Logistic regression is a one-neuron network with a sigmoid [[Activation functions|activation]] and binary [[Cross-Entropy Loss|cross-entropy]] loss. Actividad 1 trains it on images flattened into columns $X\in\mathbb R^{n_x\times m}$, with labels $Y\in\{0,1\}^{1\times m}$:
$$
A=\sigma(\mathbf w^\top X+b),\qquad J=-\frac1m\sum_{i=1}^{m}\big[y_i\log a_i+(1-y_i)\log(1-a_i)\big],
$$
$$
\frac{\partial J}{\partial\mathbf w}=\frac1m X(A-Y)^\top,\qquad \frac{\partial J}{\partial b}=\frac1m\sum_{i=1}^{m}(a_i-y_i),
$$
followed by the gradient-descent updates $\mathbf w\leftarrow\mathbf w-\alpha\,\partial J/\partial\mathbf w$ and $b\leftarrow b-\alpha\,\partial J/\partial b$. The forward pass computes $A$ and $J$, and the backward pass computes the two gradients, the smallest case of [[Backpropagation]]. Replacing the sigmoid by a step gives the [[Perceptron]], and the multiclass version is a [[Softmax Function|softmax]] output layer.

### Training by gradient descent (TC2034)
The course trains the model with observations in rows ($X\in\mathbb R^{N\times(m+1)}$, first column all ones) in five steps:
1. Initialise $\beta$ with zeros or small random values.
2. Define the cost, the mean binary cross-entropy $J(\beta)=-\frac1N\sum_{i=1}^{N}\big[y_i\log\hat y_i+(1-y_i)\log(1-\hat y_i)\big]$, with $\hat y_i=\sigma(x_i^\top\beta)$.
3. Compute the gradient, $\dfrac{\partial J}{\partial\beta_j}=\dfrac1N\sum_{i=1}^{N}(\hat y_i-y_i)\,x_{ij}$, or in matrix form $\nabla J=\frac1N X^\top(\hat y-y)$. This is $-\frac1N$ times the log-likelihood gradient above.
4. Update $\beta\leftarrow\beta-\alpha\nabla J$, with learning rate $\alpha$.
5. Repeat 3–4 for a fixed number of iterations, or until $J$ stops improving.

The update has the same form as for linear regression ([[Multiple Linear Regression]]); only $\hat y$ changes from $x^\top\beta$ to $\sigma(x^\top\beta)$. Because $J$ is convex, gradient descent with a small enough $\alpha$ reaches the global minimum when one exists. The course notebook implements this loop in NumPy on the breast-cancer data and compares it with scikit-learn's `classification_report`.

> [!warning] Course slide 23
> The slide (a screenshot from a video tutorial) writes $\hat y=1/(1+e^{-wx+b})$, gives the cost without its leading minus sign, and puts a factor $2$ in the gradient. The correct forms are $\hat y=1/(1+e^{-(wx+b)})$, $J=-\frac1N\sum[\dots]$, and $\partial J/\partial w=\frac1N\sum_i x_i(\hat y_i-y_i)$ with no $2$. The $2$ belongs to the squared-error gradient of linear regression. Slides 21–22 of the same deck are correct.

## Examples
With $\beta_0=-4$ and $\beta_1=1$, a point with $x=5$ has $z=1$ and $p=\sigma(1)=0.731$, so it is classified positive. Each extra unit of $x$ multiplies the odds by $e\approx2.72$. The boundary is $x=4$, where $p=0.5$.

## See also
[[Simple Linear Regression and Least Squares]], [[Maximum Likelihood Estimate]], [[Classification Metrics]], [[ROC Curve and AUC]], [[Regularization]], [[Linear Discriminant Analysis]], [[Activation functions]], [[Perceptron]], [[Cross-Entropy Loss]], [[Multiple Linear Regression]], [[Steepest Descent]], [[Supervised Learning]], [[Newton's Method (Optimization)]], [[Gradient]]
