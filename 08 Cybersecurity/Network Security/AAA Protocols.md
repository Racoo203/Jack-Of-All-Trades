---
title: "AAA Protocols"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 3, Network Security"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2002B course outline (Module 3); RFC 2865 (RADIUS); RFC 8907 (TACACS+)"
tags: [network-security, aaa, authentication]
---
## Definition
**AAA** means *authentication, authorisation and accounting*. The concepts are in [[Access Control]]. The **AAA protocols** let many devices (routers, access points, VPN) consult **one central server**, instead of each keeping its own list of users.

Three parties take part: the user, the network device (AAA client) and the server.

## Properties
### RADIUS and TACACS+
| | RADIUS | TACACS+ |
|---|---|---|
| Transport | UDP 1812 and 1813 | TCP 49 |
| Obscures | only the password | the whole body |
| Authentication and authorisation | together | separate |
| Typical use | access of users to the network | administration of devices |
| Origin | open standard | Cisco |

TACACS+ can authorise *command by command*: an operator may look at the configuration and not change it.

<!-- ADDED: canonical, not in source notes -->
### Its cryptography is old
Both rely on MD5 and a shared secret. In 2024 the Blast-RADIUS attack used MD5 collisions to forge answers of acceptance ([[Cryptographic Hash Function]]). The solution is to carry them inside [[Transport Layer Security (TLS)]] or [[IPsec]], and meanwhile demand the message authenticator attribute.

### 802.1X
It controls the entrance to the network, by cable or by Wi-Fi. The port only lets the authentication pass until the server accepts. The server can also answer which network segment corresponds to that person.

### If the server falls
Nobody can enter, not even to repair it. So there are two servers, and one local account for emergencies on each device, with a long password that is kept safe and whose use raises an alert.

### Accounting
It records who entered, when, and what they did. It is evidence, and it is sent to [[Security Monitoring]]. With shared accounts such as `admin` it says nothing.

## Examples
Outline on a Cisco router: first the server, then a local account as a fallback.

```text
aaa new-model
aaa authentication login default group tacacs+ local
aaa authorization exec default group tacacs+ local
aaa accounting exec default start-stop group tacacs+
```
`local` is used only if the server **does not answer**. If it answers "no", the attempt ends there.

## See also
[[Access Control]], [[Wireless Network Security]], [[Virtual Private Network (VPN)]], [[Security Monitoring]], [[Secrets Management]]
