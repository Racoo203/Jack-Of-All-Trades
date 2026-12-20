---
title: "Descriptive, Predictive and Prescriptive Analytics"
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
source_ref: "TC2004B M1 slides (Introduccion a la ciencia de datos: BI, OLTP vs OLAP, analitica del negocio, tres tipos de analitica, INFORMS definition); syllabus week 1; Sharda, Delen and Turban, Business Intelligence, Analytics, and Data Science, ch. 1"
tags: [data-science-analysis, data-science-process, business-analytics]
---

## Definition
**Analytics** is the process of turning historical data into decisions or recommendations for action. INFORMS describes it as the combination of computing, management science and statistics to solve real problems. The course splits business analytics into three types by the question each answers:

| Type | Question | Enablers | Typical techniques |
|---|---|---|---|
| Descriptive | What happened? | data warehouse and OLAP, dashboards and scorecards, visualisation | descriptive statistics, reports, [[Exploratory Data Analysis]] |
| Predictive | What is likely to happen? | data mining, text and web mining, forecasting | classification ([[Decision Tree]], neural networks), regression ([[Multiple Linear Regression]], [[Logistic Regression]]), clustering |
| Prescriptive | What is the best decision? | optimisation, simulation, multi-criteria decision models, heuristics | [[Linear Programming]], simulation, decision analysis |

Each level builds on the previous one: prescriptive analytics uses descriptive and predictive results to generate alternatives and choose the best.

## Properties
### Relation to business intelligence
Business intelligence (BI) grew out of decision support systems, and in many organisations "BI" has been renamed **descriptive analytics**. A BI system has four parts: a data warehouse (DW) with its sources, analytical tools over the DW, business performance management, and a user interface such as a dashboard. The flow is data → information → decisions → actions. Data science is associated mainly with predictive analytics.

### OLTP versus OLAP
- **OLTP** (online transaction processing) systems such as ERP, CRM and SCM capture transactions in operational databases. They are optimised for many small writes.
- **OLAP** (online analytical processing) runs on a data warehouse that integrates historical OLTP data, restructured for fast querying and aggregation. Descriptive analytics runs here.

### Diagnostic analytics
<!-- ADDED: canonical, not in course sources -->
Many frameworks (e.g. Gartner's) insert **diagnostic** analytics, "why did it happen?", between descriptive and predictive: drill-down, root-cause and correlation analysis. The course slides use the three-type version.

### Value and difficulty
Moving from descriptive to prescriptive increases both the value of the answer and the modelling effort. Prescriptive answers depend on a predictive model being trustworthy over the range of decisions considered, which is why [[Model Calibration]] and validation (see [[Cross-Validation]]) matter before optimising on a model.

## Examples
The course challenge (energy use in production):
- **Descriptive**: a dashboard of energy consumption by line, shift and month.
- **Predictive**: a regression model of energy use from production conditions, validated on held-out data.
- **Prescriptive**: search over feasible production conditions for the setting that minimises predicted energy, subject to output constraints.

## See also
[[CRISP-DM]], [[Types of Data]], [[Exploratory Data Analysis]], [[Pandas DataFrames]], [[Linear Programming]]
