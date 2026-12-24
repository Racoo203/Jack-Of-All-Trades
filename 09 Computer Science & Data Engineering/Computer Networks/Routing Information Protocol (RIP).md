---
title: "Routing Information Protocol (RIP)"
domain: "Computer Science & Data Engineering"
course: "Computer Networks"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Challenge, Security Audit"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B routing activity (RIP v2); RFC 2453"
tags: [computer-networks, networking, routing, cisco]
---
## Definition
**RIP** is a distance-vector routing protocol. Every 30 seconds each router tells its neighbours to which networks it can get and in how many **hops**. Each one keeps the best option:
$$
d_x(y)=\min_{v\in N(x)}\{1+d_v(y)\}.
$$
It is the Bellman-Ford equation, solved by all the routers at the same time. The maximum is 15 hops, and 16 means *unreachable*.

## Properties
### Convergence
If at the start each router only knows itself, after $k$ exchanges it knows the best paths of up to $k$ hops. Good news travels one hop per exchange.

### Bad news travels slowly
Take three routers in a line, $A-B-C$. To get to $C$, $A$ needs 2 hops and $B$ needs 1. The link $B-C$ falls. $B$ loses its route, but $A$ still says "I get there in 2", without explaining that it was *through B*. $B$ believes it and notes 3. $A$ hears 3 and notes 4. The distances rise one by one:
$$
(d_A,d_B):(2,3),(4,3),(4,5),(6,5),\dots,(16,16).
$$
Meanwhile the packets bounce between both. It is called **counting to infinity**, and it is why infinity is as small as 16.

### Remedies
- **Split horizon**: a route is not told to the neighbour from whom it was learnt. It solves the case above, and not loops of three or more routers.
- **Route poisoning**: a fallen route is announced at once with 16.
- **Hold-down timers**: for a time, news about a fallen route is not believed.
- **Triggered updates**: changes are announced without waiting the 30 seconds.

### Versions
| | RIPv1 | RIPv2 |
|---|---|---|
| Sends the mask | no | yes, allows VLSM |
| Sends to | everyone (broadcast) | routers only (`224.0.0.9`) |
| Authentication | no | yes, optional |

### When to use it
To learn, and in very small networks. Its metric ignores speed: one slow hop beats two fast ones. In organisations OSPF is used, which knows the whole map ([[IP Routing]]).

## Examples
**Four routers in a line, A-B-C-D.** Distances known by A:

| Exchanges | to B | to C | to D |
|---|---|---|---|
| 1 | 1 | 16 | 16 |
| 2 | 1 | 2 | 16 |
| 3 | 1 | 2 | 3 |

**Configuration on Cisco:**

```text
router rip
 version 2
 no auto-summary
 network 192.168.10.0
 network 10.0.0.0
 passive-interface GigabitEthernet0/0
```
`no auto-summary` prevents it from announcing `10.0.0.0/8` when it only has a part of it. `passive-interface` stops announcements towards the users' network.

## See also
[[IP Routing]], [[Shortest Path Problem]], [[Dijkstra's Algorithm]], [[IP Addressing and Subnetting]], [[TCP-IP Model]]
