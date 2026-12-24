---
subject: Data Governance & Business Case
type: MOC
course_code: MA3001B
course_name_es: "Desarrollo de proyectos de ingeniería matemática - Módulo Gobierno de Datos"
domain: Computer Science & Data Engineering
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - data-governance
  - final-semester
---
## Where the notes live
Most notes are in `09 Computer Science & Data Engineering/Data Governance & Business Case/`. The security notes are in `08 Cybersecurity/Information Security/`, and the fairness notes in `06 Machine Learning & AI/Machine Learning/Model Evaluation/`. The class as a whole is indexed in [[MOC - Final Semester Data Science Modules]].

## Concept narrative
Data are useful if people can trust them, find them and use them without harming anyone. Governance decides who answers for each of those things. It starts from a business reason, because rules without a purpose are not followed, and it goes on with quality, protection, security, ownership and the end of life of the data.

When the data feed a model, two more questions appear: whether it treats groups of people fairly, and whether its results can be explained and defended in law.

The module left a page with the contents and two activities, without slides. The notes follow that order and their text is general knowledge. They share one example with the MLOps notes: a gym that predicts cancellations.

## Concept map
### Introduction to data governance
- [[Data Governance]]: who can decide what; start from the strategy.
- [[Business Case]]: $N(\pi sv-c)$, NPV, IRR; the assumption on which everything depends.

### Data quality
- [[Data Profiling]]: what the data really contain; keys and dependencies.
- [[Data Quality]]: seven dimensions; rules; zero errors in $n$ allows up to $3/n$.
- [[Data Wrangling]]: the six steps of the course; joins that multiply rows.

### Data protection
- [[Sensitive Data Classification]]: levels; quasi-identifiers.
- [[Data Protection Techniques]]: encryption, masking, tokenization; a hash is not anonymous.
- [[k-Anonymity]] (not in the contents): groups of at least $k$; homogeneity.
- [[Differential Privacy]] (not in the contents): $P(\mathcal M(D)\in S)\le e^{\varepsilon}P(\mathcal M(D')\in S)$.

### Data security
- [[Secrets Management]]: where secrets live; salt and slow hashes.
- [[System Hardening]]: reduce the attack surface.
- [[Access Control]]: least privilege; roles and attributes.

### Ownership and lifecycle
- [[Data Ownership and Stewardship]]: owner, steward, custodian.
- [[Data Lifecycle]]: retention, elimination, withdrawing a model.

### Impartiality and ethics
- [[Data Ethics and Privacy]]: risks and laws (note from TC2004B).
- [[Algorithmic Bias]]: six sources; reweighing.
- [[Fairness Metrics]]: demographic parity, equal opportunity; why they are incompatible.
- [[Model Card]]: purpose, uses out of scope, limits.

### Responsibility, transparency and legal impact
- [[Data Lineage]]: from the result to the source, and back.
- [[Copyright and Training Data]]: input, output and ownership.

## Key dependency chains
```
Business Case -> Data Governance -> Data Ownership -> Access Control -> Secrets / Hardening
                        |
                        +-> Profiling -> Quality rules -> Wrangling -> model
                        |                                                |
                        +-> Classification -> Protection -> k-Anonymity -> Differential Privacy
                        |                                                |
                        +-> Lifecycle <- Lineage <-----------------------+
                                                                         |
                                       Algorithmic Bias -> Fairness Metrics -> Model Card
```

## Exam focus
No exam was found. The module was assessed with two pieces of the project:
- **Fairness**: define the justice wanted, choose its metric, list the possible biases of the model and say how they will be measured.
- **Data wrangling**: join the tables, check referential integrity and types, treat missing and duplicated data, analyse continuous variables and correct the categories.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Gobierno de datos | [[Data Governance]] |
| Caso de negocio, casos de uso | [[Business Case]] |
| Perfilamiento de datos | [[Data Profiling]] |
| Calidad de datos, reglas de calidad | [[Data Quality]] |
| Datos sensibles | [[Sensitive Data Classification]] |
| Cifrado, ofuscado, tokenizado | [[Data Protection Techniques]] |
| Manejo de contraseñas | [[Secrets Management]] |
| Control de accesos | [[Access Control]] |
| Propiedad de los datos | [[Data Ownership and Stewardship]] |
| Ciclo de vida | [[Data Lifecycle]] |
| Sesgo algorítmico | [[Algorithmic Bias]] |
| Modelo de justicia, paridad demográfica, igualdad de oportunidades | [[Fairness Metrics]] |
| Trazabilidad, linaje | [[Data Lineage]] |
| Derechos de autor | [[Copyright and Training Data]] |

## Open questions
- [ ] The legal notes describe December 2026. Check again before using them: [[Copyright and Training Data]], [[Model Card]], [[Data Lifecycle]].
- [ ] No specific Mexican exception for training models was found. That is the result of a search, and not a legal opinion.
- [ ] Net present value and internal rate of return are inside [[Business Case]]. Should they have their own notes when Asset Pricing is transcribed?
