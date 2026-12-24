---
title: "Honeypot"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Monitoreo y Seguridad Cibernética (topic list); Spitzner, Honeypots (2002)"
tags: [network-security, intrusion-detection, deception]
---
## Definition
A **honeypot** is a system with no real use that is left to be attacked. As nobody has a legitimate reason to touch it, **every connection is suspicious**. Several together form a honeynet.

## Properties
### Why it is useful
It avoids the problem of the base rate ([[Intrusion Detection and Prevention Systems]]): there is no normal traffic to be separated from the bad. It gives few alerts and almost all matter. It also records how the attacker works, which feeds [[Threat Intelligence]].

### By interaction
| | Low | High |
|---|---|---|
| What it is | a program that imitates a service | a real system |
| Learns | who tries, and with which passwords | tools and behaviour |
| Risk | low | the attacker can use it against others |
| Recognised as false | more easily | with difficulty |

### By place
**Outside**, facing the internet, it receives constant automatic noise and serves for research. **Inside** it should receive nothing, so one touch means that someone is already in the network. For most organisations the second is worth more.

### Smaller versions
A **honeytoken** is false data: a key, a record in a table, a document. If someone uses it, there was a leak. They cost almost nothing.

### Precautions
It must be isolated, with its outgoing traffic limited, watched, and with no real data. It does not replace other controls: it only sees whoever touches it.

## Examples
A file `passwords-backup.txt` on a shared folder holds an account that exists only to be watched. No employee uses it. The day someone tries to log in with it, the machine from which they do so is known, and that the shared folder was read.

## See also
[[Intrusion Detection and Prevention Systems]], [[Threat Intelligence]], [[Security Monitoring]], [[Firewall]]
