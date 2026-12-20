---
title: "Train-Validation-Test Split"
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
source_ref: "TC2004B M4 slides (Evaluacion de modelos; particion de datos); notebooks SVClassifier and NNs (train_test_split); Hastie, Tibshirani and Friedman, ESL (2e) §7.2; TC2035 deck 04 Entrenamiento de redes neuronales (partición 60/20/20 vs 98/1/1)"
tags: [data-science-analysis, model-evaluation, validation]
---

## Definition
A **train-validation-test split** partitions the available labelled data into three disjoint sets:
- **training set**: used to fit the model's parameters;
- **validation set**: used to compare models and choose hyperparameters (see [[Hyperparameter Search]]);
- **test set**: used once, at the end, to estimate the error of the chosen model on unseen data.

The **hold-out** method is the two-way version (train/test), typically 70/30 or 80/20. With a validation set a common split is 60/20/20. When data are scarce, the validation set is replaced by [[Cross-Validation]] on the training set.

## Properties
### Why the test set must stay unseen
The training error of a fitted model is an optimistic estimate of its generalisation error, because the parameters were chosen to fit those very points. The same happens one level up: if the test set is used to choose among many models or hyperparameters, the best score among them is biased upward (the winner is partly the one that got lucky on that sample). Keeping the test set out of every decision keeps its error an unbiased estimate for the final model.

### Data leakage
Every step learned from data (scaling statistics, imputation values, encodings, feature selection, resampling) must be fitted on the training set only and then *applied* to validation and test data. Fitting a scaler on the whole data set before splitting leaks information about the test distribution into training. In scikit-learn a `Pipeline` passed to the split or CV routine enforces this. See [[Data Scaling and Standardization]], [[Missing Data Handling]] and [[Imbalanced Data Resampling]] (resample only the training fold).

### Stratification
With imbalanced classes a random split can leave the test set with very few minority cases. A **stratified** split keeps the class proportions equal in every part (`train_test_split(..., stratify=y)`).

### Temporal data
For time series a random split leaks the future into the past. The split must respect time order: train on the earlier period, test on the later one (see [[Time Series Cross-Validation]]).

### Split proportions and data size (TC2035)
The proportions should depend on how much data there is. With a few thousand examples, 60/20/20 is typical. With millions, as in deep learning, 98/1/1 is enough: 1% of $10^6$ is $10{,}000$ examples, and that gives test accuracy a standard error of about $\sqrt{0.8\cdot0.2/10^4}=0.004$. Every extra example then goes to training. What matters for the validation and test sets is their absolute size, not their share.

### Variance of the hold-out estimate
A single hold-out split gives one number whose value depends on which points fell in the test set. With $n_{\text{test}}$ test points and true accuracy $a$, the test accuracy has standard error $\sqrt{a(1-a)/n_{\text{test}}}$; for $a=0.8$ and $n_{\text{test}}=200$ that is about $0.028$. [[Cross-Validation]] reduces this variance by averaging over several splits.

## Examples
The course notebooks split with
```python
from sklearn.model_selection import train_test_split
X_tr, X_te, y_tr, y_te = train_test_split(X, y, test_size=0.2,
                                          stratify=y, random_state=42)
```
then tune on `X_tr` with cross-validation and report the score on `X_te` once.

## See also
[[Cross-Validation]], [[Hyperparameter Search]], [[Bias-Variance Tradeoff]], [[Classification Metrics]], [[Machine Learning Problem Definition]]
