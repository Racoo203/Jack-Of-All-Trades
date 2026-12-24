---
title: "Regularization"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 4 - Evaluacion de modelos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M4 slides (sobreajuste, early stopping); notebook DTClassifiers (ccp_alpha pruning); Hastie, Tibshirani and Friedman, ESL (2e) §3.4; Tibshirani, Regression Shrinkage and Selection via the Lasso, JRSS-B 58 (1996); TC2035 notebooks VGG_CNN_Act03-07 (L1/L2, dropout, batch normalization, data augmentation)"
tags: [data-science-analysis, regularization, model-evaluation]
---

## Definition
**Regularization** is any change to a learning procedure that restricts the model's effective complexity in order to reduce its variance, accepting some bias (see [[Bias-Variance Tradeoff]]). The most common form adds a penalty to the training loss:
$$
\hat{\boldsymbol\beta}=\arg\min_{\boldsymbol\beta}\ \underbrace{L(\boldsymbol\beta;\text{data})}_{\text{fit}}+\lambda\,\Omega(\boldsymbol\beta),\qquad\lambda\ge0,
$$
where $\lambda$ is a hyperparameter chosen by [[Cross-Validation]]. For linear regression with $L=\lVert\mathbf y-X\boldsymbol\beta\rVert^2$:
- **ridge** ($L_2$): $\Omega=\lVert\boldsymbol\beta\rVert_2^2=\sum_j\beta_j^2$;
- **lasso** ($L_1$): $\Omega=\lVert\boldsymbol\beta\rVert_1=\sum_j\lvert\beta_j\rvert$;
- **elastic net**: $\Omega=\alpha\lVert\boldsymbol\beta\rVert_1+(1-\alpha)\lVert\boldsymbol\beta\rVert_2^2$.

The intercept is not penalised, and features are standardised first so the penalty treats them equally (see [[Data Scaling and Standardization]]).

## Properties
### Ridge has a closed form
Setting the gradient of $\lVert\mathbf y-X\boldsymbol\beta\rVert^2+\lambda\lVert\boldsymbol\beta\rVert^2$ to zero gives $-2X^\top(\mathbf y-X\boldsymbol\beta)+2\lambda\boldsymbol\beta=0$, so
$$
\hat{\boldsymbol\beta}_{\text{ridge}}=(X^\top X+\lambda I)^{-1}X^\top\mathbf y .
$$
$X^\top X+\lambda I$ is positive definite for every $\lambda>0$, so the solution exists and is unique even when $X^\top X$ is singular ($p>n$ or perfect [[Multicollinearity]]). With the SVD $X=UDV^\top$, the fitted values are $\sum_j\frac{d_j^2}{d_j^2+\lambda}\,\mathbf u_j\mathbf u_j^\top\mathbf y$: ridge shrinks most along the directions of small singular value, which are the ones least determined by the data.

### Lasso sets coefficients exactly to zero
With an orthonormal design ($X^\top X=I$) the problems separate by coordinate. Writing $b_j$ for the least-squares coefficient, $\lVert\mathbf y-X\boldsymbol\beta\rVert^2=\lVert\mathbf y-X\mathbf b\rVert^2+\lVert\mathbf b-\boldsymbol\beta\rVert^2$, so each coordinate minimises:
- ridge: $(\beta_j-b_j)^2+\lambda\beta_j^2$, giving $\hat\beta_j=\dfrac{b_j}{1+\lambda}$ (proportional shrinkage, never exactly zero);
- lasso: $(\beta_j-b_j)^2+\lambda\lvert\beta_j\rvert$. For $\beta_j>0$ the derivative $2(\beta_j-b_j)+\lambda=0$ gives $\beta_j=b_j-\lambda/2$, valid only if $b_j>\lambda/2$; symmetrically for $\beta_j<0$; otherwise the minimum is at $0$. Hence the **soft-threshold**
$$
\hat\beta_j=\operatorname{sign}(b_j)\,\big(\lvert b_j\rvert-\lambda/2\big)_+ .
$$
Coefficients with $\lvert b_j\rvert\le\lambda/2$ become exactly zero, so the lasso performs variable selection. Geometrically, the $L_1$ ball has corners on the axes, and the elliptical contours of the loss usually first touch it at a corner.

### Elastic net
The lasso picks one variable from a group of highly correlated ones somewhat arbitrarily and selects at most $n$ variables when $p>n$. Adding the $L_2$ term keeps sparsity while spreading weight across correlated groups.

### Bayesian reading
Penalised least squares is the posterior mode (MAP) under Gaussian errors with prior $\beta_j\sim N(0,\tau^2)$ for ridge ($\lambda=\sigma^2/\tau^2$) or a Laplace prior for the lasso, because $-\log$ prior is the penalty. See [[Maximum Likelihood Estimate]] and [[Bayes' theorem]].

### Regularization beyond linear models
- [[Logistic Regression]] and [[Support Vector Machine]]: scikit-learn's `C` is the *inverse* penalty strength, $C\propto1/\lambda$; smaller $C$ means stronger regularization.
- [[Fully-connected Neural Networks]]: $L_2$ **weight decay** (`alpha` in `MLPClassifier`), **dropout**, and **early stopping**, which the course presents as "train until a validation metric gets worse". For gradient descent on a quadratic loss started at zero, stopping after $t$ steps behaves like a ridge penalty with $\lambda$ roughly proportional to $1/t$.
- [[Decision Tree]]: depth and leaf-size limits, and **cost-complexity pruning**, which minimises $R(T)+\alpha\lvert T\rvert$ over subtrees ($R$ = training error, $\lvert T\rvert$ = number of leaves): `ccp_alpha` in the course notebook.
- [[k-Nearest Neighbors]]: a larger $k$ smooths the decision boundary.

### Neural-network regularisers in practice (TC2035)
The VGG design activities add regularisers one at a time to a CNN and compare validation curves:
- **$L_1$/$L_2$ weight decay**: `kernel_regularizer=l2(1e-4)` adds $\lambda\sum w^2$ to the loss. With plain SGD, $L_2$ is the same as shrinking each weight by a factor $(1-2\eta\lambda)$ before every step. With [[Adam Optimizer|Adam]] the two differ (hence AdamW).
- **[[Dropout]]**: randomly silence units during training; an implicit ensemble of sub-networks.
- **[[Batch Normalization]]**: mainly an optimisation aid, with a mild regularising effect from the noise in the batch statistics.
- **Data augmentation**: random flips, shifts, rotations and zooms of the training images. These label-preserving transforms enlarge the training set, which is the most direct cure for variance.
- **Early stopping**: keep the weights from the epoch with the best validation loss (Keras `EarlyStopping(restore_best_weights=True)`).

## Examples
Orthonormal design with least-squares coefficients $\mathbf b=(3,\ 0.4)$ and $\lambda=1$:
- ridge: $\hat{\boldsymbol\beta}=(3/2,\ 0.4/2)=(1.5,\ 0.2)$, both shrunk by half;
- lasso: threshold $\lambda/2=0.5$, so $\hat{\boldsymbol\beta}=(2.5,\ 0)$; the small coefficient is removed and the large one moved by a constant.

```python
from sklearn.linear_model import RidgeCV, LassoCV
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
lasso = make_pipeline(StandardScaler(), LassoCV(cv=5)).fit(X_tr, y_tr)
lasso[-1].alpha_, (lasso[-1].coef_ != 0).sum()   # chosen penalty, kept features
```

## See also
[[Bias-Variance Tradeoff]], [[Cross-Validation]], [[Hyperparameter Search]], [[Multiple Linear Regression]], [[Multicollinearity]], [[Fully-connected Neural Networks]], [[Decision Tree]], [[Dropout]], [[Batch Normalization]], [[Condition Number]]
