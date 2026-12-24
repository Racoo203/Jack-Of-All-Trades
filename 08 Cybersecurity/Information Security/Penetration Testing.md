---
title: "Penetration Testing"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.2 (ethical hacking) and laboratory on Metasploit; NIST SP 800-115; Penetration Testing Execution Standard"
tags: [information-security, ethical-hacking]
---
## Definition
A **penetration test** simulates a real attack, **with written permission**, to see how far someone could get. It is the main work of **ethical hacking**: the same techniques as an attacker, with another purpose, and with limits agreed beforehand.

What distinguishes it from a crime is the permission and not the intention ([[Cybercrime Legislation]]).

## Properties
### Phases
| Phase | What is done |
|---|---|
| 1. **Agreement** | scope, dates, what is forbidden, emergency contact |
| 2. **Reconnaissance** | *passive* (public sources, without touching the target) and *active* |
| 3. **Scanning** | live machines, ports, versions ([[Port Scanning]], [[Vulnerability Assessment]]) |
| 4. **Exploitation** | check that a vulnerability really serves to enter |
| 5. **Post-exploitation** | what is reached from there: privileges, other machines, data |
| 6. **Report** | summary for management and detail for technicians, with priorities |

At the end everything that was installed is removed. The report is the product: a test without one only leaves the holes.

### What the tester knows
| | Knows | Simulates | Cost |
|---|---|---|---|
| **Black box** | only the scope | an outsider | much time finding what the client already knew |
| **Grey box** | an ordinary account, some documents | an employee or a customer | usually the best value |
| **White box** | everything, including code | a thorough review | finds the most in the time available |

It can also be **external** (from the internet) or **internal** (already within the network).

### Who is who
*White hat*: with permission. *Black hat*: criminal. *Grey hat*: without permission, although without intention to harm. It remains illegal in many countries. *Script kiddie*: uses tools without understanding them.

### Risks of the test
Bringing down a service, seeing personal data, leaving a door open. That is why there are hours, excluded tests (normally [[Denial-of-Service Attack]]), confidentiality agreements, and a telephone that someone answers. If traces of a *real* intruder are found, one stops and warns ([[Incident Response]]).

### Limits
It shows that there *is* a way, and not that there are no more. It lasts one or two weeks and an attacker has months. Finding little may mean a safe system or a short test.

### Laboratory
To practise, one's own isolated virtual machines: Kali Linux with the tools, and Metasploitable, a system that is vulnerable on purpose. The network is configured as **NAT** or *host-only*. With *bridged* mode, the vulnerable machine would be visible to the whole network of the house or of the university.

> [!warning] Course laboratory
> The guide asks for bridged mode for internet access. For a machine that is vulnerable on purpose, NAT gives access without exposing it. The later port activity does ask for a NAT network.

## Examples
**From a version to complete control** (class laboratory, in an isolated network). The scan shows `vsftpd 2.3.4` on port 21. That version was distributed for a few days in 2011 with a **back door** in its code (CVE-2011-2523). Metasploit has a module for it, and the result is a session as `root`.

What a report would say:

| Part | Content |
|---|---|
| Finding | FTP server with a public back door, CVSS 9.8 |
| Evidence | output of `whoami`: `root` |
| Impact | complete control of the machine, without a password |
| Root cause | there is no inventory of versions nor verification of what is downloaded |
| Recommendation | today: turn off the service. Afterwards: replace FTP by SFTP, and verify signatures of the packages |

The root cause is the useful part. It is an attack on the *supply chain*: the program was the official one, and had been altered ([[OWASP Top 10]]).

## See also
[[Vulnerability Assessment]], [[Port Scanning]], [[Common Vulnerability Scoring System (CVSS)]], [[Security Audit]], [[Social Engineering]], [[SQL Injection]], [[CIS Controls]]
