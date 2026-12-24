---
title: "IP Routing"
domain: "Computer Science & Data Engineering"
course: "Computer Networks"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Challenge, Security Audit"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B routing activity; Kurose and Ross, Computer Networking, 8e, ch. 5; Cisco IOS documentation"
tags: [computer-networks, networking, routing, cisco]
---
## Definition
**Routing** decides where each packet goes next. Each router looks up the destination in its **routing table** and sends the packet to the next neighbour. Nobody knows the whole way: each hop decides only the following one.

## Properties
### Where the routes come from
| Type | Origin | Good for |
|---|---|---|
| Connected | the router's own interfaces | always there |
| **Static** | written by a person | few networks, no change |
| **Default** | `0.0.0.0/0`, "everything else" | the exit to the internet |
| **Dynamic** | a protocol between routers | many networks, changes |

A static route does not react by itself: if the link falls on the other side, it keeps sending packets into a hole. In exchange it uses no resources and does not listen to anyone.

### Choosing among several
1. **Longest prefix**: the most specific one wins, always. The default route is `/0`, so it is used only when no other matches.
2. If the prefix is the same and the *source* is different, the lowest **administrative distance** (Cisco: connected 0, static 1, OSPF 110, RIP 120).
3. If the protocol is the same as well, the lowest **metric**.

### Dynamic protocols
| Family | Each router knows | Algorithm | Example |
|---|---|---|---|
| Distance vector | what its neighbours tell it | Bellman-Ford, distributed | [[Routing Information Protocol (RIP)]] |
| Link state | the complete map | [[Dijkstra's Algorithm]] | OSPF |
| Path vector | the complete path to each network | policies | BGP, between organisations |

All look for a [[Shortest Path Problem|shortest path]]. What changes is how the information is shared.

### Security
A router that believes any neighbour can be deceived with false routes. Neighbours authenticate each other with a keyed code ([[Message Authentication Code (HMAC)]]), and no announcements are sent through interfaces with users.

## Examples
**Longest prefix.** With this table:

| Destination | Next hop |
|---|---|
| `0.0.0.0/0` | A |
| `10.0.0.0/8` | B |
| `10.1.0.0/16` | C |

a packet for `10.1.2.3` matches all three and goes to C, one for `10.9.9.9` goes to B, and one for `8.8.8.8` to A.

**On a Cisco router**, a static route and a default one:

```text
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 0.0.0.0 0.0.0.0 203.0.113.1
show ip route
```
The return way has to exist as well. The most frequent error in the laboratory is configuring only one router: the ping arrives and the answer does not know how to come back.

## See also
[[IP Addressing and Subnetting]], [[Routing Information Protocol (RIP)]], [[Shortest Path Problem]], [[Dijkstra's Algorithm]], [[TCP-IP Model]], [[Access Control List (Networking)]]
