---
subject: Cryptography and Security Applications
type: MOC
course_code: MA2005B
course_name_es: "Aplicación de criptografía y seguridad"
domain: Cybersecurity
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - information-security
  - network-security
  - blockchain
---
## Where the notes live

The vault is filed by concept, not by course. The notes written for this course carry `course_code: MA2005B`. Much of what it uses (hash functions, signatures, malware, Bitcoin) already had a note from another course, and is linked below. Folders:

- `08 Cybersecurity/Information Security/` (10)
- `08 Cybersecurity/Network Security/` (5)
- `08 Cybersecurity/Cryptography/` (2)
- `07 Finance & Markets/Digital Assets/` (1)

```base
views:
  - type: table
    name: "MA2005B notes"
    filters:
      and:
        - 'note.course_code == "MA2005B"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.course_unit
      - note.status
```

## Concept narrative

[[MOC - Cryptography and Security Analysis]] builds the defences. This course asks what happens around them: how one prepares for failure, how one looks for the holes, and who answers for it.

**Module 1** starts from the assumption that prevention will fail some day. [[Incident Response]] limits the damage and [[Business Continuity and Disaster Recovery]] keeps the organisation working. **Module 2**, [[Digital Forensics]], finds out what happened in a way that a judge can accept.

**Module 3** changes sides. One looks for weaknesses before the attacker: in systems ([[Vulnerability Assessment]], with the [[Common Vulnerability Scoring System (CVSS)|CVSS]] score), in applications ([[OWASP Top 10]]) and in networks ([[Port Scanning]], [[ARP Spoofing]]). [[Penetration Testing]] joins the pieces, and only the written permission separates it from a crime.

**Module 4** applies cryptography without a central authority. Signatures say who orders a payment, hashes in a [[Merkle Tree]] prevent rewriting it, and consensus decides the order among people who do not trust each other ([[Byzantine Fault Tolerance]]).

**Module 5** gives the frame: laws that punish and laws that oblige ([[Cybercrime Legislation]]), and voluntary standards to organise the work ([[NIST Cybersecurity Framework]], [[ISO-IEC 27001]]).

## Concept map

### Module 1: Incident prevention and response
- [[Incident Response]]: prepare, detect, contain, eradicate, recover, learn
- [[Business Continuity and Disaster Recovery]]: RTO and RPO; worst loss $T+c$
- [[Denial-of-Service Attack]]: volume, protocol, application; $B/T$ SYN per second
- [[Malware]]: with WannaCry, Stuxnet and LockBit
- [[Social Engineering]], [[Threat Intelligence]], [[Security Monitoring]]

### Module 2: Digital forensics
- [[Digital Forensics]]: order of volatility, exact copy with hash, chain of custody

### Module 3.1: Vulnerability scanning
- [[Vulnerability Assessment]]: CVE and life cycle of a vulnerability
- [[Common Vulnerability Scoring System (CVSS)]]: $\min(\text{impact}+\text{exploitability},10)$, rounded up
- [[System Hardening]]: what to check on Linux and Windows
- [[OWASP Top 10]]: list of 2021 (course) and of 2025
- [[SQL Injection]]: parameterised queries
- [[Port Scanning]]: connect, SYN, FIN, UDP
- [[ARP Spoofing]]: ARP has no authentication
- [[Man-in-the-Middle Attack]]: encrypting without authenticating is not enough

### Module 3.2: Ethical hacking
- [[Penetration Testing]]: six phases; black, grey and white box
- [[Internet Anonymity]]: Tor, and the $f^2$ of correlation (not in the slides)

### Module 4: Blockchain
- [[Blockchain]]: public, private, hybrid, consortium; when it is worth it
- [[Cryptographic Hash Function]], [[Digital Signature Scheme]], [[RSA Cryptosystem]]
- [[Merkle Tree]]: proof of inclusion with $\lceil\log_2n\rceil$ hashes
- [[Zero-Knowledge Proof]]: completeness, soundness, zero knowledge; Schnorr
- [[Byzantine Fault Tolerance]]: $n\ge3f+1$
- [[Bitcoin]], [[Proof of Work]], [[Proof of Stake]] (with DPoS and proof of history)
- [[Smart Contract]]: languages and reentrancy

### Module 5: Legislation
- [[Cybercrime Legislation]]: Budapest, Mexico, GDPR, PIPEDA
- [[NIST Cybersecurity Framework]]: six functions since 2024
- [[ISO-IEC 27001]]: certifiable management system; 93 controls
- [[Data Ethics and Privacy]]

## Key dependency chains

```text
hash -> Merkle tree --------+
signature -> transaction ---+--> blockchain -> smart contract
Byzantine generals -> PoW, PoS, BFT --+
discrete log -> Schnorr -> zero-knowledge proof -> rollups

TCP/IP -> port scan -> versions -> CVE -> CVSS -> order of the fixes
                          \-> exploitation -> post-exploitation -> report
ARP -> spoofing -> man in the middle -> (stopped by) TLS with certificates

preparation -> detection -> containment -> recovery -> lessons
                   \-> preserve evidence -> forensics -> legislation
```

## Exam focus

**High priority**
- Find the failures of a plan and propose a concrete correction for each one
- Read a CVSS vector and say which metric makes the score rise
- What each type of scan answers for an open, closed and filtered port
- Why a parameterised query prevents injection
- Phases of a penetration test, and black, grey and white box
- Types of blockchain, and when a database is better

**Typical questions**
- In which function of the NIST CSF does a vulnerability assessment fall? (Identify)
- Compare the tables of ARP before and after the attack, and say who the attacker is
- Order these sources of evidence by volatility
- Compare security in a blockchain with that of a company network
- Which laws apply to a given case, and what the organisation must do

## Open questions

- [ ] Canvas has no slides for Module 2 (forensics) nor for 3.2.4 (anonymity). [[Digital Forensics]] and [[Internet Anonymity]] follow the outline and standard references. What was covered in class?
- [ ] The decision chart of blockchain is an image without text. The questions in [[Blockchain]] are the usual ones, and may not be the same.
- [ ] The FIN scan is presented as undetectable. It is not, for a current firewall or IDS ([[Port Scanning]]).
- [ ] The example of injection with `SLEEP(10)` does not return the records ([[SQL Injection]]).
- [ ] The slides on blockchain say that the address *is* the public key, that signing is encrypting the hash, and that data cannot be changed. The corrections are in [[Blockchain]].
- [ ] The slides on wireless networks give 256-bit keys for TKIP. It uses RC4 with 128-bit keys ([[Wireless Network Security]]).
- [ ] The material is from 2024. Since then the OWASP list (2025), the Mexican data protection law (2025) and the end of ISO 27001:2013 have changed. The notes give both versions. Legal statements are as of December 2026.
- [ ] The team reports were not used as a source of facts, only as a list of topics and for the laboratory measurements.

## Glossary (ES → EN)

| Español | English note |
|---|---|
| respuesta a incidentes | [[Incident Response]] |
| plan de contingencia, continuidad del negocio | [[Business Continuity and Disaster Recovery]] |
| denegación de servicio | [[Denial-of-Service Attack]] |
| cómputo forense, cadena de custodia | [[Digital Forensics]] |
| escaneo de vulnerabilidades | [[Vulnerability Assessment]] |
| escaneo de puertos | [[Port Scanning]] |
| envenenamiento de ARP | [[ARP Spoofing]] |
| hombre en el medio | [[Man-in-the-Middle Attack]] |
| hackeo ético, pruebas de penetración | [[Penetration Testing]] |
| caja negra, gris y blanca | [[Penetration Testing]] |
| anonimato | [[Internet Anonymity]] |
| cadena de bloques | [[Blockchain]] |
| contrato inteligente | [[Smart Contract]] |
| prueba de conocimiento cero | [[Zero-Knowledge Proof]] |
| generales bizantinos | [[Byzantine Fault Tolerance]] |
| delitos informáticos | [[Cybercrime Legislation]] |
| sistema de gestión de seguridad de la información | [[ISO-IEC 27001]] |
