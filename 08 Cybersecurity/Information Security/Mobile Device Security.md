---
title: "Mobile Device Security"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2002B"
course_name: "Cryptography and Security Analysis"
course_unit: "Module 4, Application Security"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "NIST SP 800-124 Rev. 2; OWASP Mobile Top 10 (2024)"
tags: [information-security, mobile-security]
---
## Definition
**Mobile security** protects phones and tablets, the data they hold and the applications they run. It differs from that of a server in three things: the device gets lost, it connects to unknown networks, and it mixes personal and work life.

## Properties
### What the system already does
- **Isolation** (*sandbox*): each application has its own space and cannot read that of another.
- **Permissions**: camera, location or contacts are asked for one by one and can be withdrawn.
- **Verified boot**: each stage checks the signature of the next ([[Digital Signature Scheme]]).
- **Encryption of storage**, with a key tied to a security chip and unlocked by the code. That is why the unlock code matters: a four-digit one has only $10^4$ values, and it holds because the chip limits the attempts.

*Rooting* or *jailbreaking* turns off a good part of these barriers.

### In an organisation
A management system (**MDM**) demands a screen lock, updates and encryption, separates the work profile from the personal one, and can erase remotely.

| Model | Device | Tension |
|---|---|---|
| BYOD | the employee's | privacy, variety of models |
| COPE | the company's, with personal use | cost |
| COBO | the company's, only for work | inconvenience |

With a separate work profile, only that part is erased when someone leaves. Erasing personal photos would be a legal problem as well as a discourtesy.

### For whoever develops
- The application runs on a device that belongs to **someone else**. Anything inside it can be extracted, keys included. What matters is decided on the server ([[Secure Software Development]]).
- Tokens go in the system's keystore, and not in a plain file.
- All traffic goes with [[Transport Layer Security (TLS)]].
- Only the permissions needed are requested.

### For whoever uses it
Update, install only from the official store, use a second factor with an application or a passkey, and check permissions from time to time. A stolen phone number (*SIM swapping*) receives the SMS codes of its victim.

## Examples
**A lost work phone.** With a lock, encryption and MDM: it is reported, the work profile is erased, the sessions are closed, and the incident ends there. Without them, whoever finds it has the mail, and with the mail they can reset the passwords of everything else.

## See also
[[Secure Software Development]], [[Access Control]], [[Secrets Management]], [[System Hardening]], [[Wireless Network Security]], [[Social Engineering]]
