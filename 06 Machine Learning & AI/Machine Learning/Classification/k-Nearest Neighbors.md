---
title: "k-Nearest Neighbors"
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
source_ref: "TC2004B M2 slides (Transformacion de datos: why normalise for KNN), M3 slides (Class4 Classifiers: KNN; recommender systems); Cover and Hart (1967)"
tags: [data-science-analysis, classification, instance-based-learning]
---

## Definition
**k-nearest neighbours (k-NN)** stores the training set and, for a query point $x$, finds the $k$ training points closest to it under a metric $d$ (usually Euclidean; see [[Distance and Similarity Measures in Data Science]]). Then:
- **classification** predicts the majority class among those $k$ (optionally weighting each vote by $1/d$);
- **regression** predicts the mean of their targets.

There is no training phase: k-NN is a "lazy", non-parametric learner.

## Properties
### Choosing $k$
- $k=1$ fits the training data perfectly and has a jagged boundary: high variance.
- A large $k$ smooths the boundary towards the majority class: high bias.

Choose $k$ by [[Cross-Validation]]. An odd $k$ avoids ties in binary problems. See [[Bias-Variance Tradeoff]].

### Scaling is mandatory
Distances add up squared differences across features, so a feature measured in thousands swamps one measured in units. The M2 slides use this as the main reason to normalise. Standardise or min-max scale first ([[Data Scaling and Standardization]]), and fit the scaler on training data only.

### The curse of dimensionality
In many dimensions, distances concentrate: the nearest and farthest neighbours end up almost equally far, so "near" stops meaning "similar". k-NN works best with few, relevant features, or after dimension reduction (see [[Principal Component Analysis]]).

### Cost
Prediction costs $O(np)$ per query by brute force. KD-trees or ball trees speed it up in low dimensions, and approximate search helps in high dimensions (see [[Approximate Nearest Neighbor Search]]). Memory grows with $n$.

### Uses beyond classification
k-NN imputation ([[Missing Data Handling]]), the neighbour structure inside SMOTE ([[Imbalanced Data Resampling]]), and item- or user-based [[Recommender Systems]].

## Examples
Training points: class A at $(1,1)$ and $(2,1)$; class B at $(4,4)$ and $(5,5)$. Query $(2.5,2)$. The distances are $1.80$, $1.12$, $2.50$ and $3.91$.
- $k=1$: the nearest point is $(2,1)$, so the prediction is A.
- $k=3$: the three nearest are A, A and B, so the prediction is A.

**Why scaling matters.** Take income in pesos and age in years. A gap of \$1,000 in income outweighs a gap of 40 years in age, so unscaled k-NN ignores age entirely.

## See also
[[Distance and Similarity Measures in Data Science]], [[Data Scaling and Standardization]], [[Cross-Validation]], [[Recommender Systems]], [[Approximate Nearest Neighbor Search]], [[Bias-Variance Tradeoff]]
