---
title: "Data Governance"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Introduccion a Gobierno de Datos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Canvas page "Introducción - Gobierno de Datos"; DAMA International, DAMA-DMBOK (2nd ed.)"
tags: [data-governance, strategy]
---
## Definition
**Data governance** is the set of policies, roles and controls that decide *who can decide what* about the data of an organisation, so that the data are correct, available, secure and used within the law.

It is different from **data management**, which carries the work out:

| | Governance | Management |
|---|---|---|
| Question | who decides, by which rule? | how is it done? |
| Example | "each customer has one record, and Sales answers for it" | the process that merges duplicates |
| Result | policies, roles, definitions | pipelines, databases, backups |

## Properties
### What it covers
| Area | Note |
|---|---|
| Alignment with the business | [[Business Case]] |
| Responsibility | [[Data Ownership and Stewardship]] |
| Quality | [[Data Quality]], [[Data Profiling]] |
| Protection | [[Sensitive Data Classification]], [[Data Protection Techniques]] |
| Security | [[Access Control]], [[Secrets Management]], [[System Hardening]] |
| Continued use | [[Data Lifecycle]] |
| Impartiality and ethics | [[Data Ethics and Privacy]], [[Algorithmic Bias]], [[Fairness Metrics]] |
| Transparency and legal impact | [[Data Lineage]], [[Model Card]], [[Copyright and Training Data]] |

### Start from the strategy
Governing all the data at once fails: it is too much work for no visible result. Go backwards from what the business wants:

objective → decision that moves it → data that the decision needs → who answers for those data → minimum quality.

Data that do not appear in any chain receive only the legal minimum.

### Models of organisation
| Model | Who decides | Risk |
|---|---|---|
| Centralised | one team for all | becomes a queue, far from the business |
| Decentralised | each area | three definitions of "active customer" |
| Federated | common rules at the centre, each area applies them to its data | needs mature areas |

### How to know whether it works
Measure results and not documents: share of critical data with an owner, share of quality rules met, days needed to get access to a dataset, incidents. A policy that nobody can check is a wish.

### Common failures
- It is seen as a project of the technology area, and the business does not take part.
- It only forbids. If asking for access takes weeks, people work with copies in spreadsheets, which nobody governs.
- It starts by buying a tool.

## Examples
**One definition.** In a gym, Sales reports 5,200 active members and Finance 4,650. Sales counts current contracts; Finance, those who paid this month. Neither is wrong.

Governance decides: *active member* = current contract and no payment more than 30 days late. It has an owner (the head of Operations), one table where it is calculated, and a date from which it applies. The other two quantities keep existing with different names. A model that predicts cancellations needs this decision before any training ([[Machine Learning Problem Definition]]).

## See also
[[Data Quality]], [[Data Ownership and Stewardship]], [[Business Case]], [[Data Ethics and Privacy]], [[Data Lineage]], [[CRISP-DM]], [[Relational Database]], [[ISO-IEC 27001]]
