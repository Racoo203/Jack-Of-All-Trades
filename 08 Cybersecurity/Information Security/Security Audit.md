---
title: "Security Audit"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Challenge, Security Audit"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B challenge brief; NIST SP 800-115; ISO 19011"
tags: [information-security, risk-management, audit]
---
## Definition
A **security audit** examines, with evidence, whether the measures of an organisation meet a chosen reference, such as the [[CIS Controls]]. Its result is a list of gaps and a plan to close them.

## Properties
### The four stages of the class challenge
| Stage | Question | Product |
|---|---|---|
| 1. Inventory | what is there? | devices, software, data, accounts, network diagram |
| 2. Evaluation plan | what will be checked, how and with what permission? | scope, tests, dates, contacts |
| 3. Mitigation plan | what is done, by whom and when? | ordered gaps with cost and person in charge |
| 4. Executive presentation | what does management have to decide? | few pages, in business terms |

### Scope and permission
In writing: which systems, which hours, which tests are excluded, whom to call if something fails. Testing without permission can be a crime even with good intentions. Systems of third parties, such as a cloud provider, need their own permission.

### Evidence
"They say they make backups" is a statement. The evidence is the log of the last restore. Each finding is recorded in the same way:

1. **Criterion**: what should be.
2. **Condition**: what was found, with evidence.
3. **Cause**: why.
4. **Effect**: which risk it brings.
5. **Recommendation**.

Without the cause, the symptom is fixed and returns.

### The mitigation plan
Gaps are ordered by the risk they remove for each unit of effort. First the quick ones with a large effect: second factor, updates, changing default passwords. Every line has **one** person in charge and a date. What will not be done is written as an accepted risk.

### Presenting it
Management does not need the list of vulnerabilities. It needs to know what could happen to the business, what it costs to avoid it, and what is asked of them today. The technical detail goes in an annex.

### Limits
An audit is a photograph of one day, over a sample. Complying is not the same as being safe. The report is itself sensitive, since it describes how to get in: it is encrypted and only a few people receive it.

## Examples
**One finding, complete** (invented):

| Part | Content |
|---|---|
| Criterion | every remote access uses a second factor (CIS 6.4) |
| Condition | the VPN accepts only a password. Tested with a test account on 3 March |
| Cause | the licence of the second factor was not renewed |
| Effect | one stolen password gives entry to the internal network |
| Recommendation | turn it on for administrators this week, and for the rest in 30 days. In charge: IT coordinator |

## See also
[[CIS Controls]], [[Vulnerability Assessment]], [[Vulnerability, Threat and Risk]], [[System Hardening]], [[Security Monitoring]], [[Access Control]], [[Penetration Testing]], [[ISO-IEC 27001]]
