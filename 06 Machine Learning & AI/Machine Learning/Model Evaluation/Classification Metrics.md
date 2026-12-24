---
title: "Classification Metrics"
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
source_ref: "TC2004B M3 slides (Metricas, Resampling y Encoding: matriz de confusion, precision, recall, F1) and M4 slides (metricas, promedios); notebook SVClassifier (classification_report); scikit-learn User Guide §3.4; TC2034 deck 03 (métricas de evaluación), notebook DT_y_RF_con_ScikitLearn"
tags: [data-science-analysis, model-evaluation, metrics]
---

## Definition
For a binary classifier with a designated **positive** class, the **confusion matrix** counts the four outcomes on a test set:

| | predicted positive | predicted negative |
|---|---|---|
| actual positive | TP (true positive) | FN (false negative) |
| actual negative | FP (false positive) | TN (true negative) |

The usual metrics are ratios of these counts:
$$
\begin{aligned}
\text{Accuracy}&=\frac{TP+TN}{TP+TN+FP+FN}, &
\text{Precision}&=\frac{TP}{TP+FP},\\
\text{Recall (sensitivity, TPR)}&=\frac{TP}{TP+FN}, &
\text{Specificity (TNR)}&=\frac{TN}{TN+FP},\\
F_1&=\frac{2\,\text{Precision}\cdot\text{Recall}}{\text{Precision}+\text{Recall}}=\frac{2TP}{2TP+FP+FN}, &
\text{FPR}&=1-\text{Specificity}.
\end{aligned}
$$

## Properties
### What each metric answers
- **Precision**: of the cases flagged positive, what fraction really are? It matters when false alarms are costly (spam filter).
- **Recall**: of the real positives, what fraction did we catch? It matters when misses are costly (disease screening, fraud).
- **Specificity**: of the real negatives, what fraction did we leave alone?
- **Accuracy** weights every error equally, so with imbalanced classes it is dominated by the majority class: predicting "negative" always on data with 5% positives scores 95%.

### $F_1$ is the harmonic mean
$F_1=\left(\tfrac12\left(\tfrac1P+\tfrac1R\right)\right)^{-1}$. The harmonic mean is pulled toward the smaller of the two, so $F_1$ is high only when precision *and* recall are high. Substituting $P=TP/(TP+FP)$ and $R=TP/(TP+FN)$ gives $\frac{2TP}{2TP+FP+FN}$; TN does not appear, which is why $F_1$ is insensitive to a large pool of easy negatives. The weighted version $F_\beta=\frac{(1+\beta^2)PR}{\beta^2P+R}$ treats recall as $\beta$ times as important as precision.

> [!warning] Course deck (TC2034)
> The metrics slide calls $F_1$ "a kind of geometric mean of precision and recall". It is the harmonic mean, as shown above. For $P=0.9$ and $R=0.1$, the geometric mean is $0.30$ but $F_1=0.18$.

### $F_1$ and the Jaccard index
The **Jaccard index** of the predicted-positive and actual-positive sets is $J=\frac{TP}{TP+FP+FN}$. $F_1$ is the **Dice coefficient** of the same two sets, not the Jaccard index. They are monotonically related: from $F_1=\frac{2TP}{2TP+FP+FN}$,
$$
J=\frac{F_1}{2-F_1},\qquad F_1=\frac{2J}{1+J},
$$
so they rank classifiers identically but have different values ($J\le F_1$).
<!-- CORRECTED: original said "F1 Score (o Jaccard Index)" (M3 slides, Metricas, Resampling y Encoding); changed because F1 is the Dice coefficient, J = F1/(2 - F1), and the two coincide only at 0 and 1. -->

### Precision-recall trade-off
Most classifiers output a score and predict positive above a threshold $t$. Raising $t$ usually raises precision and lowers recall; lowering it does the opposite. The full trade-off over all thresholds is the subject of [[ROC Curve and AUC]] and the precision-recall curve.

### Multiclass averaging
With $K$ classes, each class in turn is treated as positive (one-vs-rest) to get per-class precision, recall and $F_1$. They are combined by
- **macro** average: the plain mean over classes, so every class counts equally (the course's `scoring='f1_macro'`);
- **weighted** average: the mean weighted by each class's support;
- **micro** average: pool the TP, FP, FN counts over classes first, then compute the metric. For single-label multiclass problems micro-precision = micro-recall = micro-$F_1$ = accuracy, because every error is one FP for some class and one FN for another.

Macro averaging is the right choice when minority classes matter, as in the course's wine-quality and weather notebooks.

## Examples
Screening 1000 cases with 50 actual positives: TP $=40$, FN $=10$, FP $=20$, TN $=930$.
- Accuracy $=970/1000=0.97$.
- Precision $=40/60\approx0.667$; recall $=40/50=0.8$; specificity $=930/950\approx0.979$.
- $F_1=\frac{80}{80+20+10}\approx0.727$; Jaccard $=40/70\approx0.571=0.727/(2-0.727)$.

Accuracy looks excellent, yet one in three alarms is false and one in five positives is missed; precision and recall expose that.

In the course SVC notebook (wine quality, "red" class), undersampling gave precision $0.751$, recall $0.891$, $F_1\approx0.815$, while ADASYN oversampling gave precision $0.611$, recall $0.975$, $F_1\approx0.751$: more recall bought with a larger loss of precision. See [[Imbalanced Data Resampling]].

## See also
[[ROC Curve and AUC]], [[Cross-Validation]], [[Imbalanced Data Resampling]], [[Train-Validation-Test Split]], [[Logistic Regression]], [[Fairness Metrics]]
