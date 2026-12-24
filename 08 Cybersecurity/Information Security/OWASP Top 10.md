---
title: "OWASP Top 10"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 3, Security Assessment"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides 3.1.2; OWASP Top 10:2021 and OWASP Top 10:2025"
tags: [information-security, web-security]
---
## Definition
The **OWASP Top 10** is a list of the most important categories of risk in web applications, published by the OWASP foundation every three or four years with data from real applications and a survey. It is an awareness document, and not a complete standard for checking an application (that is the **ASVS**).

## Properties
### The 2021 list, as seen in class
| | Category | What fails | Main defence |
|---|---|---|---|
| A01 | Broken access control | a user reaches what is not theirs | check on the server, on each request, and deny by default |
| A02 | Cryptographic failures | data without encryption, weak algorithms, keys in the code | TLS everywhere, key management |
| A03 | Injection | external data are interpreted as instructions | parameterised queries, escaping |
| A04 | Insecure design | the idea is bad, although it is well programmed | threat modelling |
| A05 | Security misconfiguration | default accounts, services left over, detailed errors | repeatable hardening |
| A06 | Vulnerable and outdated components | libraries with known failures | inventory and updates |
| A07 | Identification and authentication failures | weak passwords, sessions that do not expire | second factor, limit of attempts |
| A08 | Software and data integrity failures | updates that are not verified | signatures, protection of the build process |
| A09 | Security logging and monitoring failures | nobody notices | logs with context, alerts |
| A10 | Server-side request forgery (SSRF) | the server is made to request an internal address | list of allowed destinations, network segmentation |

### The 2025 list
<!-- ADDED: later than the course -->
| 2025 | Category | With respect to 2021 |
|---|---|---|
| A01 | Broken access control | same place, and absorbs SSRF |
| A02 | Security misconfiguration | rises from 5 |
| A03 | Software supply chain failures | widens the old A06 |
| A04 | Cryptographic failures | falls from 2 |
| A05 | Injection | falls from 3 |
| A06 | Insecure design | falls from 4 |
| A07 | Authentication failures | same |
| A08 | Software or data integrity failures | same |
| A09 | Security logging and alerting failures | same |
| A10 | Mishandling of exceptional conditions | new |

A number without a year is ambiguous: A03 was injection, and is now the supply chain.

### Insecure design is not a bad implementation
Recovering an account with "your first pet" can be programmed perfectly and is still insecure, because others know the answer. No code scanner finds it.

### Access control: the first
The most common form changes an identifier in the address: `/account?id=41` to `id=42`. The solution is not to hide the number, but to check for each request that the object belongs to whoever asks for it ([[Access Control]]).

### Cross-site scripting (XSS)
An injection whose victim is the *browser* of another user. If a comment contains `<script>` and the page shows it as is, it runs for everyone who reads it, with their session. It is prevented by escaping the output according to the context, with a content policy (CSP) and with `HttpOnly` cookies, which the script cannot read. Since 2021 it is within injection.

### SSRF
The application downloads an address given by the user. The attacker gives an internal one, such as the metadata service of the cloud, which may return credentials. The request comes from *inside*, and the firewall allows it.

### What it does not cover
It is a list of *categories*: "we comply with the Top 10" cannot be verified. Neither does it see the logic of the business, such as a coupon that can be used a thousand times. There are other lists for APIs, mobile and language models.

## Examples
**Classifying cases from the course:**

| Case | 2021 |
|---|---|
| The console of the server keeps the password `admin` | A05 |
| A public computer where the session remains open an hour later | A07 |
| SolarWinds, 2020: a signed update with malicious code reached some 18,000 organisations | A08 (in 2025, also A03) |
| Medical records modified for years without anyone noticing | A09 |
| The page allows entering by HTTP on an open Wi-Fi network | A02 |

## See also
[[SQL Injection]], [[Secure Software Development]], [[Access Control]], [[System Hardening]], [[Transport Layer Security (TLS)]], [[Security Monitoring]], [[Penetration Testing]]
