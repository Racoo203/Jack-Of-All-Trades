---
title: "Model Calibration"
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
source_ref: "TC2004B syllabus week 5 (model calibration); Niculescu-Mizil and Caruana, Predicting Good Probabilities with Supervised Learning, ICML (2005); Platt (1999); Dal Pozzolo et al., Calibrating Probability with Undersampling for Unbalanced Classification, IEEE SSCI (2015); scikit-learn User Guide §1.16"
tags: [data-science-analysis, model-evaluation, probability-calibration]
---

## Definition
In the course (syllabus week 5, the Reto), **model calibration** covers two related tasks:
1. **Calibrating the model to the data**: adjusting the model's free settings (hyperparameters, and for simulation or physical models their parameters) until its outputs match observed data, judged on data not used to fit them.
2. **Probability calibration**: making a classifier's predicted probabilities match observed frequencies.

### Probability calibration
A probabilistic classifier that outputs $\hat p(x)\in[0,1]$ is **calibrated** if, among all cases that receive score $p$, a fraction $p$ are positive:
$$
\Pr\big(Y=1\mid\hat p(X)=p\big)=p\qquad\text{for all }p .
$$
**Model calibration** is the post-processing step that maps raw scores to calibrated probabilities, $\tilde p=c(\hat p)$, with a monotone map $c$ learned on data not used to train the model.

Calibration is separate from discrimination: [[ROC Curve and AUC]] depends only on the ranking of the scores, so a model can rank perfectly (AUC $=1$) and still be badly calibrated, and any strictly increasing $c$ leaves AUC unchanged.

## Properties
### Calibrating the model to the data
The model is fitted on training data and its settings are tuned by validated score, as in [[Hyperparameter Search]] with [[Cross-Validation]]. For a regression model like the Reto's energy model, the check is that predictions agree with held-out observations across the whole operating range: residuals centred on zero with no trend against the prediction or the inputs (a plot of observed vs predicted on the diagonal), not just a good overall $R^2$ or RMSE. A model that is systematically off in part of the range will mislead any optimisation run on it later (see [[Descriptive, Predictive and Prescriptive Analytics]]). The final check is on an untouched test set (see [[Train-Validation-Test Split]]).

### Measuring probability calibration
- **Reliability diagram**: bin the predictions, plot the mean predicted probability in each bin against the observed positive rate; a calibrated model lies on the diagonal. Points below the diagonal at high scores mean overconfidence.
- **Expected calibration error**: $\text{ECE}=\sum_b\frac{n_b}{n}\big\lvert\bar y_b-\bar p_b\big\rvert$ over the bins.
- **Brier score**: $\text{BS}=\frac1n\sum_i(\hat p_i-y_i)^2$, the mean squared error of the probabilities. It is a proper scoring rule (minimised in expectation by the true probability) and mixes calibration and discrimination. Murphy's decomposition separates them: $\text{BS}=\text{reliability}-\text{resolution}+\text{uncertainty}$, where reliability is the calibration error and resolution rewards spreading the predictions away from the base rate.
- **Log loss** (cross-entropy) is the other common proper score.

### Which models are calibrated
- [[Logistic Regression]] fitted by maximum likelihood with an intercept is calibrated on average: the score equation for the intercept is $\sum_i(y_i-\hat p_i)=0$, so the mean predicted probability equals the training positive rate. It is usually close to calibrated across bins too, if the model is well specified.
- [[Naive Bayes Classifier]] multiplies likelihoods as if the features were independent, which double-counts correlated evidence and pushes scores toward $0$ and $1$ (overconfident).
- [[Support Vector Machine]] decision values are distances to the margin, not probabilities (`SVC(probability=True)` applies Platt scaling internally).
- [[Random Forest]] averages votes of trees, so scores rarely reach $0$ or $1$ (underconfident near the extremes).
- Boosted trees and [[Fully-connected Neural Networks]] trained long can be overconfident.

### Calibration methods
- **Platt scaling**: fit $\tilde p=\sigma(a\,s+b)$ by logistic regression of the labels on the score $s$. Two parameters, so it needs little data, but it assumes a sigmoid-shaped distortion.
- **Isotonic regression**: fit the best non-decreasing step function from scores to labels (pool-adjacent-violators algorithm). It is more flexible but needs more data and can overfit with small calibration sets.

Both must be fitted on held-out data (a calibration split or cross-validation folds, as in scikit-learn's `CalibratedClassifierCV`); fitting on the training predictions just reproduces the training overfit.

### Calibration after resampling
[[Imbalanced Data Resampling]] changes the class prior the model sees, so its probabilities are biased toward the minority class. If negatives were undersampled with keep-rate $\beta$, the odds seen in training are the true odds divided by $\beta$, so the correction is
$$
p=\frac{\beta\,p_s}{\beta\,p_s-p_s+1},
$$
where $p_s$ is the probability from the model trained on the resampled data. Derivation: $\frac{p_s}{1-p_s}=\frac1\beta\cdot\frac{p}{1-p}$; solving for $p$ gives the formula.
<!-- ADDED: canonical, not in course sources -->

### When it matters
Calibration matters whenever probabilities are used as probabilities: expected-cost decisions and thresholds chosen from costs, risk scores, combining models, or a prescriptive step that optimises an expected value (see [[Descriptive, Predictive and Prescriptive Analytics]]). It does not matter if only the ranking is used.

## Examples
Four predictions $\hat p=(0.9,0.8,0.3,0.6)$ with outcomes $y=(1,1,0,0)$: Brier score $=\frac{0.01+0.04+0.09+0.36}{4}=0.125$. The case predicted at $0.6$ is negative and contributes most of the error.

Undersampling correction: with negatives kept at $\beta=0.1$, a resampled-model probability $p_s=0.5$ corresponds to $p=\frac{0.05}{0.05-0.5+1}=\frac{0.05}{0.55}\approx0.091$.

```python
from sklearn.calibration import CalibratedClassifierCV, calibration_curve
cal = CalibratedClassifierCV(RandomForestClassifier(), method='isotonic', cv=5)
cal.fit(X_tr, y_tr)
frac_pos, mean_pred = calibration_curve(y_te, cal.predict_proba(X_te)[:, 1], n_bins=10)
```

## See also
[[ROC Curve and AUC]], [[Classification Metrics]], [[Logistic Regression]], [[Imbalanced Data Resampling]], [[Cross-Validation]], [[Hyperparameter Search]]
