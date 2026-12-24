---
title: "Sensitive Data Classification"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Proteccion de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Mexico, LFPDPPP (DOF 20 March 2025), art. 2; EU GDPR, arts. 4 and 9"
tags: [data-governance, privacy, security]
---
## Definition
**Data classification** gives each dataset a level according to the damage that its exposure would cause. The level decides the protection, so that each table does not need its own discussion.

| Level | Exposure would cause | Examples | Minimum protection |
|---|---|---|---|
| Public | nothing | opening hours | none |
| Internal | inconvenience | process manuals | staff only |
| Confidential | financial or legal damage | contracts, contact data | by role, encrypted |
| Restricted | serious damage to people or to the company | health, biometrics, passwords | named people, access recorded, masked |

Three or four levels are enough. With seven, nobody classifies well.

## Properties
### Personal and sensitive are legal terms
- **Personal data**: any information on an identified or *identifiable* person. A member number is personal data if another table links it to a name.
- **Sensitive data**: those that touch the most intimate sphere, or whose misuse can lead to discrimination or serious risk. The Mexican law gives examples, without closing the list: racial or ethnic origin, health, genetic information, beliefs, political opinions, sexual preference. The European regulation has a closed list that also includes trade union membership and biometric data used to identify.

Sensitive data require **express consent in writing** in Mexico, with few exceptions. Financial data are not in the list of sensitive data, but they too need express consent.

### Four kinds of column
| Kind | Example | Danger |
|---|---|---|
| Direct identifier | name, official id | points to the person |
| **Quasi-identifier** | date of birth, sex, postcode | identifies *in combination* |
| Sensitive | diagnosis | what would be revealed |
| The rest | number of visits | little, although patterns also identify |

Quasi-identifiers are the ones forgotten ([[k-Anonymity]]).

### Level of a combination
A table takes the level of its most sensitive column, *at least*. A join can go higher than both parts: visits to a clinic (place and time) plus a list of names reveals health. So classify the result of joins and also the derived variables: a model that infers a pregnancy from purchases has created sensitive data.

### Finding it
Search by column name, by pattern (emails, cards) and by sample. Free text and attachments are where it hides. Automatic detectors give false positives:

**Luhn check** for card numbers: double every second digit starting from the right-hand neighbour of the last, add the digits of the results and the rest, and the total must be a multiple of 10. A random number passes with probability 1/10, because for any beginning exactly one last digit works. Combined with length and prefix it reduces false alarms a lot, but it does not prove that a card exists.

### The best protection is not having it
Before protecting a column, ask what it is for. If there is no answer, do not collect it. This is the principle of **minimisation**.

## Examples
Table of a gym:

| Column | Kind | Level | Treatment for the churn model |
|---|---|---|---|
| `name`, `email` | direct | confidential | removed |
| `member_id` | direct (indirectly) | confidential | replaced with a token |
| `birth_date` | quasi-identifier | confidential | age in ranges |
| `injury_notes` | sensitive | restricted | not used |
| `visits` | the rest | internal | as it is |

**Luhn** for `79927398713`. From the right: 3, 1→2, 7, 8→16→7, 9, 3→6, 7, 2→4, 9, 9→18→9, 7. The sum is $3+2+7+7+9+6+7+4+9+9+7=70$, a multiple of 10, so it passes.

## See also
[[Data Protection Techniques]], [[k-Anonymity]], [[Data Ethics and Privacy]], [[Access Control]], [[Data Governance]]
