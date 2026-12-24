---
title: "Responsible AI Dashboard"
domain: "Computer Science & Data Engineering"
course: "MLOps"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Course 1 - Operationalize machine learning models (MLOps), Module 2"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Original text; topic outline from the Microsoft Learn MLOps path"
tags: [mlops, azure-ml]
---
## Definition
The **Responsible AI dashboard** in Azure Machine Learning gathers several model-debugging tools over one trained model and one test set. An aggregate metric answers "how good is it on average?". The dashboard is for the next questions: *for whom is it bad, why, and what would change the answer?*

## Properties
### The four analyses
| Component | Question | Method in brief |
|---|---|---|
| Error analysis | which groups have a high error rate? | a shallow tree fitted to the errors, or a heat map over one or two features |
| Explanations | which features drive the predictions? | feature attributions, for one row or averaged over many |
| Counterfactuals | what is the smallest change that flips this prediction? | search for nearby inputs with a different output |
| Causal analysis | what would happen if a feature were *changed*? | treatment-effect estimation from observational data |

### Explanation is not causation
Attributions describe the **model**. Causal estimates describe the **world**, and only under assumptions, mainly that every common cause of treatment and outcome was measured. A high attribution for "has a locker" does not mean giving lockers to members will keep them.

### Averages can hide a group
Overall error is a weighted mean of group errors, $e=\sum_g w_g e_g$. A small group with a large $e_g$ barely moves $e$. This is why error analysis looks for groups instead of reporting one number.

### Principles behind it
Microsoft frames the tooling around six principles: fairness, reliability and safety, privacy and security, inclusiveness, transparency and accountability. The dashboard gives evidence on some of them, mostly fairness, reliability and transparency. Privacy and accountability are matters of process and cannot be read from a chart. See [[Data Ethics and Privacy]].

### How it is built
It is produced by a pipeline of ready-made components: a constructor that receives the model and data, one component for each analysis wanted, and a final step that gathers the results. The output is attached to the registered model.

## Examples
A churn model has 10% error overall. Split by membership type:

| Group | Share $w_g$ | Error $e_g$ |
|---|---|---|
| Monthly | 0.92 | 0.08 |
| Student | 0.08 | 0.33 |

Check: $0.92\times0.08+0.08\times0.33=0.100$. The headline number is accurate and still conceals that one student in three is misclassified. A follow-up would check whether students are under-represented in training or simply behave differently in holidays.

## See also
[[Automated Machine Learning (AutoML)]], [[MLflow Tracking]], [[Data Ethics and Privacy]], [[Classification Metrics]], [[Model Dashboards]], [[Data Drift and Model Monitoring]], [[Model Registry]], [[Fairness Metrics]], [[Algorithmic Bias]], [[Model Card]]
