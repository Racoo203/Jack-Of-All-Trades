---
title: "Cybercrime Legislation"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 5, Legislation"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides, Legislación en Ciberseguridad, and case studies; Council of Europe, ETS No. 185; Código Penal Federal, arts. 211 bis 1 to 211 bis 7; GDPR art. 33 and 83"
tags: [information-security, legislation, privacy]
---
## Definition
A **cybercrime** is an offence against computer systems or data, or committed by means of them. The laws that concern security are of three types:

1. **Criminal**: which acts are punished (entering without permission, damaging data).
2. **Data protection**: what whoever holds personal data must do.
3. **Sectoral**: obligations of banks, telecommunications or health.

The first pursue the attacker. The other two oblige the *victim organisation*, and an incident can activate all three.

*The legal situation described is that of December 2026. It is a study note, and not legal advice.*

## Properties
### Budapest Convention
Convention on Cybercrime of the Council of Europe, signed on 23 November 2001 and in force since 2004. It is the first binding treaty on the matter, open to other countries. It has more than 80 parties. It does three things:

- **It defines offences** that each country must include in its law: illegal access (art. 2), illegal interception (3), data interference (4), system interference (5), misuse of devices (6), forgery and fraud by computer, and others.
- **It gives tools to investigate**, such as ordering that data be preserved before they are deleted.
- **It organises cooperation** among countries, with a contact available at any hour.

**Mexico is an observer**: it has been invited to accede, and has not done so.

### United Nations Convention
<!-- ADDED: later than the course -->
Adopted in December 2024 and opened for signature in Hanoi in October 2025. It needs 40 ratifications to enter into force, and in mid-2026 it had three. Its critics fear that it will serve to pursue the press and dissidents.

### Mexico
There is **no general cybersecurity law**. There have been many initiatives since 2018 and none has been approved. What does exist:

| Law | What it says |
|---|---|
| Federal Criminal Code, 211 bis 1 | modifying or destroying information without authorisation: 6 months to 2 years; knowing or copying it: 3 months to 1 year |
| 211 bis 2 and 3 | the same in systems of the State: greater penalties |
| 211 bis 4 and 5 | in the financial system |
| LFPDPPP (2025) | personal data held by private parties ([[Data Ethics and Privacy]]) |
| Rules of the CNBV and the Bank of Mexico | controls and notification of incidents in banks and payments |

Article 211 bis 1 requires that the system be **protected by some security mechanism**. A server without a password would leave a gap: it is an additional reason, legal, for having controls.

> [!warning] Course deck
> The slides cite the data protection law of 2010 and the INAI as the authority. The law was replaced in March 2025, and the INAI disappeared. Its functions are now those of the Secretaría Anticorrupción y Buen Gobierno. The article numbers of the slides (19 and 21) are those of the 2010 law.

### Europe: GDPR
A breach must be notified to the authority within **72 hours** of becoming aware of it, and to the people if the risk for them is high. The fines reach 20 million euros or 4 % of annual worldwide turnover, **whichever is greater**. It applies outside Europe if goods or services are offered to people who are there. Consent is one of six legal bases, and not the only one.

### Canada: PIPEDA
Federal law for the private sector, based on ten principles: accountability, consent, limiting collection, access.

### Why so few are condemned
- **Attribution**: an address identifies a machine, often of another victim.
- **Jurisdiction**: the attacker, the server and the victim are in three countries.
- **Evidence**: the logs last weeks, and the request between countries takes months. It must be obtained well ([[Digital Forensics]]).
- **Reporting**: many companies do not report.

### Permission is what matters
The same scan is work or an offence depending on whether there is written authorisation. Good intentions do not replace it ([[Penetration Testing]]).

## Examples
| Case | What happened | Legal result |
|---|---|---|
| **WannaCry**, 2017 | a worm with ransomware uses a Windows failure that had had a patch for two months; more than 200,000 machines in some 150 countries | the United States charged a North Korean citizen in 2018, who has not been tried |
| **Cambridge Analytica**, 2018 | data of up to 87 million Facebook users used for political advertising | fine of 5,000 million dollars by the FTC to Facebook in 2019, and of 500,000 pounds in the United Kingdom |
| **SPEI**, 2018 | false transfers through the connection of several Mexican banks to the payment system; about 300 million pesos | the central bank reinforced its rules for participants |
| **LockBit**, 2024 | ransomware rented to others | international operation *Cronos*: servers seized and arrests |

WannaCry shows the limit of treaties: the accused is in a country that does not take part. What would have avoided it was not legal. It was an update.

## See also
[[Digital Forensics]], [[Data Ethics and Privacy]], [[ISO-IEC 27001]], [[NIST Cybersecurity Framework]], [[Incident Response]], [[Penetration Testing]], [[Malware]]
