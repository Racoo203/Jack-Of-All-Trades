---
title: "Categorical Encoding"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 3 - Modelacion y visualizacion"
unit: "Data Preparation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M3 slides (Metricas, Resampling y Encoding), notebooks SVClassifier and NNs; scikit-learn preprocessing guide"
tags: [data-science-analysis, data-preprocessing]
---

## Definition
**Categorical encoding** turns category labels into numbers that a model can use. Most models compute with numbers only.
- **Label (integer) encoding**: map each category to an integer $0,\dots,K-1$ (`LabelEncoder`, meant for the *target*).
- **Ordinal encoding**: integers that respect a known order (low $<$ medium $<$ high), for ordinal features (`OrdinalEncoder`).
- **One-hot encoding**: replace a feature with $K$ categories by $K$ binary indicator columns, exactly one of which is $1$ (`OneHotEncoder`, `pd.get_dummies`). For a target, `LabelBinarizer` does the same.

## Properties
### Why integers can mislead
Integer codes for a nominal feature invent an order and distances: a model sees "France = 2" as twice "Spain = 1", and linear models, [[k-Nearest Neighbors]], [[Support Vector Machine|SVMs]] and neural networks all use those distances. One-hot encoding avoids this, since every pair of categories is the same distance apart, $\sqrt2$. Tree models can split on integer codes without much harm, although one-hot encoding is still common there.

### The dummy-variable trap
The $K$ one-hot columns always sum to $1$, so together with an intercept they are perfectly collinear (see [[Multicollinearity]]). For unregularised linear and logistic regression, drop one column (`drop="first"`), which becomes the reference category. Regularised models and trees do not need this.

### High cardinality and unseen categories
One-hot encoding of a feature with thousands of levels creates thousands of sparse columns. Options:
- group rare levels into "Other";
- target (mean) encoding, fitted within cross-validation folds to avoid leakage;
- hashing;
- learned embeddings.

Fit the encoder on the training data and use `handle_unknown="ignore"` so that categories seen only in the test data do not crash the pipeline.

## Examples
Feature `colour` $\in\{\text{red},\text{white},\text{rosé}\}$:
- Label encoding (alphabetical): red $\to0$, rosé $\to1$, white $\to2$.
- One-hot: red $\to(1,0,0)$, rosé $\to(0,1,0)$, white $\to(0,0,1)$. With `drop="first"`: red $\to(0,0)$, rosé $\to(1,0)$, white $\to(0,1)$.

```python
from sklearn.preprocessing import OneHotEncoder, LabelEncoder
enc = OneHotEncoder(handle_unknown="ignore", sparse_output=False).fit(X_train[["colour"]])
y_codes = LabelEncoder().fit_transform(y)          # target labels -> 0..K-1
```

## See also
[[Types of Data]], [[Feature Engineering]], [[Data Scaling and Standardization]], [[Multicollinearity]], [[Logistic Regression]]
