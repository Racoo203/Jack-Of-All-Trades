---
title: "Copyright and Training Data"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Responsabilidad, Transparencia e Impacto Legal"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Thomson Reuters v. Ross Intelligence (3d Cir., 29 September 2026); Bartz v. Anthropic and Kadrey v. Meta (N.D. Cal., 2025); SCJN, amparo directo 6/2025; EU Directive 2019/790, arts. 3 and 4"
tags: [data-governance, law, licensing]
---
## Definition
**Copyright** protects original expression (text, images, music, code), and not ideas, facts or data by themselves. In machine learning it raises three separate questions:

1. **Input**: can protected works be copied to train a model?
2. **Output**: does what the model generates infringe the rights of someone?
3. **Ownership**: who has the rights over what is generated?

> [!note]
> This is general information as of December 2026, and not legal advice. The first question is still being decided in the courts, so check the current state before relying on it.

## Properties
### Training: depends on the country
| Place | Situation |
|---|---|
| **European Union** | Text and data mining is allowed for research. For other uses it is allowed for content accessed lawfully, *unless the owner has reserved it* in a form that machines can read |
| **United States** | There is no specific rule. It is decided case by case under *fair use* |
| **Mexico** | I found no specific exception for training. The general limits of the copyright law apply |

### Fair use, case by case
American courts weigh four factors: purpose of the use (is it transformative?), nature of the work, amount copied, and **effect on the market**.
- *Bartz v. Anthropic* (2025): training on books was fair use, and building a library with pirated copies was not. It ended in a settlement of 1,500 million dollars.
- *Kadrey v. Meta* (2025): fair use, because the authors did not prove damage to the market. The judge pointed out that in other cases they might.
- *Thomson Reuters v. Ross* (appeal, September 2026): **not** fair use. Ross used protected summaries to build a product that competed directly with the original. The court left open the question of generative models.

Two practical lessons: **how the copy was obtained** matters as much as what it is used for, and competing with the source makes everything worse.

### Output
A model can reproduce fragments it memorised, above all those repeated many times in the training data. The risk grows if the instruction asks for a specific work or author. Remedies: remove duplicates before training, compare the output with the corpus, and do not publish without review.

### Ownership
In Mexico the Supreme Court decided in July 2025 that a work generated only by AI, without human creative contribution, cannot be registered: authorship is human. The United States has the same rule. With a human contribution, that part can be protected, so it is convenient to keep evidence of it.

### Licences
| Licence | Allows commercial use | Condition |
|---|---|---|
| CC0, public domain | yes | none |
| CC BY | yes | attribute |
| CC BY-SA | yes | share derived works equally |
| CC BY-NC | no | attribute |
| No licence stated | **no** | everything reserved |

"It is on the internet" is not a licence. The terms of a website or an API can also forbid training by contract, even where copyright would allow it. And personal data follow their own law, whatever the licence says.

### What to record
For each source: address, date, licence with a copy of its text, how it was obtained, and which models used it ([[Data Lineage]]). If a source has to be removed, this says what must be retrained.

## Examples
A gym wants an assistant that answers questions about exercises.

| Source | Can it be used? |
|---|---|
| Its own manuals, written by employees | yes |
| Manual written by an external trainer | only if the contract transfers the rights |
| Popular articles copied from a website | no: no licence, and the product would compete with them |
| Dataset with CC BY-NC | no: the use is commercial |
| Questions of the members | it is personal data: purpose and consent first |

## See also
[[Data Ownership and Stewardship]], [[Data Lineage]], [[Data Ethics and Privacy]], [[LLM Fine-Tuning]], [[GenAIOps]], [[Model Card]]
