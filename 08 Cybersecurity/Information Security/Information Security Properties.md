---
title: "Information Security Properties"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 1, Introduction to Information Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B Module 1 slides; CCNA Security v2.0, ch. 7; NIST SP 800-12 Rev. 1"
tags: [information-security, cia-triad]
---
## Definition
**Information security** protects information and the systems that handle it. It is described by the properties to be preserved. The first three form the **CIA triad**:

- **Confidentiality**: only authorised people can read it.
- **Integrity**: it is not modified without authorisation, or the change is detected.
- **Availability**: it is there when it is needed.

Two more are usually added:

- **Authentication**: a person or a message is who or what it says it is.
- **Non-repudiation**: whoever did something cannot deny it later.

## Properties
### What protects each one, and what breaks it
| Property | Mechanisms | Typical attack |
|---|---|---|
| Confidentiality | [[Symmetric Encryption]], [[Access Control]] | eavesdropping, theft of data |
| Integrity | [[Cryptographic Hash Function]], [[Message Authentication Code (HMAC)]] | altering a payment |
| Availability | redundancy, backups, capacity | denial of service, ransomware |
| Authentication | passwords, second factor, [[Digital Certificate]] | impersonation |
| Non-repudiation | [[Digital Signature Scheme]], protected logs | denying an order |

### They are independent
Encryption does not give integrity: in a [[Stream Cipher]] a bit of the message can be changed without reading it. A signed public notice has integrity and no confidentiality. That is why a secure channel combines several mechanisms, one for each property.

### They compete
More controls on access protect confidentiality and make it more likely that someone cannot work. The balance depends on the system. A hospital puts availability first. In industrial plants too, since stopping a process can be dangerous. A bank cares above all about the integrity of the balances.

<!-- ADDED: canonical, not in source notes -->
### Availability in numbers
A service with availability $A$ is down $(1-A)\cdot8760$ hours a year: 99% is 87.6 hours, 99.9% is 8.8 hours and 99.99% is 53 minutes. Two independent copies, each with availability $A$, give $1-(1-A)^2$. Two of 99% give 99.99%, if they really are independent.

## Examples
Classifying incidents by the property they broke:

| Incident | Property |
|---|---|
| Records of patients left on the internet without a password | confidentiality |
| The home page of an institution replaced by another (defacement) | integrity |
| Ransomware encrypts the servers for a week | availability |
| The same ransomware copied the files first and threatens to publish them | confidentiality as well |

## See also
[[Vulnerability, Threat and Risk]], [[Access Control]], [[Symmetric Encryption]], [[Cryptographic Hash Function]], [[Digital Signature Scheme]], [[System Hardening]], [[Denial-of-Service Attack]], [[Business Continuity and Disaster Recovery]]
