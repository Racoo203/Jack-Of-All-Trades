---
title: "Imbalanced Data Resampling"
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
source_ref: "TC2004B M3 slides (Metricas, Resampling y Encoding), notebook SVClassifier (wine red vs white, RandomUnderSampler, ADASYN), Actividad DTs, Resampling y Encoding; Chawla et al., SMOTE (2002); He et al., ADASYN (2008)"
tags: [data-science-analysis, data-preprocessing, imbalanced-data]
---

## Definition
A classification dataset is **imbalanced** when one class is much rarer than the others (fraud, disease, defects). Models then favour the majority class, and accuracy becomes misleading (see [[Classification Metrics]]). **Resampling** changes the training set's class proportions:
- **Random undersampling**: drop majority-class rows at random until the classes are balanced.
- **Random oversampling**: duplicate minority-class rows.
- **SMOTE**: create synthetic minority points by interpolating between a minority point $x_i$ and one of its $k$ nearest minority neighbours $x_{nn}$:
$$
x_{\text{new}}=x_i+\lambda\,(x_{nn}-x_i),\qquad \lambda\sim U(0,1).
$$
- **ADASYN**: like SMOTE, but generates more synthetic points around minority points that are hard to learn, those with many majority neighbours.

The alternative that does not resample is **class weighting**: weight each class's loss inversely to its frequency (`class_weight="balanced"` in scikit-learn).

## Properties
### Trade-offs (course slides)
- **Undersampling** removes information, leaving less training data. Removing redundant majority points can still help.
- **Oversampling** adds information that is not real. Duplicates encourage overfitting, and synthetic points can shift the distribution or fall into the majority region.
- **Re-weighting** is better than nothing, but the information still favours one outcome.

The slides' verdict: always some problem. Compare options by a metric that respects the minority class (recall, F1, the PR curve).

### Resample the training set only
Resampling before the split leaks copies or interpolations of test points into training and inflates every metric. Split first, then resample the training folds. `imblearn.pipeline.Pipeline` does this inside [[Cross-Validation]]. Validation and test sets keep the true class proportions, since that is what deployment will see.

### Thresholds as an alternative
<!-- ADDED: canonical, not in course sources -->
For probabilistic classifiers, moving the decision threshold away from $0.5$ often achieves what resampling does, without changing the data. Choose the threshold on validation data for the desired precision-recall balance (see [[ROC Curve and AUC]]).

## Examples
**Course notebook (wine type, red is the minority class).** A degree-2 polynomial-kernel [[Support Vector Machine|SVM]] was trained after each resampling and scored on the untouched test set for the red class:

| Training data | Precision | Recall | F1 |
|---|---|---|---|
| Random undersampling | 0.751 | 0.891 | 0.815 |
| ADASYN oversampling | 0.611 | 0.975 | 0.751 |

ADASYN found almost every red wine but raised many false alarms. Undersampling gave the better F1 here. Which one is "better" depends on the relative cost of the two errors.

```python
from imblearn.under_sampling import RandomUnderSampler
from imblearn.over_sampling import ADASYN, SMOTE
X_u, y_u = RandomUnderSampler(random_state=42).fit_resample(X_train, y_train)
X_o, y_o = ADASYN(random_state=42).fit_resample(X_train, y_train)
```

## See also
[[Classification Metrics]], [[ROC Curve and AUC]], [[Train-Validation-Test Split]], [[Cross-Validation]], [[k-Nearest Neighbors]]
