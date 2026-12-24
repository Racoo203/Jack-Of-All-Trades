---
title: "Denial-of-Service Attack"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 1, Incident Prevention and Response"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B Module 1 activity (attack scenarios) and Module 4 slides (blockchain security); NIST SP 800-189; RFC 4987 (SYN flooding)"
tags: [network-security, availability, denial-of-service]
---
## Definition
A **denial-of-service attack (DoS)** makes a service unavailable to its users, by exhausting a resource or making it fail. If it comes from many machines at once, it is **distributed (DDoS)**, usually a *botnet* ([[Malware]]). It attacks availability. It does not need to enter the system.

## Properties
### Which resource is exhausted
| Type | Resource | Example | Unit |
|---|---|---|---|
| Volume | the line | UDP flood, amplification | bits per second |
| Protocol | tables of connections | SYN flood | packets per second |
| Application | processor, database | searches that are expensive | requests per second |

The last is the most difficult to distinguish: each request looks legitimate, and a few thousand are enough.

### Amplification
The attacker sends a small question to a third party (DNS, NTP) with the victim's address as sender. The answer, much larger, goes to the victim. With factor $F$, 10 Mbit/s become $10F$. It works because UDP does not check who asks, and is prevented if each network operator discards packets with a source that is not theirs.

### SYN flood
<!-- ADDED: canonical, not in source notes -->
The server reserves memory on receiving a SYN and waits for the third message. If it never arrives, the place stays occupied for $T$ seconds. With a table of $B$ places, $B/T$ false SYN per second are enough to fill it: $1024/60\approx17$. **SYN cookies** solve it: the server does not store anything, and encodes the connection in the sequence number that it returns, with a secret key. Only whoever replies receives a place.

### Defence
- Capacity and distribution among many places (CDN, *anycast*), which absorb the volume.
- Filtering **before** one's own line: a full line is not solved with a firewall behind it. That is why the provider or a specialised service is hired.
- Limits per client, cached answers, and expensive operations only for those who have logged in.
- Turning off what is not essential, so that the rest survives.
- The plan agreed with the provider beforehand ([[Business Continuity and Disaster Recovery]]).

Increasing capacity automatically resists the attack and *pays for it*. A maximum is needed ([[Cloud Scalability]], [[Cloud Cost Management]]).

### Not every fall is an attack
A successful sale and a badly written client that retries without pause produce the same thing. Retries must wait increasingly longer, with a random part.

### In a blockchain
Blocks have fixed size and rhythm. Someone can fill them with their own transactions, and the others wait. The fee is the defence: it makes the attack cost money ([[Blockchain]]).

## Examples
**Dyn, October 2016** (one of the class cases). A botnet of cameras and other household devices with their factory passwords, *Mirai*, attacked a DNS provider. Twitter, Netflix and others stopped being reachable although their servers were working: they shared a dependency. Two lessons: a second DNS provider, and default passwords are a problem for everyone.

## See also
[[Information Security Properties]], [[Firewall]], [[TCP-IP Model]], [[Intrusion Detection and Prevention Systems]], [[Cloud Scalability]], [[Malware]], [[IoT Wireless Security]]
