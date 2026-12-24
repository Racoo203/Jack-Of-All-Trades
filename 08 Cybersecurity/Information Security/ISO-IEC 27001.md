---
title: "ISO/IEC 27001"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 5, Legislation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides, Legislación en Ciberseguridad; ISO/IEC 27001:2022; ISO/IEC 27002:2022"
tags: [information-security, security-frameworks, standards]
---
## Definition
**ISO/IEC 27001** is the international standard that specifies the requirements of an **information security management system (ISMS)**: the way in which an organisation decides, applies, checks and improves its security. It can be **certified** by an external auditor.

It does not certify that a product is safe, nor that there will be no incidents. It certifies that there is a *system* to manage it.

## Properties
### The family
| Standard | What it is | Certifiable |
|---|---|---|
| **27001** | requirements of the system | yes |
| **27002** | guide on how to apply each control | no |
| 27005 | risk management | no |
| 27032 | guidelines for internet security | no |
| 27701 | extension to privacy | yes |

In Mexico there are national versions, NMX-I-27001-NYCE.

### How it works
1. **Scope**: which part of the organisation it covers. A certificate for "the data centre in Querétaro" says nothing about the rest.
2. **Risk assessment** ([[Vulnerability, Threat and Risk]]).
3. **Treatment**: mitigate, transfer, avoid or accept.
4. **Statement of applicability**: the list of controls of Annex A, which are applied and *why the others are not*.
5. **Operation**, with evidence.
6. **Internal audit and management review**.
7. **Improvement**, and back to the beginning.

It is the cycle plan, do, check, act. Controls are chosen by the risk. It is not mandatory to apply them all.

### Annex A
The 2022 edition has **93 controls in 4 themes**:

| Theme | Controls | Example |
|---|---|---|
| Organisational | 37 | policies, suppliers, threat intelligence |
| People | 8 | contracts, training |
| Physical | 14 | access to the building, equipment |
| Technological | 34 | access, encryption, backups, secure development |

> [!warning] Course deck
> The slides give the 14 points of the **2013** edition (which had 114 controls in 14 domains). The transition ended in October 2025, and certificates of the old edition are no longer valid. Eleven controls are new, among them threat intelligence, cloud services, data masking and secure coding.

### Certification
Two stages: review of documents, and visit to check that what is written is done. It lasts three years, with annual surveillance. The auditor looks for *evidence*: not the policy of removing accounts, but the last ten people who left and the date on which their account was closed ([[Security Audit]]).

### What it is for, and what it is not
It opens doors with large customers, and forces someone from management to sign the risks. It can remain on paper: impeccable documents and unpatched servers. Complying is not being safe.

### A frequent bad control
"Complex passwords that change every 90 days", the example of the slides, comes from old guides. NIST (SP 800-63B) advises **against** changing them periodically without a reason: people choose worse ones and go from `Spring1` to `Spring2`. Better: long, compared with leaked lists, and with a second factor ([[Access Control]]).

## Examples
Two lines of a statement of applicability (invented company that programs from home, without its own data centre):

| Control | Applies | Reason |
|---|---|---|
| 8.13 Backup | yes | risk R4, loss of the code. Evidence: monthly restoration |
| 8.28 Secure coding | yes | risk R7. Evidence: reviews in Git |
| 7.4 Physical security monitoring | no | no premises. The provider's certificate covers its data centre |

Excluding with a reason is correct. Leaving a gap is not.

## See also
[[NIST Cybersecurity Framework]], [[CIS Controls]], [[Security Audit]], [[Vulnerability, Threat and Risk]], [[Cybercrime Legislation]], [[Data Governance]]
