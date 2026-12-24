---
title: "NIST Cybersecurity Framework"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 5, Legislation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.1 and Legislación en Ciberseguridad; NIST, Cybersecurity Framework 2.0 (NIST CSWP 29, 2024)"
tags: [information-security, security-frameworks, governance]
---
## Definition
The **NIST Cybersecurity Framework (CSF)** organises what an organisation does in security into a few **functions**, to describe where it is and where it wants to go. It is voluntary, serves for any size, and does not say *how* to do each thing.

Version 2.0, of February 2024, has six:

| Function | Question |
|---|---|
| **Govern** | who decides, with which risk and which policy? |
| **Identify** | what do we have and what can happen to it? |
| **Protect** | what do we do so that it does not happen? |
| **Detect** | how will we know? |
| **Respond** | what do we do when it happens? |
| **Recover** | how do we return? |

> [!note] Course version
> The slides use version 1.1, with five functions. *Govern* was added in 2.0. It surrounds the others: it is not a step.

## Properties
### Parts
- **Core**: functions divided into 22 categories and 106 subcategories. Each is a *result* ("the backups are tested"), and not an instruction.
- **Profiles**: the current one and the target. The difference between the two is the work plan.
- **Tiers** 1 to 4 (partial, risk informed, repeatable, adaptive): how rigorous the management is. They are not marks, and not everyone needs a 4.

### The functions are not a sequence
They are done at the same time. Recovering while an incident is still being detected elsewhere is normal ([[Incident Response]]).

### What it reveals
Classifying the spending by function shows the imbalance. If almost everything goes to *protect*, the first failure is discovered late and is recovered from badly. No prevention is perfect: with probability $p$ of a serious incident each year, that of having at least one in $n$ years is $1-(1-p)^n$. With $p=0.1$ and 10 years, 65 %.

### Where each thing fits
| Function | Notes |
|---|---|
| Govern | [[Cybercrime Legislation]], [[ISO-IEC 27001]] |
| Identify | [[Vulnerability, Threat and Risk]], [[Vulnerability Assessment]] |
| Protect | [[Access Control]], [[System Hardening]] |
| Detect | [[Security Monitoring]] |
| Respond | [[Incident Response]], [[Digital Forensics]] |
| Recover | [[Business Continuity and Disaster Recovery]] |

The question of the class, in which function is a vulnerability assessment? In *identify*: it looks for weaknesses before anyone uses them. *Detect* refers to attacks that are happening.

### Against other frameworks
It cannot be certified. For that there is ISO 27001. It does not prioritise concrete actions. For that there are the [[CIS Controls]]. The three are used together, and there are tables that relate them.

## Examples
**Profile of an online shop** (invented), from 0 to 3:

| Function | Today | Target | Gap | First action |
|---|---|---|---|---|
| Govern | 0 | 2 | 2 | name a person in charge |
| Identify | 1 | 2 | 1 | complete the inventory |
| Protect | 2 | 2 | 0 | maintain |
| Detect | 0 | 2 | 2 | central logs with five alerts |
| Respond | 1 | 2 | 1 | contacts and severity levels |
| Recover | 1 | 3 | 2 | test the restoration |

*Protect* was what they liked buying. The gaps are in the others.

## See also
[[CIS Controls]], [[ISO-IEC 27001]], [[Vulnerability, Threat and Risk]], [[Security Audit]], [[Incident Response]], [[Data Governance]]
