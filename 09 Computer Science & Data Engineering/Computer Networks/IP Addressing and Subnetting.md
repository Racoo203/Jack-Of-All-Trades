---
title: "IP Addressing and Subnetting"
domain: "Computer Science & Data Engineering"
course: "Computer Networks"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Challenge, Security Audit"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B routing and ACL activities; RFC 4632 (CIDR); RFC 1918"
tags: [computer-networks, networking, ip]
---
## Definition
An **IPv4 address** has 32 bits, written as four numbers from 0 to 255. Its first part names the **network** and the rest the **machine**. The **prefix** `/n` says that the first $n$ bits are the network. The **mask** is the same, written with $n$ ones followed by zeros.

## Properties
### Calculating
With prefix $n$ there are $h=32-n$ bits for machines.

- Addresses in the block: $2^h$. Usable: $2^h-2$, because the first names the network and the last is for broadcast.
- Network address: `address AND mask`.
- Broadcast: the network with the $h$ last bits set to one.
- Two machines are on the same network if `AND` with the mask gives the same. If not, they need a router.

A block always starts at a multiple of its size.

### Dividing
Borrowing $s$ bits gives $2^s$ subnets with prefix $n+s$. With **VLSM** each subnet has its own size. They are assigned from the largest to the smallest, so that the blocks fit.

### Summarising
Consecutive networks that form a complete block are announced as a single one, with a shorter prefix. That keeps routing tables small, and it is the idea behind the wildcard of an [[Access Control List (Networking)]].

### Private addresses
`10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16` are not routed on the internet. **NAT** translates them to a public one when leaving. It hides the internal machines, but it is not a security measure: the one that filters is the [[Firewall]].

### IPv6
It has 128 bits, so NAT is not needed and each local network is a `/64`. Every machine may have a public address, and then the firewall rules for IPv6 matter as much as those for IPv4. Forgetting them is a common mistake.

### Dividing is also protecting
Traffic between subnets passes through a router or a firewall, where it can be filtered. Within one subnet the machines see each other directly.

## Examples
**Four departments in `192.168.10.0/24`.** Two bits are borrowed, and the mask of `/26` is `255.255.255.192`:

| Subnet | Usable | Broadcast |
|---|---|---|
| `192.168.10.0/26` | .1 to .62 | .63 |
| `192.168.10.64/26` | .65 to .126 | .127 |
| `192.168.10.128/26` | .129 to .190 | .191 |
| `192.168.10.192/26` | .193 to .254 | .255 |

Each has $2^6-2=62$ machines. Address `.77` is in the second one, because $64\le77<128$.

```python
import ipaddress
net = ipaddress.ip_network("192.168.10.0/24")
[str(s) for s in net.subnets(new_prefix=26)]
ipaddress.ip_address("192.168.10.77") in ipaddress.ip_network("192.168.10.64/26")   # True
```

## See also
[[TCP-IP Model]], [[IP Routing]], [[Access Control List (Networking)]], [[Firewall]], [[Virtual Private Network (VPN)]]
