---
title: "Security Monitoring"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Monitoreo y Seguridad Cibernética; NIST SP 800-92; CIS Controls v8, controls 8 and 13"
tags: [network-security, monitoring, siem]
---
## Definition
**Security monitoring** collects records from the systems, relates them and watches them in order to notice an attack early. The tool that brings them together is called a **SIEM**, and the team that attends to it a **SOC**.

## Properties
### What to collect, and where
| Source | What it reveals |
|---|---|
| [[Firewall]] | attempts, unusual destinations |
| IDS and IPS | known patterns ([[Intrusion Detection and Prevention Systems]]) |
| Operating system | logins, new accounts, new services |
| Antivirus and agents | processes, blocked files |
| Application firewall (WAF) | attempts of injection |
| DNS | machines asking for strange domains |

One watches at the borders between zones, on the critical servers and on the system of identities. Watching everything equally is watching nothing.

### What makes a log useful
- **The same clock** (NTP) on all the machines. Without it, the order of events cannot be reconstructed.
- **Sent out at once** to another system. An intruder erases what stays on the machine.
- **Without secrets** or unnecessary personal data in it.
- **Kept long enough**. Many intrusions are discovered months later.

### Correlation
An event alone says little. The rule looks for *combinations* within a period: twenty failed logins, then a successful one from another country, and then a new administrator account. Combining almost independent signals raises the precision that each lacks alone.

### Measures
**MTTD**, the mean time to detect, and **MTTR**, the mean time to respond. Also the proportion of alerts that were real: if it is very low, the rules must be tuned.

### It is not the same as monitoring the service
[[Cloud Monitoring]] asks whether the service *works*. This one asks whether *someone is using it badly*. They share data, and a sudden rise in processor use can be success, an error or a cryptominer.

## Examples
A correlation rule in words, and what it gives:

> More than 10 failed logins from one address within 5 minutes, followed by a successful one on the same account.

| Time | Event | Rule |
|---|---|---|
| 02:10 to 02:13 | 14 failures, user `maria`, address X | counting |
| 02:14 | success, user `maria`, address X | **alert** |
| 02:16 | new forwarding rule in her mail | raises the severity |

The answer: close the sessions, change the password, delete the rule, and look for address X in the records of everyone else.

## See also
[[Intrusion Detection and Prevention Systems]], [[Threat Intelligence]], [[Honeypot]], [[Cloud Monitoring]], [[CIS Controls]], [[Firewall]], [[Incident Response]], [[Digital Forensics]]
