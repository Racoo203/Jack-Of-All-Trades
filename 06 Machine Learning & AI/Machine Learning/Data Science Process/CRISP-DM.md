---
title: "CRISP-DM"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 1 - Introduccion a la ciencia de datos"
unit: "Data Science Process"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M1 slides (introduction; CRISP-DM case study after Ziv and Parmet, 2022), M3 slides (KDD process); Chapman et al., CRISP-DM 1.0 (2000)"
tags: [data-science-analysis, data-science-process]
---

## Definition
**CRISP-DM** (Cross-Industry Standard Process for Data Mining) is a six-phase life cycle for data analytics projects:
1. **Business understanding**: state the business objective, translate it into a data-mining goal, and fix success criteria.
2. **Data understanding**: collect the data, describe it, explore it ([[Exploratory Data Analysis]]), and check its quality.
3. **Data preparation**: select, clean ([[Missing Data Handling]], [[Outlier Detection]]), construct ([[Feature Engineering]]), integrate and format the data ([[Categorical Encoding]], [[Data Scaling and Standardization]]).
4. **Modeling**: choose techniques, design the test (see [[Train-Validation-Test Split]]), fit and tune the models ([[Hyperparameter Search]]).
5. **Evaluation**: judge the models against the *business* criteria from phase 1, not only against statistical metrics ([[Classification Metrics]]).
6. **Deployment**: put the model into use, then plan monitoring and maintenance.

The phases are iterative. Data understanding often sends the project back to business understanding, and modeling often sends it back to data preparation.

## Properties
### Relation to the KDD process
The older **knowledge discovery in databases** (KDD) process runs selection, then preprocessing (cleaning and integration), transformation, data mining and finally interpretation and evaluation. CRISP-DM wraps the same technical chain with a business phase at the start and a deployment phase at the end. **Data mining** is the modeling step: finding patterns or rules in large data, usually with machine-learning techniques.

### Where the effort goes
The course slides put data preprocessing at more than 60% of the effort of a data-mining project. Phases 2 and 3 dominate, which is why most of this course's notes are about data preparation.

### Common failure modes
- Optimising a metric that does not match the business need. A model with 95% accuracy is useless if the costly errors are the 5% it misses.
- Leaking test information into preparation steps. See [[Train-Validation-Test Split]].
- "If you torture data long enough, it will confess to anything" (Ronald Coase, quoted in the M1 slides). Testing many hypotheses on the same data finds spurious patterns. The slides' defences are a clean split, statistical tests, Occam's razor (prefer the simpler hypothesis), and suspicion of results that look too good.

## Examples
**Course case study: construction non-conformities (Ziv and Parmet, 2022).** A non-conformity is a deviation that leaves a product below its standard. Non-conformities cost 5 to 33% of a construction project.
1. *Business understanding*: the responsible departments want root causes, the quality team wants a robust and measurable process, and management wants fewer non-conformities. The targets were stated in days to assign responsibility and in prediction accuracy.
2. *Data understanding*: 44 features grouped as event (where, when), object (what), similarity (how many) and supplier.
3. *Data preparation*: correlations, null removal, class construction, and clustering to create features.
4. *Modeling*: a classification task, comparing several ML models with tuned hyperparameters.
5. *Evaluation*: against the business targets.
6. *Deployment*: first decide at which point of the workflow automation adds value.

## See also
[[Exploratory Data Analysis]], [[Train-Validation-Test Split]], [[Types of Data]], [[Data Ethics and Privacy]], [[Machine Learning Problem Definition]], [[Business Case]], [[Data Governance]]
