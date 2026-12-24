---
title: "Firewall"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B slides, Monitoreo y Seguridad Cibernética; NIST SP 800-41 Rev. 1"
tags: [network-security, firewall]
---
## Definition
A **firewall** controls the traffic between zones with different levels of trust, following rules. It lets through what is allowed and rejects the rest.

## Properties
### By how much they look at
| Type | Decides by | Limitation |
|---|---|---|
| Packet filter | addresses, ports, protocol, one packet at a time | does not know whether a packet answers something |
| **Stateful** | the same, remembering open connections | does not see the content |
| Application (proxy, WAF) | the content of one protocol, such as HTTP | one for each protocol, slower |
| **Next generation (NGFW)** | application, user, content, known attacks | cost, and encrypted traffic |

The packet filter is an [[Access Control List (Networking)]].

### By where they are
- **Network**: between two networks. It protects all the machines behind it.
- **Host**: on the machine itself. It also protects from its neighbours, and travels with the laptop.
- **Cloud**: rules of the provider around the virtual machines ([[Cloud Security]]).

They complement each other. If only the border is protected, whoever gets in moves freely.

### Why state matters
To let internal users browse, a filter without state must accept *any* packet from port 443 outside to high ports inside, and an attacker can choose their source port. A stateful one records the outgoing connection and admits only its answers. The rule becomes "from inside to outside, yes; from outside, only what was asked for".

### Zones
A typical design has three: **outside**, **inside** and a **DMZ** for servers that must be reached from outside.

| From / to | Outside | DMZ | Inside |
|---|---|---|---|
| **Outside** | | only the published ports | no |
| **DMZ** | what is needed | | only what is needed, port by port |
| **Inside** | yes, with limits | yes | |

If the web server falls, the attacker is in the DMZ, and not beside the accounts.

### Rules
They are read in order and the first that matches decides. The last one denies everything. Rules accumulate for years: each one should have an owner, a reason and a date of review. A general rule placed before a specific one leaves it without effect.

### What it does not do
It does not stop what comes through an allowed port, nor a user who opens an attachment, nor traffic that does not pass through it. Inspecting encrypted traffic requires opening it with an own certificate on all the machines, with costs in privacy and a new sensitive point.

## Examples
Rules for a small network with a web server in the DMZ:

| # | From | To | Port | Action |
|---|---|---|---|---|
| 1 | any | web server | 443 | allow |
| 2 | web server | database | 5432 | allow |
| 3 | inside | outside | 80, 443 | allow |
| 4 | administration | web server | 22 | allow |
| 5 | any | any | any | deny and record |

The database accepts only the web server, and SSH only the administration network.

## See also
[[Access Control List (Networking)]], [[Intrusion Detection and Prevention Systems]], [[Virtual Private Network (VPN)]], [[TCP-IP Model]], [[System Hardening]], [[Cloud Security]], [[Port Scanning]], [[Denial-of-Service Attack]]
