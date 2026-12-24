---
title: "Data Ownership and Stewardship"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Propiedad de los Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "DAMA International, DAMA-DMBOK (2nd ed.)"
tags: [data-governance, roles]
---
## Definition
**Data ownership** assigns to each important dataset a person of the business who answers for it: what it means, who can use it, and which quality it must have. **Stewardship** is the daily work of keeping it that way.

| Role | Answers for | Typical person |
|---|---|---|
| **Owner** | decisions: definition, access, quality level | head of the area that produces or depends on the data |
| **Steward** | documentation, rules, following up problems | expert of that area |
| **Custodian** | storage, backups, applying permissions | technology team |
| **User** | using them for the authorised purpose | anyone with access |

The custodian *has* the data and does not decide on them. Confusing the two is the most frequent mistake.

## Properties
### One owner, and a person
With two owners nobody decides, and with a committee nobody answers. For data that several areas use, the owner is usually the area that **creates** them, because it is the one that can correct errors at the source.

### Two meanings of "own"
Inside the organisation, *owner* means responsible. Legally, the question is whether the organisation has rights over the data:
- **Personal data** belong, in terms of rights, to the person they describe. The organisation processes them for certain purposes ([[Data Ethics and Privacy]]).
- **Data from providers** are used under a licence. It may forbid combining them, training models or keeping them after the contract ends ([[Copyright and Training Data]]).
- **Data given to a provider** (cloud, API): the contract should say that they remain yours, whether they can be used to train models, where they are kept, and how they are returned and deleted.
- **Work of employees and contractors**: with contractors, the transfer of rights must be in writing.

### RACI
For each activity: who does it (**R**), who answers for the result (**A**, exactly one), who is consulted (**C**), and who is informed (**I**).

| Activity | Owner | Steward | Custodian | Data team |
|---|---|---|---|---|
| Define "active member" | A | R | I | C |
| Grant access | A | R | R | I |
| Correct duplicates | A | R | C | I |
| Backups | I | I | A, R | |

### In practice
Begin with the 10 or 20 tables that feed important reports or models. Write the owner in the catalogue, next to the table. When someone leaves, their datasets pass to another person on the same day: a dataset with an owner who no longer works there has no owner.

## Examples
The churn model fails because `cancel_date` is empty for 8% of those who left. The data team can *impute* it, and next month it will be empty again. The steward finds that the front desk skips the field because it is optional. The owner decides that it is mandatory, and the custodian changes the form. The problem ends at its source.

## See also
[[Data Governance]], [[Access Control]], [[Data Quality]], [[Data Lifecycle]], [[Copyright and Training Data]], [[Scrum]]
