---
title: "Business Continuity and Disaster Recovery"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 1, Incident Prevention and Response"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B Module 1 page and case study on a contingency plan; NIST SP 800-34 Rev. 1"
tags: [information-security, availability, business-continuity]
---
## Definition
**Business continuity** is the ability to keep working, perhaps with less, while something important has failed. **Disaster recovery** is its technical part: returning systems and data to their place. The **contingency plan** writes both down.

Two numbers define what is needed:
- **RTO** (*recovery time objective*): how long the service can be down.
- **RPO** (*recovery point objective*): how much work can be lost, measured in time.

## Properties
### Where the numbers come from
From the business, and not from IT. The **business impact analysis** asks for each process: how much is lost for each hour without it, and from which moment is the damage irreversible? The shop needs an RTO of minutes. The payroll can wait three days, except on the 14th.

### RPO fixes the backup, RTO fixes the infrastructure
With a backup every $T$ hours that takes $c$ hours to finish, the worst loss is $T+c$. A daily backup cannot give an RPO of one hour, however fast it is restored.

| Strategy | Typical RTO | Cost |
|---|---|---|
| Backup, and buy when it is needed (**cold site**) | days | low |
| Minimum equipment prepared (**warm site**) | hours | medium |
| Copy running in another place (**hot site**) | minutes or less | high |

The best one is that with the least *total* cost: what the preparation costs plus the expected loss. It is the calculation of [[Vulnerability, Threat and Risk]].

### Replicating is not making a backup
A replica copies everything immediately, including the deletion by mistake and the encryption by ransomware. It protects from a machine failing, and not from an error. Both are needed.

### Copies that work
Rule 3-2-1 ([[Malware]]): three copies, two media, one far away. And two conditions that are forgotten:
- **One copy that cannot be modified** or that is offline, because the attacker looks for the backups first.
- **Restoring regularly.** What is tested is the *restoration*, with a stopwatch. A backup that has never been restored is a hypothesis.

### Availability of a chain and of redundant parts
If the service needs $n$ independent components at the same time, $A=\prod A_i$. If $k$ copies suffice with one alive, $A=1-\prod(1-A_i)$. Five components of 99.9 % in series give 99.5 %, some 44 hours down a year. With independent failures, two copies of 99 % give 99.99 %. Two copies in the same building are not independent.

### Drills
From less to more: reading the plan together, a simulated case around a table, restoring one system, switching everything to the other site. A plan that has not been practised has wrong phone numbers.

## Examples
**The class case.** An online shop:

| Its plan | Problem | Improvement |
|---|---|---|
| Daily backup in the same data centre | a fire or ransomware takes both | another place, and one unalterable copy |
| Recovery in 48 hours by a supplier | two days without sales | warm site for the shop and the payments |
| Reports of attacks reviewed quarterly | up to three months late | alerts at the moment |
| Notice only by mail | the mail may be what has failed | telephone list and another channel |
| One drill a year | it is forgotten, and people change | quarterly for the critical part |

**Is the warm site worth it?** Each hour costs \$2,000, and a serious failure is expected every 4 years. With 48 hours, the expected loss is $48\cdot2000/4=\$24{,}000$ a year. With 4 hours, \$2,000. The saving is \$22,000 a year: it is worth it if it costs less.

## See also
[[Incident Response]], [[Information Security Properties]], [[Vulnerability, Threat and Risk]], [[Malware]], [[Cloud Scalability]], [[Object Storage]], [[CIS Controls]]
