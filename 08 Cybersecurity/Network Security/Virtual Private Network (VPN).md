---
title: "Virtual Private Network (VPN)"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B course outline (Module 3); CCNA Security v2.0, ch. 7; NIST SP 800-77 Rev. 1"
tags: [network-security, vpn]
---
## Definition
A **virtual private network (VPN)** joins two points through a public network with an encrypted and authenticated **tunnel**. Each original packet travels inside another one.

## Properties
### Two uses
- **Site to site**: two offices. The routers do the work and the machines notice nothing.
- **Remote access**: a person connects to the organisation with a program.

### Technologies
| | Layer | Characteristic |
|---|---|---|
| [[IPsec]] | network | the standard between sites, more complex |
| Over TLS (OpenVPN, SSL VPN) | above transport | passes through almost any firewall |
| WireGuard | network | small, modern, fixed algorithms |

GRE and L2TP make tunnels *without* encryption, and are used with IPsec.

### What it protects and what it does not
It protects the traffic **between the ends of the tunnel**. It does not protect beyond the exit, nor a machine that is already infected. A commercial VPN moves the trust from the internet provider to the owner of the VPN. It does not make anyone anonymous.

### Split tunnel
Either all the traffic goes through the tunnel, or only that of the organisation. The second saves capacity. In exchange, the machine is connected to the organisation and to an unknown network at the same time.

### It is a front door
A remote-access VPN gives entry to the internal network, so it needs a second factor, prompt updates and limits to what each person can reach. A trend is *zero trust*: giving access to each application, and not to the whole network ([[Access Control]]).

### Cost in size
The added headers reduce the useful space in each packet. If the MTU is not lowered, large packets are fragmented or lost. The typical symptom is that small pages load and large ones hang.

## Examples
Two offices use `10.1.0.0/16` and `10.2.0.0/16`. A packet from `10.1.0.5` to `10.2.0.9` reaches the first router. The router encrypts it whole and puts it in another one, from its public address to that of the second router. Someone on the way sees two routers talking and how much. They do not see the internal addresses or the content.

If both offices used the same range, the routers would not know where to send the packets. The addresses should be planned beforehand ([[IP Addressing and Subnetting]]).

## See also
[[IPsec]], [[Transport Layer Security (TLS)]], [[Firewall]], [[AAA Protocols]], [[Symmetric Encryption]], [[Public Key Infrastructure (PKI)]], [[Internet Anonymity]]
