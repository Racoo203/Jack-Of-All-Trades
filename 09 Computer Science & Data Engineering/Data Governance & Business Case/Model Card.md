---
title: "Model Card"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Imparcialidad, Impacto Organizacional y Etica"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Mitchell et al., Model Cards for Model Reporting (FAT* 2019); Gebru et al., Datasheets for Datasets (2021)"
tags: [data-governance, transparency, documentation]
---
## Definition
A **model card** is a short document, of one or two pages, that accompanies a model and says what it is for, what it is *not* for, how it was evaluated and with which limits. It is the usual way of putting in writing the **ethical use and purpose** of a model.

The equivalent for a dataset is a **datasheet**: why it was created, how it was collected, who is and is not in it.

## Properties
### Contents
| Section | What it must answer |
|---|---|
| Purpose | which decision it supports, and who makes it |
| Uses out of scope | the *foreseeable* bad uses, by name |
| Data | origin, period, who is missing |
| Evaluation | metrics with intervals, and **by group** ([[Fairness Metrics]]) |
| Limits | when it fails |
| Human supervision | who can correct it, and how to complain |
| Responsible person | name of the role, version, review date |

### "Out of scope" is the most useful section
A model is almost always used for something else later. The churn model orders calls. If someone uses it to deny a promotion to those who "are leaving anyway", the same prediction now harms the person. The card says it beforehand.

### Transparency for whom
- **The person affected**: that there is a model, what it considers, and how to ask for a review.
- **The user**: how much to trust each prediction.
- **The auditor**: everything needed to verify it ([[Data Lineage]]).

One text does not serve the three. Publishing the code is not explaining either: hardly anyone affected could use it.

### Human supervision that works
A person who approves 200 recommendations an hour does not supervise. To be real they need time, information that the model does not have, and permission to disagree. It can be measured: if they never disagree, they are not reviewing.

### Relation with the law
In Mexico a person can oppose automated processing without human intervention when it affects their interests significantly ([[Data Ethics and Privacy]]). The European AI Act requires technical documentation for high-risk systems, such as those used in hiring or credit. Those obligations were postponed: from 2 December 2027 for the uses listed in Annex III, and from 2 August 2028 for AI inside products already regulated. (Situation in December 2026.)

## Examples
**Card for `gym-churn` v3**
- **Purpose.** Choose the 50 members to call each week. The front desk decides.
- **Out of scope.** Setting prices, denying services, evaluating employees.
- **Data.** Members from 2024 to 2026, without those under 18. No health data.
- **Evaluation.** Precision among the 50: 0.25, 95% interval from 0.21 to 0.29 (450 calls in 9 weeks). By age: 0.26 below 40 and 0.17 from 60 on.
- **Limits.** It does not know new members (fewer than 30 days). It gets worse in December.
- **Supervision.** The front desk can skip anyone and notes the reason.
- **Responsible.** Head of Operations. Review: every 6 months.

The row by age shows something to investigate before extending the use, and an overall number would have hidden it.

## See also
[[Fairness Metrics]], [[Algorithmic Bias]], [[Model Registry]], [[Responsible AI Dashboard]], [[Data Lineage]], [[Data Ethics and Privacy]], [[Machine Learning Problem Definition]]
