---
title: "Data Ethics and Privacy"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 1 - Introduccion a la ciencia de datos"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M1 slides (Responsabilidad etica en el analisis de datos) and M1 Actividad 3; Buenadicha Sanchez et al., La gestion etica de los datos (IDB, 2019); EU GDPR; Mexico LFPDPPP (2010 and 2025)"
tags: [data-science-analysis, data-ethics, privacy]
---

## Definition
**Data ethics** is the set of principles for collecting, storing, analysing and sharing data, above all personal data, so that the people the data describe are not harmed and the use is lawful, fair and transparent. Organisations want to scale their impact with data while citizens worry about the security and privacy of their personal information. The slides frame the question as which measures to take, and what the risk is of not taking them.

## Properties
### Three ethical risks (course slides)
| Risk | What goes wrong | Mitigation |
|---|---|---|
| Privacy | personal data are exposed, re-identified or used beyond consent | data minimisation, anonymisation or pseudonymisation, encoding, access control |
| Algorithmic discrimination | biases in historical data are reproduced or amplified by the model | audit the training data and the outcomes by group, and choose features carefully |
| Opacity | black-box systems cannot be explained or contested | transparency, documentation, interpretable models where stakes are high |

### Anonymisation is harder than removing names
<!-- ADDED: canonical, not in course sources -->
Combinations of quasi-identifiers can single a person out. Zip code, birth date and sex together are unique for most people. True anonymisation needs techniques such as $k$-anonymity (every record shares its quasi-identifiers with at least $k-1$ others), aggregation, or differential privacy. Pseudonymisation (replacing identifiers with codes) still counts as personal data under the GDPR.

### Legal frameworks named in the course
- **GDPR (EU General Data Protection Regulation)**: lawful basis for processing, purpose limitation, data minimisation, the rights of access, rectification and erasure, and accountability.
- **Mexico's Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP)**: privacy notice, consent, and the ARCO rights (access, rectification, cancellation, opposition).
  <!-- ADDED: change in the law, not in course sources -->
  The 2010 law was replaced by a new one with the same name, published on 20 March 2025 and in force since the next day. It keeps the notice, consent and ARCO rights. The authority is now the Secretaría Anticorrupción y Buen Gobierno, and no longer the INAI. The right of opposition covers automated processing without human intervention that significantly affects the person (art. 26).
- **DAMA-DMBoK** (Data Management Body of Knowledge): the professional reference framework for data management good practice.

### Competences the slides list
Identify the need for data and define the scope; access data efficiently, ethically and legally; clean and transform; evaluate sources and data quality; understand the economic, legal and social setting; tie the data to specific tasks. The slides close by asking for an ethical mindset that weighs what is good for employees, customers and communities, not only for the business.

## Examples
A bank trains a credit model on past approvals. If past approvals were biased against a group, a model that never sees the group attribute can still learn the bias through proxies such as neighbourhood. An outcome audit compares approval and error rates by group before deployment. Dropping the sensitive column alone does not fix it.

## See also
[[CRISP-DM]], [[Types of Data]], [[Machine Learning Problem Definition]], [[Data Governance]], [[Sensitive Data Classification]], [[k-Anonymity]], [[Algorithmic Bias]], [[Fairness Metrics]], [[Cybercrime Legislation]]
