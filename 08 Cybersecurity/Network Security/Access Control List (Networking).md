---
title: "Access Control List (Networking)"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B ACL exercise; Cisco IOS documentation, Configuring IP Access Lists"
tags: [network-security, firewall, cisco]
---
## Definition
An **access control list (ACL)** on a router is an ordered list of rules that allow or deny packets by their addresses, protocol and ports. It is a packet filter without state ([[Firewall]]).

It shares its name with the ACL of files, which says which *people* can use a resource ([[Access Control]]).

## Properties
### How it is evaluated
From top to bottom. **The first rule that matches decides**, and the rest are not read. At the end there is an invisible rule that denies everything. So a list with only `deny` lines blocks all the traffic, and more specific rules go first.

### Wildcard mask
It says which bits of the address must match: $0$ means "compare" and $1$ means "ignore". For a network it is the inverse of the subnet mask:
$$
\text{wildcard}=255.255.255.255-\text{mask}.
$$
For a `/24` it is `0.0.0.255`. `host X` abbreviates `X 0.0.0.0`, and `any` abbreviates `0.0.0.0 255.255.255.255`.

### Covering a range with one line
A block of $2^h$ consecutive addresses is one line if it starts at a multiple of $2^h$. Otherwise it is divided into several. See [[IP Addressing and Subnetting]].

### Two kinds
| | Standard (1-99) | Extended (100-199) |
|---|---|---|
| Looks at | source only | source, destination, protocol, ports |
| Goes | near the **destination** | near the **source** |

The standard one near the source would block that source towards everywhere. The extended one is precise, and near the source it avoids carrying traffic that will be thrown away.

### Applying it
It does nothing until it is applied to an interface and a direction, `in` or `out`. There is at most one per interface, direction and protocol.

## Examples
**The class exercise**: deny traffic from the networks `195.100.32.0` to `195.100.63.0` towards the network `210.200.15.0`, and allow the rest.

The third byte goes from 32 to 63, which is 32 values starting at a multiple of 32. In binary they are `001xxxxx`: the first three bits are fixed and five vary. The wildcard of that byte is $2^5-1=31$, and the last byte is free:

```text
access-list 100 deny ip 195.100.32.0 0.0.31.255 210.200.15.0 0.0.0.255
access-list 100 permit ip any any

interface GigabitEthernet0/0
 ip access-group 100 in
```
It assumes that the destination is a `/24`, since the statement gives no mask. Without the `permit` line the invisible rule would cut everything else. The block is `195.100.32.0/19`, from `195.100.32.0` to `195.100.63.255`.

## See also
[[Firewall]], [[IP Addressing and Subnetting]], [[Access Control]], [[TCP-IP Model]], [[IP Routing]]
