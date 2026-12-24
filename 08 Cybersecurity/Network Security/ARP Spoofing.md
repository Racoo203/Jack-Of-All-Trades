---
title: "ARP Spoofing"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.1.3 and laboratory on ARP spoofing; RFC 826 (ARP)"
tags: [network-security, man-in-the-middle, arp]
---
## Definition
**ARP** translates IP addresses into MAC addresses within a local network. **ARP spoofing**, or cache poisoning, sends false answers so that others associate the IP of a victim with the attacker's MAC. Their traffic then passes through the attacker: it is a way of achieving a [[Man-in-the-Middle Attack]].

## Properties
### How ARP works
1. $A$ wants to send to `192.168.0.5` and does not know its MAC.
2. It asks everyone: "who has `192.168.0.5`?" (*broadcast*).
3. The owner answers with its MAC.
4. $A$ stores it in its table for some minutes.

### The weakness
The protocol, of 1982, has no authentication. Anyone can answer, and many systems accept an answer **although they have not asked**. There is no way to check it: the last one to speak wins.

### The attack
The attacker $E$ tells $A$ "the IP of $B$ is at my MAC", and tells $B$ "the IP of $A$ is at my MAC". It repeats it every few seconds, because the entries expire and the true owner may speak. If $E$ forwards the packets, no one notices. If it does not, it is a [[Denial-of-Service Attack]].

### Scope
Only within the same local network, because ARP does not cross routers. It is enough to be on the same Wi-Fi network. If the victim is impersonated before the *router*, one sees all their traffic to the internet.

### What is seen
What travels without encryption: FTP, HTTP, DNS. With [[Transport Layer Security (TLS)]] one sees with whom they talk and not what they say, and altering it breaks the connection.

### Defence
| Measure | Where |
|---|---|
| **Dynamic ARP inspection**: the switch compares each answer with the addresses that DHCP assigned | managed switches |
| Network segmentation, client isolation in Wi-Fi | network |
| Static entries for the router | few machines; does not scale |
| Detection: an IP that changes MAC, or a MAC with several IPs | `arpwatch`, IDS |
| **Encrypt from end to end** | everywhere, and does not depend on the network |

The last one is the important one: one assumes that the network is hostile.

In IPv6 there is no ARP. Its substitute, NDP, has the same problem.

## Examples
**The laboratory**, with invented addresses. Before and after, in the tables of the victims:

| Table of | Entry | Before | After |
|---|---|---|---|
| Client (.7) | server .5 | `…:be:b4` | `…:55:a6` |
| Server (.5) | client .7 | `…:1a:b5` | `…:55:a6` |

`…:55:a6` is the machine at .6, the attacker. The sign is this: in the client's table, .5 and .6 have the **same MAC**. A captured FTP session shows the user and the password in plain text. With SFTP only encrypted bytes would be seen.

## See also
[[Man-in-the-Middle Attack]], [[TCP-IP Model]], [[Transport Layer Security (TLS)]], [[Wireless Network Security]], [[Intrusion Detection and Prevention Systems]], [[IP Addressing and Subnetting]]
