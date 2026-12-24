---
title: "Secrets Management"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Seguridad de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "NIST SP 800-63B-4 (2025), password verifiers"
tags: [information-security, security, passwords]
---
## Definition
A **secret** is a piece of data that gives access to whoever has it: passwords, API keys, tokens, private keys. **Secrets management** is how they are created, stored, delivered, changed and revoked.

Two different problems:
- **Secrets that your program uses** (the database password): it must be able to *recover* them, so they are encrypted in a secrets manager.
- **Passwords of your users**: you only need to *check* them, so they are never stored, not even encrypted. A hash is stored.

## Properties
### Where not to put them
In the code, in Git, in a notebook, in a [[Docker Containers|Docker image]], in a chat, or in the logs. In Git, deleting the line does not remove it from the history. If a secret has been exposed, **revoke it and create another one**. Cleaning up comes afterwards.

### Where to put them, from least to most
1. A local file outside Git (`.env`), only for development.
2. Environment variables placed by the platform.
3. A **secrets manager** (Vault, or that of each cloud): encrypted, with permissions and a record of who read what.
4. **No secret**: the platform gives the program an identity and temporary credentials that expire in minutes or hours. What does not exist cannot be leaked.

### Limit the damage
One secret for each program and environment, with least privilege ([[Access Control]]) and an expiry date. **Rotation** without stopping the service needs two valid at the same time: create the new one, change the programs, check that nobody uses the old one, revoke it.

### Storing passwords
Store $(s,\ H(s,\text{password}))$, with $s$ a random **salt** for each user and $H$ a function that is *deliberately slow* (Argon2id, scrypt, bcrypt).
- **The salt** makes two equal passwords have different hashes, so that a table calculated beforehand is useless and each user has to be attacked separately.
- **Slowness** multiplies the attacker's cost. With SHA-256 one graphics card tries more than $10^9$ a second. If each attempt takes 0.1 s, it is 10 a second for each processor.

### Length beats complexity
A *random* password of length $L$ over an alphabet of $A$ symbols has $L\log_2A$ bits:

| Password | Bits |
|---|---|
| 8 characters among the 95 printable ones | 52.6 |
| 15 lower-case letters | 70.5 |
| 6 words from a list of 7776 | 77.5 |

This holds only if they are chosen at random. People choose `Password1!`, which meets all the rules of complexity. That is why the current NIST guideline asks for at least 15 characters when the password is the only factor (8 if there is a second), asks for comparison with a list of leaked passwords, and **forbids** composition rules and periodic changes. A change is demanded only if there is evidence of a leak.

## Examples
```python
import hashlib, hmac, os, secrets

db_password = os.environ["DB_PASSWORD"]      # fails at start-up if it is missing: good

def store(password: str):
    salt = secrets.token_bytes(16)
    return salt, hashlib.scrypt(password.encode(), salt=salt, n=2**15, r=8, p=3, maxmem=2**26)

def check(password: str, salt: bytes, saved: bytes):
    h = hashlib.scrypt(password.encode(), salt=salt, n=2**15, r=8, p=3, maxmem=2**26)
    return hmac.compare_digest(h, saved)     # constant time
```
For random numbers use `secrets` and not `random`: the second is predictable after observing enough outputs. In a real system, use the library of the framework and do not write this by hand.

## See also
[[Access Control]], [[System Hardening]], [[Data Protection Techniques]], [[Git and GitHub Workflow]], [[Docker Containers]], [[CI-CD for Machine Learning]], [[Shannon entropy]], [[Cloud Security]], [[Cryptographic Key Management]], [[Cryptographic Hash Function]]
