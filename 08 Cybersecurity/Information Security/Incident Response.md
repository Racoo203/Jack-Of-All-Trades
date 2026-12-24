---
title: "Incident Response"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 1, Incident Prevention and Response"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B Module 1 page and case study on an incident response plan; NIST SP 800-61 Rev. 2 (2012) and Rev. 3 (2025)"
tags: [information-security, incident-response]
---
## Definition
**Incident response** is the prepared way of acting when security has failed: noticing it, limiting the damage, removing the attacker, returning to normal and learning.

An **event** is anything that appears in a log. An **incident** is an event, or several, that breaks or threatens one of the [[Information Security Properties]]. Not every event is an incident.

## Properties
### The phases
| Phase | What is done |
|---|---|
| 1. **Preparation** | team, contacts, tools, permissions, drills |
| 2. **Detection and analysis** | is it real? what does it reach? how serious is it? |
| 3. **Containment** | isolate machines, close sessions, block accounts |
| 4. **Eradication** | remove the malware, close the way in, change credentials |
| 5. **Recovery** | restore from a clean copy, watch closely |
| 6. **Lessons learned** | what failed, and what changes, without looking for someone to blame |

It is a cycle: during containment, more affected machines are usually found, and one returns to the analysis. Since 2025 NIST no longer presents it as a separate process. It places it within the functions of the [[NIST Cybersecurity Framework]], because preparing and learning is daily work.

### The order matters
Eradicating before knowing the extent warns the attacker, who still has another way in. Recovering before eradicating restores the problem as well. And cleaning before copying the evidence destroys the only way of knowing what happened ([[Digital Forensics]]).

### Containing without destroying
Disconnecting from the network stops the exfiltration and preserves the memory. Turning off loses the memory, where there may be keys and processes. If ransomware is encrypting at this moment and the machine cannot be isolated, turning it off may still be the lesser evil. This is decided *before*, in writing.

### Severity decided in advance
| Level | Example | Who is told |
|---|---|---|
| Low | one blocked malicious mail | the security team |
| Medium | one compromised account | the head of IT |
| High | personal data copied, or a service stopped | management, legal, affected people |

Without levels, each call is improvised, and in the early hours no one dares to wake the director.

### Indicators of compromise
An **IOC** is a trace that suggests an intrusion: an address, the hash of a file, a new administrator account, much more outgoing traffic than usual. Some are looked for automatically ([[Security Monitoring]], [[Threat Intelligence]]). An **EDR** agent on each machine records processes and allows isolating it remotely.

### Two times
**MTTD** is the mean time to detect, and **MTTR** the mean time to respond. The damage grows with their sum. Reviewing logs once a month means that an intrusion lasts, on average, at least two weeks before anyone looks.

### Communication
Who speaks, to whom, and through which channel if the mail is compromised. The law may require telling the affected people or the authority ([[Cybercrime Legislation]], [[Data Ethics and Privacy]]). Whoever hears of it from the press stops trusting.

## Examples
**The class case.** A financial company of 300 people. One person falls for a phishing message, the attacker uses a shared administrator account, copies data and encrypts the servers. It is discovered two days later, and the service takes 72 hours to return.

| What was found | Consequence | Correction |
|---|---|---|
| Logs reviewed by hand, monthly | two days without noticing | central collection with alerts |
| Logs on the same servers | the intruder can delete them | send them at once to another system |
| Shared administrator account | nobody knows who did what | personal accounts, second factor ([[Access Control]]) |
| Weekly backup, never tested, in the same office | outdated and incomplete files | [[Business Continuity and Disaster Recovery]] |
| No severity levels, notice by mail | the staff hear late | levels and an alternative channel |
| No drills | 12 hours of confusion in a minor failure | practise twice a year |
| Supplier without an agreement | the attacker moved into the cloud | contacts and duties in the contract |

None of the corrections is about a more expensive antivirus. Almost all are *preparation*.

## See also
[[Digital Forensics]], [[Business Continuity and Disaster Recovery]], [[Security Monitoring]], [[Malware]], [[NIST Cybersecurity Framework]], [[Threat Intelligence]], [[Social Engineering]]
