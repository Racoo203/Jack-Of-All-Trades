---
title: "ROC Curve and AUC"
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
source_ref: "TC2004B M4 slides (curva ROC y AUC); Fawcett, An introduction to ROC analysis, Pattern Recognition Letters 27 (2006); TC2034 deck 03 (curva ROC, AUC), notebooks AprendizajeSupervisado and DT_y_RF_con_ScikitLearn"
tags: [data-science-analysis, model-evaluation, metrics]
---

## Definition
Let a binary classifier output a score $s(x)$, larger meaning "more likely positive", and predict positive when $s(x)>t$. As the threshold $t$ sweeps from $+\infty$ to $-\infty$, the **ROC curve** (receiver operating characteristic) traces the points
$$
\big(\text{FPR}(t),\ \text{TPR}(t)\big)=\left(\frac{FP(t)}{N},\ \frac{TP(t)}{P}\right)
$$
from $(0,0)$ to $(1,1)$, where $P$ and $N$ are the numbers of actual positives and negatives (see [[Classification Metrics]]). The **AUC** is the area under this curve.

## Properties
### Reference points
- $(0,1)$ is a perfect classifier; AUC $=1$.
- The diagonal TPR $=$ FPR is a classifier that guesses at random; AUC $=0.5$.
- A curve below the diagonal means the scores are inverted; flipping them gives AUC $1-\text{AUC}$.

**Rule of thumb (TC2034 deck).** AUC $\ge0.9$ is an excellent classifier and AUC $\ge0.8$ a good one. This is a convention that depends on the field, not a theorem. The deck also says AUC "takes values between 0.5 and 1". That holds only for classifiers at least as good as chance. In general AUC lies in $[0,1]$, and values below $0.5$ mean inverted scores, as above.

### Probabilistic meaning of AUC
AUC equals the probability that a randomly chosen positive gets a higher score than a randomly chosen negative (ties counting $\tfrac12$):
$$
\text{AUC}=\Pr\big(s(X^+)>s(X^-)\big)=\frac{1}{PN}\sum_{i\in\text{pos}}\sum_{j\in\text{neg}}\Big(\mathbf 1[s_i>s_j]+\tfrac12\mathbf 1[s_i=s_j]\Big).
$$
*Proof sketch.* Sort all scores in decreasing order and lower the threshold one point at a time. Each negative passed moves the curve right by $1/N$; each positive passed moves it up by $1/P$. When the curve moves right past negative $j$, its height is the fraction of positives already passed, i.e. the fraction of positives scoring above $s_j$. The area of that vertical strip is $\frac1N\cdot\frac{\#\{i:s_i>s_j\}}{P}$; summing over negatives gives the double sum. (A tie moves the curve diagonally and contributes a triangle, hence $\tfrac12$.) This is the Mann-Whitney $U$ statistic divided by $PN$.

### Threshold-free and scale-free
AUC depends only on the *ranking* of the scores, so it is unchanged by any strictly increasing transformation of $s$ and does not require choosing a threshold. It measures ranking quality, not calibration: a model can have high AUC and badly calibrated probabilities.

### Choosing an operating point
The curve shows every achievable (FPR, TPR) pair; the deployed threshold is chosen afterwards from costs. A common default is the point maximising Youden's $J=\text{TPR}-\text{FPR}$, the point farthest above the diagonal.

### Imbalanced data and the precision-recall curve
FPR divides by $N$, so with very many negatives a large number of false positives is still a small FPR, and the ROC curve can look good while precision is poor. The **precision-recall curve** plots precision against recall over the same thresholds; its baseline is the positive rate $P/(P+N)$ rather than $0.5$, which makes it more informative under heavy imbalance. Its area is summarised by **average precision**.

### Multiclass
For $K$ classes, compute a one-vs-rest ROC curve per class and macro- or weighted-average the AUCs (`roc_auc_score(..., multi_class='ovr')`).
<!-- ADDED: canonical, not in course sources -->

## Examples
Positive scores $0.9, 0.8, 0.4$; negative scores $0.7, 0.3, 0.2$. Count the positive-negative pairs ranked correctly:
- $0.9$ beats all three negatives: $3$;
- $0.8$ beats $0.7, 0.3, 0.2$: $3$;
- $0.4$ beats $0.3, 0.2$ but not $0.7$: $2$.

AUC $=8/9\approx0.889$. Sweeping the threshold gives the ROC vertices $(0,0),(0,\tfrac13),(0,\tfrac23),(\tfrac13,\tfrac23),(\tfrac13,1),(\tfrac23,1),(1,1)$; the area under this staircase is $\tfrac13\cdot\tfrac23+\tfrac23\cdot1=\tfrac89$.

```python
from sklearn.metrics import roc_auc_score, roc_curve
roc_auc_score([1,1,1,0,0,0], [.9,.8,.4,.7,.3,.2])   # 0.888...
```

## See also
[[Classification Metrics]], [[Logistic Regression]], [[Cross-Validation]], [[Imbalanced Data Resampling]]
