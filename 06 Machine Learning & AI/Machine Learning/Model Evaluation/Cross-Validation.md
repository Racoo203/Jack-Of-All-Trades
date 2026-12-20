---
title: "Cross-Validation"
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
source_ref: "TC2004B M4 slides (validacion cruzada, k-fold); notebooks SVClassifier and NNs (cv=5); Hastie, Tibshirani and Friedman, ESL (2e) §7.10"
tags: [data-science-analysis, model-evaluation, validation]
---

## Definition
**$k$-fold cross-validation** estimates the generalisation error of a modelling procedure by reusing the data:
1. Split the (training) data into $k$ folds of nearly equal size.
2. For $i=1,\dots,k$: fit the model on the other $k-1$ folds and compute the error $E_i$ on fold $i$.
3. Report $\text{CV}_k=\frac1k\sum_{i=1}^k E_i$, usually with the standard deviation of the $E_i$.

Every observation is used for validation exactly once and for training $k-1$ times. Typical choices are $k=5$ (the course default, `cv=5`) or $k=10$.

## Properties
### Variants
- **Stratified $k$-fold**: each fold keeps the class proportions of the full data; the default for classifiers in scikit-learn and the right choice for imbalanced classes.
- **Leave-one-out (LOO)**: $k=n$. Nearly unbiased because each fit uses $n-1$ points, but costs $n$ fits and has high variance, since the $n$ training sets are almost identical and their errors are strongly correlated. For least-squares linear regression LOO has a closed form, $\text{CV}_{(n)}=\frac1n\sum_i\big(\frac{y_i-\hat y_i}{1-h_{ii}}\big)^2$ with $h_{ii}$ the leverage.
- **Repeated $k$-fold**: repeat with different random partitions and average, to reduce the dependence on one partition.
- **Group $k$-fold**: all rows of the same subject stay in the same fold, when rows are not independent.
- **Time series**: folds must respect time order (rolling or expanding window); see [[Time Series Cross-Validation]].

### Bias and variance of the estimate
Each model is trained on a fraction $(k-1)/k$ of the data, so if the learning curve is still rising the CV error is slightly pessimistic (biased upward). Larger $k$ reduces this bias but increases cost and, beyond some point, variance. $k=5$ or $10$ is the usual compromise (ESL §7.10).
<!-- ADDED: canonical, not in course sources -->

### What CV estimates
CV evaluates a *procedure* (preprocessing, model family and hyperparameters), not one fitted model. After choosing the procedure, it is refitted on all the training data. All data-dependent preprocessing must be refitted inside each fold (a `Pipeline`), otherwise information leaks from the validation fold; see [[Train-Validation-Test Split]].

### CV for model selection
Computing $\text{CV}_k$ for each candidate hyperparameter and choosing the minimum is the basis of grid and random search; see [[Hyperparameter Search]]. The CV score of the winning candidate is then optimistically biased, which is why a separate test set or nested CV is needed for the final estimate. The **one-standard-error rule** picks the simplest model whose CV error is within one standard error of the best.

## Examples
```python
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
pipe = make_pipeline(StandardScaler(), SVC(C=1.0))
scores = cross_val_score(pipe, X_tr, y_tr, scoring='f1_macro',
                         cv=StratifiedKFold(5, shuffle=True, random_state=0))
scores.mean(), scores.std()
```
With $n=1000$ and $k=5$, each of the 5 fits trains on 800 rows and validates on 200.

## See also
[[Train-Validation-Test Split]], [[Hyperparameter Search]], [[Bias-Variance Tradeoff]], [[Classification Metrics]], [[Time Series Cross-Validation]]
