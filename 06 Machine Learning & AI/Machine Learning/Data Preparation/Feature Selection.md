---
title: "Feature Selection"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 2 - Adquisicion y preparacion de datos"
unit: "Data Preparation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B syllabus weeks 2 and 5 (seleccion de variables, feature selection); M3 Activity 4 (forward and backward elimination for multivariate regression); M4 Decision Tree slides (trees ignore irrelevant features); Guyon and Elisseeff, An Introduction to Variable and Feature Selection, JMLR 3 (2003); Ambroise and McLachlan, PNAS 99 (2002)"
tags: [data-science-analysis, data-preparation, feature-selection]
---

## Definition
**Feature selection** chooses a subset $S\subseteq\{1,\dots,p\}$ of the input variables and trains the model on $X_S$ only. It differs from **feature extraction** (e.g. [[Principal Component Analysis]]), which builds new variables as combinations of all the originals. The goals are:
- better generalisation, by removing noisy or redundant inputs (lower variance; see [[Bias-Variance Tradeoff]]);
- interpretability: fewer variables to explain;
- lower cost of collecting data, training and prediction.

There are $2^p$ subsets, so exhaustive search is infeasible beyond a few dozen features; practical methods fall into three families.

## Properties
### Filter methods
Score each feature independently of the final model and keep the top $k$ or those above a threshold:
- variance threshold (drop near-constant columns);
- absolute [[Pearson Correlation Coefficient]] with the target (regression) or with other features (drop one of each highly correlated pair, see [[Multicollinearity]]);
- the ANOVA $F$ statistic (numerical feature, categorical target; see [[One-Way ANOVA]]) or the $\chi^2$ statistic (categorical feature and target);
- mutual information, which also captures non-linear dependence.

They are fast and model-agnostic, but univariate scores miss features that matter only jointly (in an XOR pattern neither feature alone is correlated with the target).

### Wrapper methods
Search over subsets, scoring each by the model's validated performance:
- **forward selection**: start empty and add the feature that most improves the score until nothing helps;
- **backward elimination**: start with all features and remove the least useful one at a time; with regression this is the significance-driven remove-and-refit loop used in the course's multivariate regression activity;
- **recursive feature elimination (RFE)**: fit, drop the features with the smallest coefficients or importances, refit.

Greedy forward or backward search needs $O(p^2)$ fits rather than $2^p$, but is not guaranteed to find the best subset. For regression, the stopping rule should be a criterion such as adjusted $R^2$, AIC or BIC rather than raw $R^2$, which never falls when a variable is added (see [[Model Selection Criteria for Regression]]).

### Embedded methods
Selection happens while fitting:
- the lasso sets coefficients exactly to zero (see [[Regularization]]);
- trees choose split variables, so irrelevant features are mostly ignored automatically (the course's decision-tree slides list this as an advantage); [[Random Forest]] gives impurity-based importances.

Impurity importances are biased toward continuous and high-cardinality features. **Permutation importance**, the drop in validation score when one column is shuffled, is the less biased check. Correlated features share importance, so each can look unimportant on its own.

### Selection must be inside the validation loop
Choosing features with the whole data set and then cross-validating the model on those features leaks the labels of the validation folds into the choice. The CV score is then optimistically biased, sometimes enormously (Ambroise and McLachlan, 2002). The selector belongs in a `Pipeline` that is refitted in every fold (see [[Cross-Validation]], [[Train-Validation-Test Split]]).

## Examples
A simulation run for this note: $n=50$ samples, $p=5000$ pure-noise features, balanced random labels, so no feature carries any information and the true accuracy is $50\%$.
- Choose the 20 features with the largest ANOVA $F$ on all 50 rows, then run 5-fold CV of a logistic regression: mean accuracy $\approx0.95$ over 20 repetitions.
- Put the same selector inside the CV pipeline: mean accuracy $\approx0.51$, the honest answer.

```python
from sklearn.pipeline import make_pipeline
from sklearn.feature_selection import SelectKBest, f_classif, RFE
pipe = make_pipeline(SelectKBest(f_classif, k=20), LogisticRegression())
cross_val_score(pipe, X, y, cv=5)          # selection refitted in each fold
```

## See also
[[Feature Engineering]], [[Regularization]], [[Model Selection Criteria for Regression]], [[Principal Component Analysis]], [[Random Forest]], [[Cross-Validation]], [[Multicollinearity]]
