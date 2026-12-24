---
title: "Internet Anonymity"
domain: "Cybersecurity"
course: "Network Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Dingledine, Mathewson and Syverson (2004), Tor - the second-generation onion router; outline of the MA2005B Module 3 page (3.2.4)"
tags: [network-security, privacy, tor]
---
## Definition
**Anonymity** on the internet is that an observer cannot link an action with a person. It is not the same as **confidentiality**: encrypting hides *what* is said, and anonymity hides *who* speaks with *whom*.

It is always with respect to a set: one is anonymous *among* others who could have done the same (**anonymity set**). A set of one person gives nothing.

## Properties
### What each tool hides
| Tool | The site sees | Whoever runs the network sees | Whom one trusts |
|---|---|---|---|
| Nothing | your address | the sites you visit | everybody |
| Private window | your address | the same | it only erases the local history |
| [[Virtual Private Network (VPN)]] | the address of the VPN | only the VPN | the VPN, which sees everything |
| **Tor** | the address of an exit node | that you use Tor | no single node |

### Onion routing
Tor chooses three nodes. The client encrypts in three layers, and each node removes one:

$$
E_{k_1}\big(\text{to node 2},\,E_{k_2}(\text{to node 3},\,E_{k_3}(\text{to the site},\,m))\big).
$$

- The **entry** knows who you are, and not where you are going.
- The **middle** knows only its two neighbours.
- The **exit** knows the destination, and not who you are. If the site does not use HTTPS, it also reads the content.

No one alone can link both ends.

### Its limit: correlating
Whoever observes the entry *and* the exit does not need to decrypt: the times and volumes coincide. If a fraction $f$ of the capacity belongs to an adversary, a random circuit has both ends compromised with probability approximately $f^2$: with 10 %, one of every hundred. After many circuits it would end up happening. That is why Tor keeps the same **entry guard** for months: most users are never exposed, instead of all being exposed sometime.

### The most common failure is not technical
Logging in with your name, reusing a nickname, the time zone of your posts, your way of writing. The browser is also recognisable by its fonts, screen and settings (*fingerprint*), and that is why Tor Browser tries to make all look the same.

### What it is for
Journalists and sources, victims of violence, people under censorship, and research without warning whoever is being investigated. It also protects criminals. In a [[Penetration Testing]] with permission it is not needed: normally the client must be able to recognise the traffic of the tester.

### Pseudonyms
A [[Bitcoin]] address is a pseudonym, and not anonymity. All its transactions are public and linked, and one identification at an exchange reveals the past as well. It is the problem of re-identification of [[k-Anonymity]].

## Examples
A person consults a page about an illness from the network of their work.

| Uses | The company knows | The page knows |
|---|---|---|
| HTTPS | that they visited that domain | the address of the company |
| HTTPS and VPN | that they use a VPN | the address of the VPN |
| HTTPS and Tor | that they use Tor | an exit node |

In the three cases, if the computer belongs to the company and has monitoring software, the company sees everything. Anonymity begins with the device.

## See also
[[Virtual Private Network (VPN)]], [[Transport Layer Security (TLS)]], [[k-Anonymity]], [[Penetration Testing]], [[Data Ethics and Privacy]], [[Bitcoin]]
