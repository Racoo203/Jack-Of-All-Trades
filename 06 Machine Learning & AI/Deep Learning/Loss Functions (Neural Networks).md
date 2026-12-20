---
title: "Loss Functions (Neural Networks)"
domain: "Machine Learning & AI"
course: "Deep Learning"
course_code: "TC2035"
course_name: "Neural Network Design and Deep Learning"
course_unit: "Modulo 3 - Entrenamiento de redes neuronales"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2035 deck 03 Aprendizaje de redes neuronales (funciones de costo para regresión y clasificación; ejemplo Dog, Cat & Panda)"
tags: [neural-networks-deep-learning, deep-learning, training]
---
## Definition
A **loss function** (also called the cost, objective, error or loss) $\mathcal L(\theta)$ measures how far a network's outputs $\hat y_k=h_\theta(\mathbf x_k)$ are from the targets $y_k$ over the training set. Training minimises it with [[Stochastic Gradient Descent|gradient descent]]. This is the machine-learning sense of "loss", an empirical risk. The decision-theory notion of a loss over actions and states is a different note: [[Loss function]].

**Regression losses** ($n$ examples, residual $e_k=y_k-\hat y_k$):
$$
\begin{aligned}
\text{SSE}&=\sum_{k=1}^{n}e_k^2,&
\text{MSE}&=\frac1n\sum_{k=1}^{n}e_k^2\ (L_2),\\
\text{RMSE}&=\sqrt{\text{MSE}},&
\text{MAE}&=\frac1n\sum_{k=1}^{n}\lvert e_k\rvert\ (L_1).
\end{aligned}
$$
**Classification losses**:
- **Hinge loss** (binary, $t\in\{-1,+1\}$, score $s$): $\ell=\max(0,\,1-ts)$. Multiclass (Weston-Watkins / Crammer-Singer style), with true class $y$ and scores $s_j$: $\ell=\sum_{j\ne y}\max(0,\ s_j-s_y+1)$.
- **Binary and categorical cross-entropy**: see [[Cross-Entropy Loss]].

## Properties
### Decomposition of the sum of squares
With an intercept and least-squares fit, $SS_{yy}=\sum(y_k-\bar y)^2$ splits as $SS_{yy}=\text{SSE}+SS_R$, where $SS_R=\sum(\hat y_k-\bar y)^2$ is the variability explained by the model and SSE the unexplained part. Hence $R^2=SS_R/SS_{yy}$ (see [[Multiple Linear Regression]]). For a neural network the decomposition is only approximate, because the cross term vanishes only at a least-squares optimum of a model containing the constant.

### Which loss for which assumption
- **MSE** is the negative log-likelihood of Gaussian noise $y=h_\theta(\mathbf x)+\varepsilon$, $\varepsilon\sim N(0,\sigma^2)$, up to constants (see [[Maximum Likelihood Estimate]]). Its minimiser over constants is the mean, and it penalises large errors quadratically, so it is sensitive to outliers.
- **MAE** corresponds to Laplace noise. Its minimiser over constants is the median, so it is robust to outliers, but its gradient $\operatorname{sign}(e)$ is constant in size and undefined at $0$. The Huber loss blends the two.
- **RMSE** has the same minimiser as MSE but is reported in the target's units.
- **Hinge** is zero once an example is classified correctly with margin 1, so only the examples near the boundary (support vectors) drive learning. It is the loss of the [[Support Vector Machine]]. It is not differentiable at the hinge point, so a subgradient is used there.
- **Cross-entropy** pairs with sigmoid or softmax outputs and gives probability estimates. It is the usual choice for neural classifiers.

## Examples
**Regression.** $y=(3,\ 5,\ 2.5)$, $\hat y=(2.5,\ 5,\ 4)$, so $e=(0.5,\ 0,\ -1.5)$:
- SSE $=2.5$;
- MSE $=0.833$;
- RMSE $=0.913$;
- MAE $=0.667$.

**Hinge, dog / cat / panda** (scores in the order dog, cat, panda; illustrative numbers):

| image (true class) | scores | hinge loss |
|---|---|---|
| dog | $(3.2,\ 5.1,\ -1.7)$ | $\max(0,5.1-3.2+1)+\max(0,-1.7-3.2+1)=2.9+0=2.9$ |
| cat | $(1.3,\ 4.9,\ 2.0)$ | $\max(0,1.3-4.9+1)+\max(0,2.0-4.9+1)=0$ |
| panda | $(2.2,\ 2.5,\ -3.1)$ | $\max(0,2.2+3.1+1)+\max(0,2.5+3.1+1)=6.3+6.6=12.9$ |

The total is $15.8$, and the mean over the three images is $5.27$. The cat image is classified with a margin larger than 1, so it contributes nothing.

## See also
[[Cross-Entropy Loss]], [[Backpropagation]], [[Stochastic Gradient Descent]], [[Forecast Accuracy Measures]], [[Support Vector Machine]], [[Loss function]]
