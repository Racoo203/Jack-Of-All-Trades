---
title: "Machine Learning Problem Definition"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 1"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
A **problem definition** is a short written contract, agreed before any modelling, that turns a business question into a learnable one. It fixes four things:

1. **Unit of prediction**: what one row represents (a member, a member-month, an image).
2. **Target**: the quantity $y$ to predict, with the date on which it becomes known.
3. **Decision**: who acts on $\hat y$, and what they do differently because of it.
4. **Success criterion**: a metric, a threshold and a baseline to beat.

## Properties
### The target determines the task
| Target $y$ | Task | Typical metrics |
|---|---|---|
| a label from a finite set | classification | F1, recall at fixed precision, AUC |
| a real number | regression | MAE, RMSE |
| future values of a series | forecasting | MASE, sMAPE |
| a box or mask in an image | computer vision | IoU, mAP |
| a label or span in text | natural language processing | F1, exact match |

All five are usually [[Supervised Learning]]. If no $y$ can be observed, the problem is not yet in this table and may belong to [[Unsupervised Learning]].

### The metric should follow the cost of errors
If a false negative costs $c_{FN}$ and a false positive costs $c_{FP}$, and the model outputs a calibrated probability $p$, acting is worthwhile when $p\,c_{FN} > (1-p)\,c_{FP}$, that is when

$$
p > \frac{c_{FP}}{c_{FP}+c_{FN}} .
$$

So the threshold $0.5$ is only right when both errors cost the same. Accuracy hides this, and it also flatters a model on imbalanced classes. See [[Classification Metrics]] and [[Model Calibration]].

### Failure modes
- **Leakage**: a feature that is only filled in after the outcome is known. The date attached to the target is what exposes it.
- **No decision**: a good prediction that changes nobody's action has no value.
- **No baseline**: without "predict the majority class" or "repeat last week", a score cannot be judged.

## Examples
A gym wants to retain members. "Predict churn" is too vague. A usable version is: *for each active member on the 1st of the month, predict whether they cancel within 60 days; the front desk calls the 50 highest scores; success is at least twice the cancellation rate of 50 members picked at random.*

- Unit: member-month. Task: binary classification. Metric: precision among the top 50 (lift $\ge 2$).
- If a missed cancellation costs 90 and a wasted call costs 10, the break-even probability is $10/(10+90)=0.1$.
- "Reason for cancellation" must be excluded as a feature: it exists only for members who already left.

## See also
[[CRISP-DM]], [[Machine Learning]], [[Supervised Learning]], [[Classification Metrics]], [[Data Ingestion for Machine Learning]], [[Azure Machine Learning Workspace and Compute]], [[Model Dashboards]], [[Business Case]]
