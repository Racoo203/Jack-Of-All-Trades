---
title: "Threat Intelligence"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Monitoreo y Seguridad Cibernética; NIST SP 800-150; Bianco, The Pyramid of Pain (2013)"
tags: [information-security, threat-intelligence]
---
## Definition
**Threat intelligence** is information about attackers, their methods and their targets, analysed so that it helps to *decide*. A list of a million addresses is data. "This group attacks companies like ours through this VPN, and this is how it is detected" is intelligence.

## Properties
### The intelligence cycle
1. **Direction**: which decision will it help with?
2. **Collection**: own logs, open sources, sharing communities, commercial services.
3. **Processing**: cleaning, translating to one format, removing duplicates.
4. **Analysis**: what does it mean for us?
5. **Dissemination**: to whoever decides, in their language.
6. **Feedback**: was it useful? It returns to step 1.

The first step is the one most often skipped. Without a question, everything is collected and nothing is used.

### Levels
| Level | For whom | Example |
|---|---|---|
| Strategic | management | ransomware is growing in our sector |
| Operational | security team | a campaign under way |
| Tactical | defenders | techniques they use, described in MITRE ATT&CK |
| Technical | tools | addresses, domains, hashes of files |

<!-- ADDED: canonical, not in source notes -->
### Not all indicators are worth the same
Changing the hash of a file costs an attacker nothing. Changing an address costs a little. Changing their *way of working* costs a lot. So detecting behaviour lasts longer than blocking lists, although it is harder. This idea is known as the *pyramid of pain*.

### Integration
Indicators enter the firewall and the detection system automatically, with an expiry date, because an address that was malicious last year may belong to someone else today. **STIX** is the common format to describe them, and **TAXII** the protocol to exchange them. **OpenCTI**, the platform seen in class, stores and relates them as a graph.

### Active defence
It means making the attacker's work harder *inside one's own network*, for example with a [[Honeypot]]. It does not mean attacking back, which is illegal and usually hits a third party whose machine was being used.

## Examples
A bulletin says that a group enters through an unpatched mail server and then creates a scheduled task to stay.

- *Technical*: block its 12 addresses. Useful for some days.
- *Tactical*: alert on any new scheduled task on a server. Useful for years, and against other groups as well.
- *Strategic*: replace the mail server. The decision belongs to management.

## See also
[[Security Monitoring]], [[Intrusion Detection and Prevention Systems]], [[Honeypot]], [[Vulnerability, Threat and Risk]], [[Malware]], [[Incident Response]]
