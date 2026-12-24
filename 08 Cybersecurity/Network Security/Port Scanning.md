---
title: "Port Scanning"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.1.3 and laboratory on port scanning; Lyon, Nmap Network Scanning, ch. 5; RFC 9293 (TCP)"
tags: [network-security, ethical-hacking, tcp]
---
## Definition
**Port scanning** sends packets to the ports of a machine to find out which services are listening. An IP address identifies the machine, and the port (0 to 65,535) the service within it ([[TCP-IP Model]]). The usual tool is **Nmap**.

It is used to make an inventory of what one exposes, and is also the first step of an attack. Scanning systems of others without permission can bring legal problems.

## Properties
### States
- **Open**: a program accepts connections.
- **Closed**: the machine answers that there is no one there.
- **Filtered**: no answer arrives; probably a [[Firewall]] discards it.

### Types
| Scan | Sends | Open | Closed | Filtered |
|---|---|---|---|---|
| Connect `-sT` | the complete connection | SYN-ACK | RST | silence |
| SYN `-sS` | only SYN, and then RST | SYN-ACK | RST | silence |
| FIN `-sF` | FIN without connection | **silence** | RST | **silence** |
| UDP `-sU` | a datagram | answer or **silence** | ICMP "unreachable" | **silence** |

- **Connect** does not need privileges, and the application records it.
- **SYN** (*half open*) never completes the connection, so many applications do not record it. It needs to create raw packets, that is, to be administrator. It is the default for them.
- **FIN** uses a rule of the standard: a closed port answers RST to an unexpected packet, and an open one ignores it. That is why open and filtered are not distinguished, and Nmap writes `open|filtered`. Windows always answers RST, and there everything appears closed.
- **UDP** has no handshake, and silence is ambiguous.

`-sV` talks with each service to find out its version, and `-O` guesses the operating system by details of its answers.

> [!warning] Course deck
> The slides say that firewalls and IDS do not detect the FIN scan. It could pass through old filters without memory of the connection. A stateful firewall discards a FIN that belongs to no connection, and any current IDS has a rule for it.

### Why UDP takes so long
A closed port answers with an ICMP message, and systems limit how many they send, in Linux about one per second. A thousand closed ports need of the order of a quarter of an hour. That is why only the most probable are scanned.

### Defence
Close what is not used, and that the firewall discards by default. Detection is easy: one source that touches many ports in a short time. A slow scan, from many sources, goes unnoticed. Changing SSH from port 22 to another reduces the noise in the logs, and does not protect.

Scanning oneself from the *outside*, periodically, and comparing with the previous result finds what someone opened without saying so. Search engines such as **Shodan** have already done it for everybody.

## Examples
**The class laboratory**, on a machine that is vulnerable on purpose, 1,000 TCP ports:

| Scan | Result | Time (s) |
|---|---|---|
| Connect | 23 open, 977 closed | 0.11 |
| SYN | the same | 0.23 |
| FIN | the same 23, as `open\|filtered` | 1.38 |
| Versions | the 23 with name and version | 11.68 |
| UDP (reduced range) | 7 ports | 118.10 |

Reading it: Connect and SYN agree, because there is no firewall between them. FIN is slower because it has to wait and repeat where there is silence. And 23 open services on a server is already the finding, before looking for any CVE.

```bash
nmap -sS -sV -p- --open 10.0.2.5 -oX today.xml   # one's own laboratory
ndiff yesterday.xml today.xml                      # what changed
```

## See also
[[TCP-IP Model]], [[Firewall]], [[Penetration Testing]], [[Vulnerability Assessment]], [[Intrusion Detection and Prevention Systems]], [[System Hardening]]
