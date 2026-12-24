---
title: "TCP-IP Model"
domain: "Computer Science & Data Engineering"
course: "Computer Networks"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Kurose and Ross, Computer Networking: A Top-Down Approach, 8e, ch. 1; RFC 1122"
tags: [computer-networks, networking, protocols]
---
## Definition
The **TCP/IP model** organises communication between computers into layers. Each one uses the service of the layer below and offers another to the one above, without knowing how it is done inside.

| Layer | Role | Unit | Examples |
|---|---|---|---|
| Application | what the program wants to say | message | HTTP, DNS, SSH |
| Transport | between programs, by **port** | segment | TCP, UDP |
| Internet | between networks, by **IP address** | packet | IP, ICMP |
| Link | between neighbours, by **MAC address** | frame | Ethernet, Wi-Fi |

The OSI model has seven layers. "Layer 3" and "layer 7" in the names of products refer to OSI: network and application.

## Properties
### Encapsulation
Each layer adds its header to what it receives from above. On the way, a router only opens up to the IP header. At the destination they are removed in reverse order.

### What changes on the way
The MAC addresses change at every hop, because they only name neighbours. The IP addresses remain from end to end, except where there is NAT.

### TCP and UDP
| | TCP | UDP |
|---|---|---|
| Connection | yes, three messages (SYN, SYN-ACK, ACK) | no |
| Lost data | retransmitted | lost |
| Order | guaranteed | no |
| Good for | web, mail, files | voice, games, DNS |

### Where each protection goes
| Layer | Mechanism | Protects |
|---|---|---|
| Application | PGP | one message, from person to person |
| Above transport | [[Transport Layer Security (TLS)]] | one connection |
| Internet | [[IPsec]] | all the traffic between two points |
| Link | WPA2, WPA3 | only the stretch by radio |

The lower the layer, the more it covers without changing programs. The higher, the closer to the true ends. That is why there is TLS inside a Wi-Fi network that is already encrypted: the encryption of the Wi-Fi ends at the access point.

### It was not designed with enemies in mind
IP does not check the source address, and ARP and DNS believe the first answer. Many attacks use this trust, and the mechanisms of the table were added later.

## Examples
Opening `https://example.com`:

1. **DNS** (UDP 53) turns the name into an IP address.
2. **TCP** opens a connection to port 443.
3. **TLS** agrees on keys and checks the certificate.
4. **HTTP** asks for the page, inside the encrypted channel.

Each packet crosses several routers, chosen as [[IP Routing]] explains.

## See also
[[IP Addressing and Subnetting]], [[IP Routing]], [[Firewall]], [[Transport Layer Security (TLS)]], [[IPsec]], [[Wireless Network Security]], [[Port Scanning]], [[ARP Spoofing]]
