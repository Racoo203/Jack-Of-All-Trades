---
subject: Cryptography and Security Analysis
type: MOC
course_code: MA2002B
course_name_es: "Análisis de criptografía y seguridad"
domain: Cybersecurity
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - cryptography
  - network-security
  - information-security
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA2002B` in its frontmatter (plus `course_name` and `course_unit`), so this page is the course index. Concept folders holding its notes:

- `08 Cybersecurity/Cryptography/` (13: Classical, Symmetric, Hashing and Authentication, Public-Key)
- `08 Cybersecurity/Network Security/` (11)
- `08 Cybersecurity/Information Security/` (9)
- `09 Computer Science & Data Engineering/Computer Networks/` (3)
- `01 Mathematical Foundations/Number Theory/` (3)

Three more notes come from this batch without a course code, because the material does not cover them: [[Block Cipher Modes of Operation]], [[Social Engineering]] and [[TCP-IP Model]].

```base
views:
  - type: table
    name: "MA2002B notes"
    filters:
      and:
        - 'note.course_code == "MA2002B"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.course_unit
      - note.status
```

## Concept narrative

The course asks how to protect an organisation, and goes from the goals to the tools. **Module 1** states the goals: the five [[Information Security Properties]], and what endangers them ([[Vulnerability, Threat and Risk]], [[Malware]]).

**Module 2** gives the mathematical mechanisms. Number theory supplies operations that are easy forwards and hard backwards. On them rests [[Public-Key Cryptography]], which solves the delivery of keys that [[Symmetric Encryption]] leaves open. A [[Cryptographic Hash Function]] gives integrity, with a key it becomes an [[Message Authentication Code (HMAC)|HMAC]], and with a private key a signature. [[Public Key Infrastructure (PKI)]] answers the last question: whose key is it?

**Module 3** puts those pieces to work on a network. [[Transport Layer Security (TLS)]] and [[IPsec]] combine all of them. [[Firewall|Firewalls]] decide what passes, and detection systems watch what did pass.

**Module 4** goes to the applications and the devices. The **challenge** applies everything to a real company: a [[Security Audit]] with the [[CIS Controls]] as reference.

The algebra behind Module 2 is developed in [[MOC - Modern Algebra for Cryptography]].

## Concept map

### Module 1: Introduction to information security
- [[Information Security Properties]]: confidentiality, integrity, availability, authentication, non-repudiation
- [[Vulnerability, Threat and Risk]]: risk = likelihood and impact; $\mathrm{ALE}=\mathrm{SLE}\cdot\mathrm{ARO}$
- [[Malware]]: by how it spreads and by what it does; backups 3-2-1
- [[Social Engineering]]: phishing and defences that do not depend on attention (not in the slides)

### Module 2: Number theory
- [[Fundamental Theorem of Arithmetic]]: unique factorisation, gcd and lcm
- [[Extended Euclidean Algorithm]], [[Modular Inverse]], [[Congruence Relation]] (from MA2006B): $7^{-1}\equiv23\pmod{160}$
- [[Euler's Totient Function]], [[Fermat-Euler Theorem]] (from MA2006B): $a^{\varphi(n)}\equiv1$
- [[Modular Exponentiation]]: square and multiply, $5^{38}\equiv4\pmod{11}$
- [[Primitive Root]]: generators of $U(p)$, $\varphi(p-1)$ of them

### Module 2: Cryptography
- [[Cryptanalysis]]: Kerckhoffs, attack models, meet in the middle
- [[Classical Ciphers]]: substitution, transposition, Vigenère, Enigma
- [[One-Time Pad]]: $c=m\oplus k$, perfect secrecy and its price
- [[Symmetric Encryption]]: one shared key, $n(n-1)/2$ keys for $n$ people
- [[Data Encryption Standard (DES)]]: 56 bits, weak keys, 3DES and why it was withdrawn
- [[Advanced Encryption Standard (AES)]]: blocks of 128 bits, 10 to 14 rounds
- [[Block Cipher Modes of Operation]]: ECB, CBC, CTR, GCM (not in the slides)
- [[Stream Cipher]]: RC4, A5, ChaCha20
- [[Cryptographic Key Management]]: life of a key, comparable lengths
- [[Cryptographic Hash Function]]: one way, collisions in $2^{n/2}$
- [[Message Authentication Code (HMAC)]]: integrity and origin with a shared key
- [[Public-Key Cryptography]]: which key for which purpose
- [[RSA Cryptosystem]], [[Diffie-Hellman Key Exchange]], [[ElGamal Encryption]], [[Discrete Logarithm Problem]], [[Digital Signature Scheme]] (from MA2006B)
- [[Digital Certificate]]: identity and public key, signed
- [[Public Key Infrastructure (PKI)]]: CA, RA, chain of trust, topologies

### Module 3: Network security
- [[Firewall]]: packet filter, stateful, application, next generation; DMZ
- [[Access Control List (Networking)]]: first match decides; wildcard `0.0.31.255`
- [[Transport Layer Security (TLS)]]: handshake and record
- [[Virtual Private Network (VPN)]]: site to site and remote access
- [[IPsec]]: ESP, AH, IKE; transport and tunnel
- [[AAA Protocols]]: RADIUS, TACACS+, 802.1X
- [[Wireless Network Security]]: WEP to WPA3
- [[IoT Wireless Security]]: Bluetooth and LoRaWAN
- [[Intrusion Detection and Prevention Systems]]: signature and behaviour, base rate
- [[Honeypot]]: any connection is suspicious
- [[Security Monitoring]]: logs, correlation, SIEM
- [[Threat Intelligence]]: the intelligence cycle, OpenCTI

### Module 4: Application security
- [[Access Control]], [[System Hardening]], [[Secrets Management]] (already in the vault): access control and operating system
- [[Secure Software Development]]: STRIDE, separate data and code
- [[Mobile Device Security]]: isolation, permissions, MDM

### Challenge: security audit
- [[Security Audit]]: inventory, evaluation, mitigation, presentation
- [[CIS Controls]]: 18 controls, 153 safeguards, IG1 with 56
- [[Vulnerability Assessment]]: Nessus, order of the fixes

### Networking activities
- [[TCP-IP Model]]: layers and where each protection goes (not in the slides)
- [[IP Addressing and Subnetting]]: $2^h-2$ usable addresses
- [[IP Routing]]: static, default, dynamic; longest prefix
- [[Routing Information Protocol (RIP)]]: distance vector, 15 hops

## Key dependency chains

```text
Congruences -> Euclid -> modular inverse ----> RSA --------+
Fermat-Euler -> modular exponentiation -> discrete log -> DH |
                                                             v
hash -> HMAC                              public-key cryptography
  \-> signature -> certificate -> PKI ----------+            |
symmetric encryption (AES) -> modes (GCM) --+   |            |
                                            v   v            v
                                          TLS, IPsec -> VPN

TCP/IP -> addressing -> routing -> ACL -> firewall -> IDS/IPS -> monitoring
assets -> vulnerabilities -> risk -> CIS Controls -> audit -> mitigation plan
```

## Exam focus

**High priority**
- The five properties, and which mechanism gives each one
- Inverse with the extended Euclidean algorithm; powers with Fermat
- Which key is used to encrypt, to sign, to verify
- Differences between hash, HMAC and signature
- DES, 3DES and AES: key, block, rounds
- ACL: wildcard mask and order of the rules

**Typical questions**
- Find the inverse of 11 modulo 20, or explain why 15 has none modulo 30 ($\gcd=15$)
- Verify $a^k\bmod p$ by reducing the exponent
- Write an ACL that covers a range of networks with one line
- Classify an incident by the property it broke and propose controls
- Compare IDS with IPS, and signature with behaviour

## Open questions

- [ ] Canvas does not have the decks of firewall technologies (CCNA Security ch. 4), VPN and IPsec (ch. 8) or Module 4. The notes [[Firewall]], [[IPsec]], [[Virtual Private Network (VPN)]], [[Transport Layer Security (TLS)]], [[AAA Protocols]], [[Secure Software Development]] and [[Mobile Device Security]] follow the course outline and standard references. Was anything else covered?
- [ ] In [[RSA Cryptosystem]] and [[Digital Signature Scheme]] (MA2006B), the worked example signs with $e=7$ and verifies with $d=23$, against the definition in the same notes. With $n=187$, signing $m=8$ with $d$ gives $8^{23}\equiv83$, and $83^7\equiv8$ verifies it. Was the exchange intended in the exercise?
- [ ] The ACL exercise does not give the mask of `210.200.15.0`. The answer assumes `/24`.
- [x] Incident response, forensics, CVSS and port scanning belong to the next course: [[MOC - Cryptography and Security Applications]].

## Glossary (ES → EN)

| Español | English note |
|---|---|
| disponibilidad, integridad, confidencialidad, no repudiación | [[Information Security Properties]] |
| amenaza, vulnerabilidad, riesgo | [[Vulnerability, Threat and Risk]] |
| cifrado, encriptación simétrica | [[Symmetric Encryption]] |
| llave, clave pública y privada | [[Public-Key Cryptography]] |
| función hash, resumen | [[Cryptographic Hash Function]] |
| firma digital | [[Digital Signature Scheme]] |
| certificado digital | [[Digital Certificate]] |
| infraestructura de llave pública | [[Public Key Infrastructure (PKI)]] |
| tociente de Euler | [[Euler's Totient Function]] |
| exponenciación binaria | [[Modular Exponentiation]] |
| raíz primitiva | [[Primitive Root]] |
| cortafuegos | [[Firewall]] |
| lista de control de acceso | [[Access Control List (Networking)]] |
| detección, prevención de intrusiones | [[Intrusion Detection and Prevention Systems]] |
| inteligencia de amenazas | [[Threat Intelligence]] |
| código malicioso | [[Malware]] |
| enrutamiento | [[IP Routing]] |
| plan de mitigación | [[Security Audit]] |
