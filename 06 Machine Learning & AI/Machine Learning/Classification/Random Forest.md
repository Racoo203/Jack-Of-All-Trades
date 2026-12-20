---
title: "Random Forest"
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
source_ref: "TC2004B M3 slides (Class4 Classifiers: Random Forest, bagging), notebook Article2_StudentStressLevel; Breiman, Random Forests (2001); Hastie, Tibshirani and Friedman, ESL ch. 15"
tags: [data-science-analysis, classification, ensemble-methods]
---

## Definition
A **random forest** is an ensemble of $B$ [[Decision Tree|decision trees]], each trained:
1. on a **bootstrap sample**: $n$ rows drawn with replacement from the training set (bagging);
2. choosing each split from a **random subset** of `max_features` features, typically $\sqrt p$ for classification and $p/3$ for regression.

It predicts by majority vote (classification, or the average of class probabilities) or by averaging (regression).

## Properties
### Why averaging helps
If each tree's prediction has variance $\sigma^2$ and pairs of trees have correlation $\rho$, the average of $B$ trees has variance
$$
\rho\,\sigma^2+\frac{1-\rho}{B}\,\sigma^2 .
$$
Adding trees removes the second term, but not the first. Bagging lowers the variance of deep, low-bias trees. Random feature selection lowers the correlation $\rho$ between them, which is why a forest beats plain bagging. Bias stays roughly that of one tree (see [[Bias-Variance Tradeoff]]).

### Out-of-bag (OOB) error
A given row is left out of a bootstrap sample with probability $(1-1/n)^n\to e^{-1}\approx0.368$. Each row is therefore out-of-bag for about a third of the trees, and predicting it with only those trees gives an almost free validation estimate (`oob_score=True`).

### Hyperparameters
- `n_estimators`: more trees are never worse, only slower.
- `max_features`: the main bias-correlation knob.
- Tree depth and leaf size: `max_depth`, `min_samples_leaf`.
- `class_weight`, for imbalanced data.

Forests are robust with default values and need no feature scaling.

### Interpretability
A forest is less interpretable than one tree; the course slides note that generalisation improves while interpretability drops. Impurity importances, permutation importance and partial-dependence plots recover some insight.

### Bagging versus boosting
<!-- ADDED: canonical, not in course sources -->
Bagging trains trees independently and averages them to cut variance. **Gradient boosting** (used in one course notebook) trains shallow trees sequentially, each fitted to the residual errors (gradients) of the current ensemble, which cuts bias. Boosting is often more accurate but more sensitive to its hyperparameters and to overfitting.

## Examples
With $B=100$ trees, $\sigma^2=1$ and correlation $\rho=0.3$, the ensemble variance is $0.3+0.7/100=0.307$, against $1$ for a single tree. Lowering $\rho$ to $0.1$ gives $0.109$. More trees cannot go below $\rho\sigma^2$, which is why decorrelating the trees matters.

```python
from sklearn.ensemble import RandomForestClassifier
rf = RandomForestClassifier(n_estimators=300, max_features="sqrt", oob_score=True,
                            class_weight="balanced", random_state=0).fit(X_train, y_train)
rf.oob_score_, rf.feature_importances_
```

## See also
[[Decision Tree]], [[Bias-Variance Tradeoff]], [[Cross-Validation]], [[Classification Metrics]]
