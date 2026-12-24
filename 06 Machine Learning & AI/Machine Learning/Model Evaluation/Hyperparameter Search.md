---
title: "Hyperparameter Search"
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
source_ref: "TC2004B M4 slides (ajuste de hiperparametros); notebooks NNs (GridSearchCV, RandomizedSearchCV) and DTClassifiers; Bergstra and Bengio, Random Search for Hyper-Parameter Optimization, JMLR 13 (2012)"
tags: [data-science-analysis, model-evaluation, hyperparameter-tuning]
---

## Definition
A **hyperparameter** is a setting fixed before training rather than learned from the data: tree depth, the SVM's $C$ and kernel width $\gamma$, $k$ in [[k-Nearest Neighbors]], the regularisation strength, the hidden-layer sizes and learning rate of a neural network. **Hyperparameter search** chooses them by maximising a validation score, usually the mean [[Cross-Validation]] score, over a search space $\Lambda$:
$$
\hat\lambda=\arg\max_{\lambda\in\Lambda}\ \text{CV}(\lambda).
$$

## Properties
### Grid search
Evaluate every combination in a Cartesian grid of values. The number of fits is (number of combinations) $\times$ $k$ (+1 refit on all training data). It is exhaustive on the grid but grows exponentially with the number of hyperparameters. Course examples:
- SVC grid: 81 candidates, $\times\,5$ folds $=405$ fits (scoring `f1_macro`);
- decision-tree grid: 96 candidates $\times\,5=480$ fits.

### Random search
Draw $n_{\text{iter}}$ configurations at random from distributions over the hyperparameters (in the course, `scipy.stats.randint` for integer sizes and `uniform` for rates, $n_{\text{iter}}=500$, `cv=5` for an MLP). For the same budget it tries $n_{\text{iter}}$ distinct values of *each* hyperparameter instead of a few grid levels, which matters when only a few hyperparameters strongly affect the score (Bergstra and Bengio, 2012).

A simple bound shows why it works: if the top fraction $q$ of the search space counts as "good", the probability that at least one of $n$ independent draws lands there is $1-(1-q)^n$. For $q=0.05$ and $n=60$ this is $1-0.95^{60}\approx0.954$, regardless of the number of dimensions.
<!-- ADDED: canonical, not in course sources -->

### Scale of the search space
Hyperparameters that act multiplicatively ($C$, $\gamma$, learning rate, regularisation $\alpha$) should be searched on a logarithmic scale, e.g. $C\in\{10^{-2},10^{-1},\dots,10^{3}\}$ or `loguniform`.

### Beyond grid and random
Bayesian optimisation (a surrogate model of $\text{CV}(\lambda)$ chooses the next point), successive halving and Hyperband (give many configurations a small budget, keep the best) are used when each fit is expensive.
<!-- ADDED: canonical, not in course sources -->

### Selection bias and nested CV
The best CV score among many candidates is optimistic: part of its advantage is noise. To estimate the error of the *whole* procedure (search included), use **nested cross-validation**: an outer CV loop for evaluation, and inside each outer training fold a full inner search. Otherwise, report the score of the chosen model on an untouched test set; see [[Train-Validation-Test Split]].

## Examples
```python
from sklearn.model_selection import GridSearchCV, RandomizedSearchCV
from scipy.stats import randint, loguniform
grid = GridSearchCV(SVC(), {'C': [0.1, 1, 10], 'gamma': [0.01, 0.1, 1],
                            'kernel': ['rbf', 'poly', 'sigmoid']},
                    scoring='f1_macro', cv=5)          # 27 candidates, 135 fits
rand = RandomizedSearchCV(MLPClassifier(max_iter=500),
                          {'hidden_layer_sizes': randint(10, 200),
                           'alpha': loguniform(1e-5, 1e-1)},
                          n_iter=500, cv=5, scoring='f1_macro')
grid.fit(X_tr, y_tr); grid.best_params_, grid.best_score_
```

## See also
[[Cross-Validation]], [[Train-Validation-Test Split]], [[Bias-Variance Tradeoff]], [[Regularization]], [[Support Vector Machine]], [[Fully-connected Neural Networks]], [[Optuna]]
