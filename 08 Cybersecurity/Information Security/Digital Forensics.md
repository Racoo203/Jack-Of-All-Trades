---
title: "Digital Forensics"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 2, Digital Forensics"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "NIST SP 800-86; RFC 3227, Guidelines for Evidence Collection and Archiving; ISO/IEC 27037; outline of the MA2005B Module 2 page"
tags: [information-security, digital-forensics]
---
## Definition
**Digital forensics** obtains, preserves and analyses evidence from devices and networks to establish what happened, in such a way that another expert could repeat it and a judge could accept it.

It is not running an antivirus and saying whether there is something. It is a formal investigation that ends with a report.

## Properties
### Stages
1. **Identification**: which devices, accounts and logs may contain evidence.
2. **Preservation**: isolate and document the state in which it is found.
3. **Acquisition**: make an exact copy.
4. **Analysis**: on the copy, *never* on the original.
5. **Documentation and presentation**: what was found, how, and what cannot be concluded.

### Order of volatility
First what disappears soonest:

| Order | Source | Lasts |
|---|---|---|
| 1 | processor registers and cache | nanoseconds |
| 2 | memory, processes, open connections | until it is turned off |
| 3 | temporary files | hours or days |
| 4 | disk | years, but it is overwritten |
| 5 | remote logs, backups | according to policy |

Hence the first question on arriving at a machine that is on: is the memory needed? It may contain the key of an encrypted disk.

### Exact copy and hash
A **forensic image** copies the disk bit by bit, including the free space, with a *write blocker* that prevents modifying the original. The hash of the original and of the copy are calculated. If they are the same, the copy is faithful, by the second preimage resistance of the [[Cryptographic Hash Function]]. Repeated at the end, it shows that the analysis altered nothing.

The hash does not prove that the evidence had not been manipulated *before* the acquisition.

### Chain of custody
A record without gaps: who had the evidence, since when, where, what for, and to whom they gave it. An interval without explanation allows questioning everything, although nothing happened.

### Deleted is not erased
On deleting, the file system only marks the space as free. The content remains until something writes over it, and can be recovered by looking for the characteristic beginning of each format (*carving*). In solid-state disks, the TRIM command does erase the blocks shortly after, so there recovery is much less likely.

### By environment
| Environment | What is looked at | Difficulty |
|---|---|---|
| Computer | disk, registry, history, memory | encrypted disks |
| Mobile | applications, location, copies in the cloud | locked, encrypted, and can be erased remotely: it is isolated in a bag that blocks the signal |
| Network | captured traffic, logs of [[Firewall]], DNS, flows | encrypted traffic: one sees *who with whom and how much*, and not what |
| Cloud | logs of the provider | there is no access to the disk, and it is kept for a limited time |

### Timeline
The central product. It joins the times of files, logs and messages. It needs all the clocks to be compared and the same time zone. File times can be falsified, so one looks for agreement among independent sources.

### Permission
It requires authorisation from the owner or a judge. Evidence obtained illegally may be worthless, and personal data that are irrelevant to the case are respected.

### Tools
Autopsy (disks), Volatility (memory), Wireshark (network), FTK Imager and `dd` (images). The tool finds; the person interprets.

## Examples
**Checking a copy:**

```bash
sha256sum /dev/sdb                     # original, behind a write blocker
dd if=/dev/sdb of=case7.img bs=4M conv=noerror,sync status=progress
sha256sum case7.img                    # must be the same
```
With `conv=noerror,sync` an unreadable sector is filled with zeros. Then the hashes differ, and the report must say so.

**A timeline** (invented):

| Time (UTC) | Source | Fact |
|---|---|---|
| 14:02 | mail | arrives `invoice.zip` |
| 14:05 | registry | a program of the file is executed |
| 14:06 | DNS | query to a domain created the day before |
| 14:31 | server log | access with the same account to the shared folder |
| 15:10 | firewall | 4 GB go out to an external address |

What can be stated: 4 GB went out. *Which* files, only if another source says so.

## See also
[[Incident Response]], [[Cryptographic Hash Function]], [[Security Monitoring]], [[Malware]], [[Cybercrime Legislation]], [[TCP-IP Model]]
