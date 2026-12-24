---
title: "Access Control"
domain: "Cybersecurity"
course: "Information Security"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Seguridad de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Saltzer and Schroeder, The Protection of Information in Computer Systems (1975); NIST SP 800-162 (ABAC)"
tags: [information-security, security]
---
## Definition
**Access control** decides who can do what with each resource. It has three steps that are often confused:

1. **Identification and authentication**: who are you, and can you prove it?
2. **Authorisation**: are you allowed to do *this*?
3. **Accounting**: what did you do? It leaves a record.

A policy is a function $(\text{subject},\text{action},\text{object})\mapsto\{\text{allow},\text{deny}\}$, and what is not mentioned is denied.

## Properties
### Principles
- **Least privilege**: only what the work needs, only while it needs it.
- **Deny by default**: an oversight closes, and does not open.
- **Separation of duties**: whoever asks for a payment does not approve it.
- **Check on every request**, on the server. Hiding a button is not access control.

### Models
| Model | Decides by | Example |
|---|---|---|
| List (ACL) | person | "Ana can read this file" |
| **Role (RBAC)** | position | "analysts read the sales tables" |
| **Attribute (ABAC)** | conditions | "analysts read rows of their region, in working hours" |

**Why roles.** With $U$ users and $P$ permissions there are up to $U\cdot P$ individual assignments. With $R$ roles there are at most $R(U+P)$, which is smaller if $R$ is small: 500 users, 200 permissions and 10 roles give 7,000 instead of 100,000. More important than the number is that when someone changes position one line changes.

The danger is the opposite one: a role for each exception, until there are more roles than people. Conditions such as region are better as attributes.

### Authentication with more than one factor
Something you know (password), something you have (phone, key), something you are (fingerprint). Two of the *same* kind do not count as two. Passkeys and physical keys resist fake pages. Codes by SMS do not, although they are better than nothing.

### Privileges accumulate
Whoever changes area keeps the old permissions. So accesses have an expiry date, or are reviewed every few months by the **owner** of the data ([[Data Ownership and Stewardship]]). Those who leave lose access on the same day.

### Fine detail in databases
- By **column**: a view without the sensitive columns ([[SQL View]]).
- By **row**: a rule adds a filter to every query.
- A model or an application uses its own user, with its own permissions, and not that of a person. An assistant with access to data must query with the permissions of *whoever asks*. Otherwise it becomes a way around all the controls.

## Examples
```sql
CREATE ROLE analyst;
CREATE VIEW members_analysis AS
    SELECT member_token, age_range, plan, visits FROM members;

GRANT SELECT ON members_analysis TO analyst;    -- not on members
GRANT analyst TO ana;
REVOKE analyst FROM luis;                       -- changed area
```
Ana can analyse and cannot see names. If tomorrow `members` gains a column of injuries, it is not exposed, because the view lists its columns one by one. With `SELECT *` it would depend on the database.

## See also
[[Secrets Management]], [[System Hardening]], [[Sensitive Data Classification]], [[SQL View]], [[Data Governance]], [[Digital Signature Scheme]], [[Cloud Security]], [[AAA Protocols]], [[Information Security Properties]], [[OWASP Top 10]]
