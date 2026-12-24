---
title: "Fairness Metrics"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Actividad 3, Definicion de Modelo de Justicia"
unit: "Model Evaluation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B fairness activity (outline); Hardt, Price and Srebro, Equality of Opportunity in Supervised Learning (NeurIPS 2016); Chouldechova, Fair Prediction with Disparate Impact (Big Data, 2017)"
tags: [machine-learning, fairness, metrics]
---
## Definition
Let $A$ be the group, $Y$ the real result and $\hat Y$ the decision of the model, where $\hat Y=1$ is the favourable one. The usual group criteria are:

| Criterion | Requires to be equal between groups | In words |
|---|---|---|
| **Demographic parity** | $P(\hat Y=1\mid A)$ | the same share is selected |
| **Equal opportunity** | $P(\hat Y=1\mid Y=1,A)$, the TPR | those who deserve it have the same chance |
| **Equalised odds** | TPR and also FPR | the same errors of both kinds |
| **Predictive parity** | $P(Y=1\mid\hat Y=1,A)$, the PPV | being selected means the same |

It is reported as a difference, or as a ratio between the group with the lowest and the highest rate. A ratio below 0.8 in the selection is a sign of alarm in American employment practice (*four-fifths rule*). It is a rule of thumb, and not a proof.

## Properties
### They are not compatible with each other
Let $p_a=P(Y=1\mid A=a)$ be the **base rate**.

**Theorem 1.** If the base rates differ and equalised odds holds, demographic parity holds only if TPR = FPR, that is, if the model does not distinguish.
*Proof.* $P(\hat Y=1\mid A=a)=\mathrm{TPR}\,p_a+\mathrm{FPR}\,(1-p_a)$. Subtracting two groups with the same TPR and FPR leaves $(p_a-p_b)(\mathrm{TPR}-\mathrm{FPR})$, which is zero only if TPR = FPR. $\blacksquare$

**Theorem 2** (Chouldechova). If the base rates differ, predictive parity and equalised odds cannot hold together, except if there are no false positives or nothing true is detected.
*Proof.* In a group with base rate $p$, by Bayes, $\mathrm{PPV}=\frac{\mathrm{TPR}\,p}{\mathrm{TPR}\,p+\mathrm{FPR}(1-p)}$. Solving,
$$
\mathrm{FPR}=\frac{p}{1-p}\cdot\frac{1-\mathrm{PPV}}{\mathrm{PPV}}\cdot\mathrm{TPR}.
$$
If PPV and TPR are equal in both groups, with $\mathrm{PPV}<1$ and $\mathrm{TPR}>0$, FPR is proportional to $\frac p{1-p}$, which is strictly increasing. With different $p$ it is different. $\blacksquare$

So "the model is fair" says nothing without naming the criterion. Two people can measure the same model and both be right.

### How to choose
- Is the label reliable? If it carries injustice from the past, criteria that use $Y$ reproduce it. **Demographic parity** does not use it.
- Is a benefit distributed (a scholarship)? The harm is to deny it to whoever deserves it: **equal opportunity**.
- Is it a punishment or a burden? The harm is the false positive: look at the **FPR**.
- Will someone interpret the score? It must mean the same in each group: **predictive parity**, or calibration by group ([[Model Calibration]]).

### Small groups
A difference in rates needs an interval ([[Z-Test for Proportions]]). With 20 people in a group, a TPR of 0.80 against 0.70 is compatible with no difference. And comparing many crossed groups will find some difference by chance.

### What they do not see
They compare averages of groups. **Individual fairness** requires similar people to receive similar decisions, which needs a definition of "similar". And none of them says whether the system should exist.

## Examples
Two groups of 100 people. The model has the same quality in both, TPR 0.8 and FPR 0.2:

| | Group A | Group B |
|---|---|---|
| Really positive | 40 | 20 |
| TP, FP | 32, 12 | 16, 16 |
| Selected | 44% | 32% |
| TPR | 0.80 | 0.80 |
| FPR | 0.20 | 0.20 |
| PPV | 0.73 | 0.50 |

- **Equalised odds**: yes.
- **Demographic parity**: no. The ratio is $32/44=0.73$, below 0.8.
- **Predictive parity**: no. Half of those selected from B are mistakes, against a quarter in A.

Check with Theorem 2 in B: $\frac{0.2}{0.8}\cdot\frac{0.5}{0.5}\cdot0.8=0.2$.

```python
def by_group(df):                       # columns: group, y, pred
    return df.groupby("group").apply(lambda g: pd.Series({
        "selected": g["pred"].mean(),
        "tpr": g.loc[g["y"] == 1, "pred"].mean(),
        "fpr": g.loc[g["y"] == 0, "pred"].mean(),
        "ppv": g.loc[g["pred"] == 1, "y"].mean(),
    }), include_groups=False)
```

## See also
[[Algorithmic Bias]], [[Classification Metrics]], [[Model Calibration]], [[Responsible AI Dashboard]], [[Model Card]], [[Bayes' theorem]], [[Data Ethics and Privacy]], [[Conditional Independence]]
