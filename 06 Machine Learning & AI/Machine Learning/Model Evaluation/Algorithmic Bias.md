---
title: "Algorithmic Bias"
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
source_ref: "MA3001B fairness activity (outline); Suresh and Guttag, A Framework for Understanding Sources of Harm (EAAMO 2021); Kamiran and Calders, Data Preprocessing Techniques for Classification without Discrimination (2012)"
tags: [machine-learning, fairness, ethics]
---
## Definition
**Algorithmic bias** is a systematic error of a model that harms certain groups of people in an unjustified way.

It is not the *bias* of statistics (difference between the mean of an estimator and the real value), nor that of [[Bias-Variance Tradeoff]]. An unbiased estimator of what happened in the past can be perfectly unfair, if the past was.

## Properties
### Where it enters
| Source | What happens | Example |
|---|---|---|
| **Historical** | the data are correct and the world was unequal | few women hired in the past |
| **Representation** | a group is missing or scarce | photographs almost only of light skin |
| **Measurement** | what is measured is not what matters, or is measured differently by group | *arrests* as a measure of *crimes* |
| **Aggregation** | one model for groups that behave differently | the same threshold of a blood test for all |
| **Evaluation** | the test set does not resemble the users | only one accent in the voice tests |
| **Deployment** | it is used for something else | a score for calls used to set prices |

Only the second is corrected by collecting more data.

### Removing the sensitive column is not enough
Other columns can predict it: the postcode, the name, the purchases. If a **proxy** $Z$ determines the group, a model that uses $Z$ can do exactly the same as one that sees the group. In addition, without the column, *nobody can measure* whether there is a difference. It is better to keep it, protected and only for the evaluation.

### Feedback loops
If the model decides where to look, it only sees what is found there. More inspections in a neighbourhood give more findings, which justify more inspections, although the real rate is the same in all. Remedy: leave a small random part of the decisions.

### Three moments to correct it
| Moment | Technique | Price |
|---|---|---|
| Before (data) | collect, reweigh, review labels | does not guarantee the result |
| During (training) | add a penalty or a constraint | a special algorithm |
| After (decision) | thresholds by group | treats equal scores differently; may be illegal |

**Reweighing.** Give each example of group $a$ and label $y$ the weight
$$
w(a,y)=\frac{P(A=a)\,P(Y=y)}{P(A=a,\,Y=y)} .
$$
Then group and label are independent in the weighted data: the weighted mass of $(a,y)$ is $P(a,y)\,w(a,y)=P(a)P(y)$. $\blacksquare$ It is justified when the difference in the labels is considered an injustice of the past. If the difference is real and relevant, it erases information.

### Before the technique, the decision
Which groups to compare, what counts as harm and which difference is acceptable are not questions for the data. They are decided by those responsible, with those affected, and written down ([[Model Card]], [[Fairness Metrics]]).

## Examples
**Measurement.** A well-known study of 2019 (Obermeyer et al., *Science*) examined a system used in American hospitals to choose patients for additional care. It predicted the *cost* as a substitute for the *need*. Less was spent on Black patients with the same illness, so for the same score they were sicker. The model predicted the cost well. The error was in the choice of the target.

**Reweighing.** 100 people:

| Group | Label 1 | Label 0 | $w(\cdot,1)$ | $w(\cdot,0)$ |
|---|---|---|---|---|
| A (60) | 30 | 30 | 0.8 | 1.2 |
| B (40) | 10 | 30 | 1.6 | 0.8 |

For example, $w(B,1)=\frac{0.4\cdot0.4}{0.1}=1.6$. Weighted, A has $24$ of $60$ positives and B, $16$ of $40$: 40% in both.

## See also
[[Fairness Metrics]], [[Data Ethics and Privacy]], [[Model Card]], [[Responsible AI Dashboard]], [[Data Quality]], [[Sampling Techniques]], [[Machine Learning Problem Definition]]
