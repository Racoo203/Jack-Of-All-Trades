---
title: "CIS Controls"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Challenge, Security Audit"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "CIS Critical Security Controls v8 (2021) and v8.1 (2024); MA2002B activity"
tags: [information-security, security-frameworks]
---
## Definition
The **CIS Critical Security Controls** are a prioritised list of defensive measures, maintained by the Center for Internet Security. Version 8 has **18 controls** divided into **153 safeguards**, which are concrete actions that can be checked.

They answer a practical question: with limited money and people, what comes first?

## Properties
### The 18 controls
| # | Control | # | Control |
|---|---|---|---|
| 1 | Inventory of devices | 10 | Defence against malware |
| 2 | Inventory of software | 11 | Data recovery |
| 3 | Data protection | 12 | Management of the network infrastructure |
| 4 | Secure configuration | 13 | Monitoring and defence of the network |
| 5 | Account management | 14 | Awareness and training |
| 6 | Access control | 15 | Service providers |
| 7 | Continuous vulnerability management | 16 | Application security |
| 8 | Audit logs | 17 | Incident response |
| 9 | Mail and browser protection | 18 | Penetration testing |

### The order means something
What is not known to exist cannot be protected, so inventories come first. Penetration tests come last: paying for one without an inventory or updates buys a list of what was already known.

### Implementation groups
| Group | For whom | Safeguards, cumulative |
|---|---|---|
| **IG1** | small company with little IT staff | 56, "essential cyber hygiene" |
| **IG2** | company with several departments and its own IT staff | 130 |
| **IG3** | sensitive data and specialists | all 153 |

IG1 is chosen to resist mass, non-targeted attacks. A small company does IG1 completely before anything from IG2.

### Each safeguard has labels
The type of asset (devices, applications, data, network, users) and the security function: identify, protect, detect, respond, recover. Counting the safeguards in place by function reveals imbalances. It is common to have a lot of *protect* and almost no *detect* or *recover*. Version 8.1 added the function *govern*.

### Relation to other frameworks
| Framework | What it is |
|---|---|
| CIS Controls | *what to do*, concretely and in order |
| CIS Benchmarks | *how to configure* one product ([[System Hardening]]) |
| NIST CSF | a common language to describe and compare the state |
| ISO 27001 | requirements of a management system, certifiable |

## Examples
**Measuring a small company against IG1.** For each safeguard: 0 (nothing), 0.5 (partial) or 1 (in place and with evidence).

| Control | Safeguards in IG1 | In place | Coverage |
|---|---|---|---|
| 1 Inventory of devices | 2 | 0.5 | 25% |
| 11 Data recovery | 4 | 2 | 50% |
| 14 Awareness | 8 | 0 | 0% |

The average orders the work and does not measure the risk: a backup never tested can matter more than eight talks. It is completed with the judgement of [[Vulnerability, Threat and Risk]].

## See also
[[Security Audit]], [[System Hardening]], [[Access Control]], [[Vulnerability Assessment]], [[Vulnerability, Threat and Risk]], [[Security Monitoring]], [[NIST Cybersecurity Framework]], [[ISO-IEC 27001]], [[Penetration Testing]]
