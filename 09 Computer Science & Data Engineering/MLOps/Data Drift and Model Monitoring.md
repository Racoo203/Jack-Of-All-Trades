---
title: "Data Drift and Model Monitoring"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps)"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Gama et al., A Survey on Concept Drift Adaptation (ACM Computing Surveys 46, 2014)"
tags: [mlops, monitoring]
---
## Definition
A model learns from the distribution $P(X,Y)$ of its training data. **Drift** is the change of that distribution in production. Writing $P(X,Y)=P(X)\,P(Y\mid X)$ separates two kinds:

- **Data drift** (covariate shift): $P(X)$ changes and $P(Y\mid X)$ does not. The members are now younger, but each profile still cancels at the same rate.
- **Concept drift**: $P(Y\mid X)$ changes. After a price increase, the same profile cancels more.

With $P(X,Y)=P(Y)\,P(X\mid Y)$ there is also **label shift**: the proportion of each class changes and $P(X\mid Y)$ does not.

**Monitoring** is measuring in production what can reveal these changes, and also ordinary faults.

## Properties
### Three levels
| What | Examples | Available |
|---|---|---|
| Service | errors, latency, volume | at once |
| Data and predictions | missing values, ranges, distribution of $X$ and of $\hat y$ | at once |
| Performance | AUC, precision, calibration | when the truth arrives |

The truth can take a while: in the churn problem, 60 days. Meanwhile only the first two levels are available, and they are *indirect* signals. Concept drift can leave $X$ and $\hat y$ intact, and only the truth reveals it.

Data drift does not always do harm: if it occurs where the model is right, performance does not change. That is why it is a reason to look, and not to retrain automatically.

### Population Stability Index
Divide a variable into $B$ bins, with proportions $p_i$ in training and $q_i$ in production:
$$
\mathrm{PSI}=\sum_{i=1}^{B}(q_i-p_i)\ln\frac{q_i}{p_i}.
$$
- It is never negative: $q_i-p_i$ and $\ln(q_i/p_i)$ have the same sign.
- It is the sum of the [[KL-divergence]] in both directions: $\sum q_i\ln\frac{q_i}{p_i}+\sum p_i\ln\frac{p_i}{q_i}$.
- An empty bin makes it infinite. Join bins, or add a small quantity.

The usual rule is: below 0.1, stable; from 0.1 to 0.25, look; above 0.25, large change. It is a convention and it ignores the sample size. **Without any drift**, a sample of $n$ against fixed proportions gives on average
$$
\mathbb E[\mathrm{PSI}]\approx\frac{B-1}{n},
$$
because $n\,\mathrm{PSI}\approx\sum n(q_i-p_i)^2/p_i$, the statistic of the [[Chi-Square Goodness-of-Fit Test]], with mean $B-1$. With $B=10$ and $n=200$ that is 0.045, and 5% of the samples pass 0.087 by chance.

### Hypothesis tests and large samples
The two-sample Kolmogorov-Smirnov test compares $D=\sup_x\lvert F_1(x)-F_2(x)\rvert$ with approximately $1.36\sqrt{\tfrac1{n}+\tfrac1{m}}$ at 5%. With 1000 cases on each side the limit is 0.061; with a million, 0.0019. With a lot of data *any* difference is significant, even if it does not matter. So alarms look at the size of the change and not only at the $p$-value.

Testing 100 variables a day at 5% also gives about 5 false alarms daily. Alarms that are always ringing stop being read.

### What to do when it rings
1. **Is it a fault?** A column that changed units or arrives empty is more common than a change in the world.
2. **Does it affect performance?** Label a recent sample if the truth takes too long.
3. **Data drift**: retrain with recent data, or give more weight to cases similar to the present ones.
4. **Concept drift**: the old data now teach something false. Retrain with a recent window, or rethink the variables.

### The model changes its own data
If the front desk calls members with high risk and some stay, those cases appear as "did not cancel", and the model seems to have been wrong. Leaving a small random group without the action allows measuring both the model and the effect of the calls.

## Examples
Monthly visits in four bins, 25% each in training. In production: 40%, 30%, 20%, 10%.

| Bin | $p$ | $q$ | $(q-p)\ln(q/p)$ |
|---|---|---|---|
| 0-1 visits | 0.25 | 0.40 | 0.0705 |
| 2-4 | 0.25 | 0.30 | 0.0091 |
| 5-9 | 0.25 | 0.20 | 0.0112 |
| 10 or more | 0.25 | 0.10 | 0.1374 |

$\mathrm{PSI}=0.228$: worth looking at. The largest contribution comes from the members who went most, who are now fewer. The first question is whether a turnstile stopped working.

## See also
[[Model Deployment Strategies]], [[CI-CD for Machine Learning]], [[KL-divergence]], [[Chi-Square Goodness-of-Fit Test]], [[Responsible AI Dashboard]], [[Model Dashboards]], [[Classification Metrics]], [[LLM Observability]]
