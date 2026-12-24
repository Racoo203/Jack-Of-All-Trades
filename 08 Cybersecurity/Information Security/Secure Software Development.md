---
title: "Secure Software Development"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 4, Application Security"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "OWASP Top 10; NIST SP 800-218 (SSDF); CIS Controls v8, control 16"
tags: [information-security, application-security]
---
## Definition
**Secure software development** builds security into each stage of a program instead of testing it at the end. Fixing a weakness in the design costs an edit. Fixing it in production costs an incident.

## Properties
### By stage
| Stage | Practice |
|---|---|
| Requirements | which data does it handle, and who should not see it? |
| Design | threat modelling |
| Code | safe functions, review by another person |
| Build | automatic analysis, control of dependencies |
| Test | tests of misuse, not only of use |
| Operation | logs, updates, a channel to report failures |

### Threat modelling
Draw how data flows, and mark where it crosses from one zone of trust to another. At each crossing, ask with **STRIDE** which property could fail:

| Threat | Property it breaks |
|---|---|
| Spoofing | authentication |
| Tampering | integrity |
| Repudiation | non-repudiation |
| Information disclosure | confidentiality |
| Denial of service | availability |
| Elevation of privilege | authorisation |

It is the table of [[Information Security Properties]] read from the attacker's side.

### The root of most failures: mixing data and code
SQL injection, command injection and cross-site scripting are the same error. Text from outside ends up being interpreted as instructions. The solution is the same too: **keep them separate**, with parameterised queries and automatic escaping of the output. Filtering "bad" characters always leaves out some case.

### Rules that prevent the most
- Everything that arrives from outside is validated **on the server**, against what *is allowed*.
- Permission is checked on every request and for every object. Whoever may see invoice 41 may not be allowed to see 42 ([[Access Control]]).
- Secrets are not in the code ([[Secrets Management]]).
- Errors are shown to the user without details and recorded completely.
- Dependencies are fixed, reviewed and updated ([[System Hardening]]).
- Cryptography comes from a library.

### Automatic tools
**SAST** reads the code, **DAST** tests the running application, and **SCA** compares the dependencies with known vulnerabilities. They run on every change, as in [[CI-CD for Machine Learning]]. They find patterns, and they do not find that a business rule is missing.

## Examples
The same query, vulnerable and safe:

```python
# the text becomes part of the instruction
cur.execute(f"SELECT * FROM users WHERE name = '{name}'")

# the instruction is fixed and the text travels separately
cur.execute("SELECT * FROM users WHERE name = %s", (name,))
```
In the second one the database receives the instruction already closed. Whatever `name` contains, it is only a value to compare with.

## See also
[[Information Security Properties]], [[Access Control]], [[Secrets Management]], [[System Hardening]], [[Test Case Design]], [[Mobile Device Security]], [[OWASP Top 10]], [[SQL Injection]]
