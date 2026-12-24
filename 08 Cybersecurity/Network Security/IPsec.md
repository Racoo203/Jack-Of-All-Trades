---
title: "IPsec"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B course outline (Module 3); CCNA Security v2.0, ch. 7; RFC 4301, RFC 4303, RFC 7296"
tags: [network-security, vpn, ipsec]
---
## Definition
**IPsec** is a set of protocols that protects IP packets with encryption and authentication. As it works in the network layer, the applications need no change.

## Properties
### The pieces
| Piece | Role |
|---|---|
| **ESP** | encrypts and authenticates the packet |
| **AH** | only authenticates, headers included. Hardly used |
| **IKE** | authenticates the ends and agrees on keys |
| **SA** | the agreement: algorithms, keys and lifetime, one for each direction |

AH includes the source address, so it fails if a NAT changes it on the way.

### Transport and tunnel
- **Transport mode**: protects the content and keeps the original header. Between two machines.
- **Tunnel mode**: protects the *whole* packet and adds a new header. Between routers, for a [[Virtual Private Network (VPN)]].

### Establishing the connection
1. Some traffic matches the policy ("from this network to that one").
2. **IKE, first phase**: the ends agree on algorithms, run [[Diffie-Hellman Key Exchange]] and authenticate each other with a shared password or with certificates ([[Digital Certificate]]). The result is a protected channel.
3. **Second phase**: through that channel they create the SAs that will protect the data.
4. Data travels with ESP. The keys are renewed from time to time.

Diffie-Hellman alone does not say *with whom* the key was agreed. Without the authentication of step 2, someone in the middle would agree on one key with each end.

### Every property has its piece
| Property | In IPsec |
|---|---|
| Confidentiality | AES |
| Integrity and origin | HMAC-SHA-256, or the tag of GCM ([[Message Authentication Code (HMAC)]]) |
| Authentication of the ends | certificates or shared password |
| Agreement on keys | Diffie-Hellman, group 14 or higher, or elliptic curves |
| Against replay | a sequence number in each packet |

Today IKEv2 and AES-GCM are chosen. DES, 3DES, MD5 and groups 1, 2 and 5 of Diffie-Hellman are too weak.

## Examples
**Order of the headers with ESP:**

```text
Original:   | IP | TCP | data |
Transport:  | IP | ESP | TCP | data | ESP trailer | tag |
                       [---- encrypted ---------]
Tunnel:     | new IP | ESP | IP | TCP | data | ESP trailer | tag |
                           [------- encrypted -----------]
```
In tunnel mode the internal addresses are encrypted too.

**The usual cause of failure** when configuring one is that the two ends do not match in some parameter: algorithm, group, networks protected or password. The log of the IKE phase in which it stops says where to look.

## See also
[[Virtual Private Network (VPN)]], [[Transport Layer Security (TLS)]], [[Diffie-Hellman Key Exchange]], [[Message Authentication Code (HMAC)]], [[Public Key Infrastructure (PKI)]], [[TCP-IP Model]]
