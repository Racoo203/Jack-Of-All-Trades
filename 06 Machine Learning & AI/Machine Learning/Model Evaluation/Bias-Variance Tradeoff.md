---
title: "Bias-Variance Tradeoff"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 4 - Evaluacion de modelos"
unit: "Model Evaluation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M4 slides (sobreajuste y subajuste) and reading (Berkeley CS194-10 lecture 8); Hastie, Tibshirani and Friedman, ESL (2e) §7.3"
tags: [data-science-analysis, model-evaluation, generalization]
---

## Definition
Let $y=f(x)+\varepsilon$ with $\mathbb E[\varepsilon]=0$, $\operatorname{Var}(\varepsilon)=\sigma^2$, and let $\hat f_D$ be a model fitted on a random training set $D$. At a fixed input $x_0$, the expected squared prediction error over new noise and over training sets decomposes as
$$
\mathbb E\big[(y_0-\hat f_D(x_0))^2\big]=\underbrace{\sigma^2}_{\text{irreducible}}+\underbrace{\big(\mathbb E_D[\hat f_D(x_0)]-f(x_0)\big)^2}_{\text{bias}^2}+\underbrace{\operatorname{Var}_D\big(\hat f_D(x_0)\big)}_{\text{variance}} .
$$
- **Bias**: systematic error from a model too simple to represent $f$ (underfitting).
- **Variance**: sensitivity of the fit to the particular training sample (overfitting).

The **trade-off**: making a model more flexible usually lowers bias and raises variance, so test error is U-shaped in model complexity while training error keeps falling.

## Properties
### Proof of the decomposition
Write $\hat f=\hat f_D(x_0)$, $\bar f=\mathbb E_D[\hat f]$, $f=f(x_0)$, and $y_0=f+\varepsilon_0$ with $\varepsilon_0$ independent of $D$. Then
$$
\begin{aligned}
\mathbb E[(y_0-\hat f)^2]&=\mathbb E[(\varepsilon_0+(f-\hat f))^2]
=\sigma^2+2\,\mathbb E[\varepsilon_0]\,\mathbb E[f-\hat f]+\mathbb E[(f-\hat f)^2]\\
&=\sigma^2+\mathbb E[(f-\bar f+\bar f-\hat f)^2]\\
&=\sigma^2+(f-\bar f)^2+2(f-\bar f)\,\mathbb E[\bar f-\hat f]+\mathbb E[(\bar f-\hat f)^2]\\
&=\sigma^2+(f-\bar f)^2+\operatorname{Var}(\hat f),
\end{aligned}
$$
using independence of $\varepsilon_0$ and $D$ in the first line and $\mathbb E[\bar f-\hat f]=0$ in the last. Averaging over $x_0$ gives the same decomposition of the expected test MSE.

### Complexity knobs in the course models
| Model | more flexible (lower bias, higher variance) when |
|---|---|
| [[Decision Tree]] | deeper, smaller min leaf size, less pruning |
| [[k-Nearest Neighbors]] | smaller $k$ |
| [[Support Vector Machine]] | larger $C$, larger RBF $\gamma$ |
| [[Fully-connected Neural Networks]] | more units or layers, less weight decay, more epochs |
| linear models | more features or polynomial terms, smaller penalty (see [[Regularization]]) |

[[Random Forest]] reduces variance by averaging many decorrelated deep trees while keeping their low bias.

### Diagnosing
- High training error and similar validation error: high bias (underfitting). Add features or flexibility.
- Low training error and much higher validation error: high variance (overfitting). Add data, regularise, simplify, or average models.

**Learning curves** (error against training-set size) and **validation curves** (error against one hyperparameter) make the diagnosis visual. Example in the course: the full Seattle-weather tree scored 0.744 on test and a depth-4 tree with balanced class weights 0.754, so the extra depth bought nothing on unseen data, a sign of overfitting; a very strong pruning ($\alpha_{\text{ccp}}=0.025$) dropped to 0.413, an underfit.

### Early stopping
For iteratively trained models, monitor validation error during training and stop when it starts to rise. This limits the effective complexity in a way similar to an $L_2$ penalty; see [[Regularization]].

### Beyond squared error
The additive decomposition holds exactly for squared loss. For 0-1 loss there is no equally clean decomposition, but the qualitative trade-off is the same. Very large models (deep networks) can also show "double descent", where test error falls again past the interpolation point.
<!-- ADDED: canonical, not in course sources -->

## Examples
Fit polynomials of degree $1$, $4$ and $15$ to 30 noisy samples of $\sin(2\pi x)$. Degree 1 misses the curve (high bias); degree 15 passes near every training point and oscillates between them, so refitting on a new sample changes it a lot (high variance); degree 4 has the lowest test error.

## See also
[[Regularization]], [[Cross-Validation]], [[Hyperparameter Search]], [[Train-Validation-Test Split]], [[Random Forest]], [[Decision Tree]]
