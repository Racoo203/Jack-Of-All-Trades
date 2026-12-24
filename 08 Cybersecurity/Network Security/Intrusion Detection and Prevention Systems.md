---
title: "Intrusion Detection and Prevention Systems"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Monitoreo y Seguridad Cibernética; NIST SP 800-94; Axelsson, The Base-Rate Fallacy and Intrusion Detection (2000)"
tags: [network-security, intrusion-detection, monitoring]
---
## Definition
An **intrusion detection system (IDS)** observes traffic or machines and *warns* of suspicious activity. A **prevention system (IPS)** is placed in the path and also *blocks* it.

## Properties
### Detecting and preventing
| | IDS | IPS |
|---|---|---|
| Position | receives a copy | in the path of the traffic |
| Reaction | alert | alert and block |
| False positive | wastes an analyst's time | cuts legitimate traffic |
| If it fails | nothing is seen | the traffic stops, or passes unprotected |

It is common to start in detection mode, tune the rules, and then let only the most certain ones block.

### Network and host
**NIDS** sees all the traffic of a segment, and not what is encrypted. **HIDS** runs on a machine and sees files, processes and logs, and an intruder with enough privileges can turn it off.

### By signature or by behaviour
| | Signature | Behaviour (anomaly) |
|---|---|---|
| Compares with | patterns of known attacks | what is normal here |
| New attacks | does not see them | can see them |
| False positives | few | many |
| Needs | updating | learning a clean baseline |

Learning the normal while an intruder is already inside teaches that the intruder is normal. The methods of the second are those of [[Machine Learning]], with classes that are extremely unbalanced.

### The base rate decides
<!-- ADDED: canonical, not in source notes -->
Let $I$ be a real intrusion and $A$ an alert. By [[Bayes' theorem]]
$$
P(I\mid A)=\frac{P(A\mid I)P(I)}{P(A\mid I)P(I)+P(A\mid \bar I)P(\bar I)}.
$$
Intrusions are so rare that even an excellent detector produces almost only false alarms. What must be low is the false positive rate, of the same order as $P(I)$. This is why alerts are combined before calling a person ([[Security Monitoring]]).

## Examples
Ten million events a day, one intrusive in every 100,000. The detector finds 99% of them and has only 0.1% of false positives.

- True alerts: $10^7\cdot10^{-5}\cdot0.99=99$.
- False alerts: about $10^7\cdot0.001=10{,}000$.
- $P(I\mid A)=99/(99+9999.9)\approx0.98\%$.

Of every hundred alerts, one is real. For half of them to be real, the false positive rate would have to fall to about $10^{-5}$, a hundred times lower. The team gets used to ignoring them, and that is how real alerts are lost.

## See also
[[Security Monitoring]], [[Firewall]], [[Honeypot]], [[Bayes' theorem]], [[Classification Metrics]], [[Malware]], [[Threat Intelligence]], [[Port Scanning]], [[Denial-of-Service Attack]]
