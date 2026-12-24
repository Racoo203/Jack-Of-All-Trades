---
title: "System Hardening"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Seguridad de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "CIS Benchmarks; NIST SP 800-123, Guide to General Server Security"
tags: [information-security, security]
---
## Definition
**Hardening** is reducing the **attack surface** of a system: everything through which someone could enter. It consists of removing what is not used, configuring safely what remains, and keeping it like that.

Default configurations are designed to work at the first attempt, and not to be safe.

## Properties
### What is done
| Layer | Measures |
|---|---|
| System | uninstall what is not needed, update, no direct administrator login |
| Network | all ports closed except those needed; the database is never reachable from the internet |
| Application | change default passwords, turn off debug mode, limit the size and rate of requests |
| Data | encryption, permissions, backups *that have been tested by restoring them* |
| Accounts | least privilege, second factor ([[Access Control]]) |
| Observation | central logs that an intruder cannot delete, alerts |

### Several layers
If an attack must pass $m$ independent controls and each fails with probability $q_i$, all fail with probability $\prod q_i$. Three controls that fail 10% of the time give 0.1%. The hypothesis of independence is the weak point: if the same administrator password opens all three, there is *one* control.

### Patches, in order
Not all can be applied at once. First what is **already being exploited** and is reachable from the internet, then the rest by severity. The severity score alone is misleading: a critical failure in a component that is not reachable can wait longer than a medium one on the public page.

### Configuration as code
Hardening by hand is lost at the next reinstallation. It is written in files (images, scripts), reviewed in Git and applied to all equally. Then the difference between what is deployed and what is written can be measured. Public guides such as the CIS Benchmarks serve as a list to start from.

### Dependencies are part of the surface
Most of the code of a project was written by others. Fixed versions ([[Python Project Structure]]), automatic warnings of vulnerabilities, small base images, and care with names: `reqeusts` is not `requests`. In machine learning, the *models* downloaded are also code if they come in `pickle`. Prefer formats with data only, such as `safetensors`.

### What to look at on each system
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
To *check* a machine (one's own, or with permission):

| Question | Linux | Windows |
|---|---|---|
| Version and patches | `uname -a`, `apt list --upgradable` | `systeminfo`, `Get-HotFix` |
| Who has an account | `/etc/passwd` | `net user` |
| Who is administrator | `getent group sudo` | `net localgroup administrators` |
| What is listening | `ss -tulpn` | `netstat -ano` |
| Which services run | `systemctl list-units --type=service` | `Get-Service` |
| What runs by itself | `crontab -l`, `/etc/cron.*`, timers | `schtasks /query` |
| Firewall | `nft list ruleset` or `iptables -L` | `Get-NetFirewallProfile` |
| Policy and audit | `/etc/ssh/sshd_config`, `journalctl` | `gpresult /r`, `auditpol /get /category:*` |

In Windows, Microsoft's *Security Compliance Toolkit* compares the configuration with a recommended one.

> [!warning] Course deck
> `/etc/shadow` does not contain *encrypted* passwords, but their **hashes**, with salt and a slow function. There is no key with which to recover them. Only the administrator can read it, because with the hashes passwords can be tested offline.

One takes the output once when the system is in order and compares later: the *difference* is what matters.

## Examples
**Hardening the service** of [[Model Serving API]]:

| Before | After |
|---|---|
| runs as administrator | own user without privileges |
| full base image | `slim` image, without compilers |
| port open to the internet | behind a gateway with TLS and authentication |
| `/docs` public | only on the internal network |
| no limit | 100 requests a minute for each client, body up to 10 kB |
| writable disk | read only |

```bash
docker run --read-only --tmpfs /tmp --cap-drop ALL \
  --security-opt no-new-privileges --memory 512m --pids-limit 100 \
  -p 127.0.0.1:8080:8000 churn-api:3
```
If someone manages to execute code inside, they find a system where they cannot write, without privileges and with little memory. It does not prevent the entry. It limits what comes next.

## See also
[[Access Control]], [[Secrets Management]], [[Docker Containers]], [[Data Protection Techniques]], [[Model Serving API]], [[Data Governance]], [[CIS Controls]], [[Vulnerability Assessment]], [[Firewall]], [[Port Scanning]], [[OWASP Top 10]]
