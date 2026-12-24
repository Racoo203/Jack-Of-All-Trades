---
title: "Social Engineering"
domain: "Cybersecurity"
course: "Information Security"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "NIST SP 800-63B-4 (phishing resistance); CIS Controls v8, control 14"
tags: [information-security, phishing]
---
## Definition
**Social engineering** gets a person to give away information or access through deception, instead of breaking the technology. Its most common form is **phishing**: a message that pretends to come from someone trusted.

## Properties
### Variants
| Name | What it is |
|---|---|
| Phishing | mass messages |
| Spear phishing | prepared for one person, with true details |
| Smishing, vishing | by SMS, by telephone |
| Business email compromise | "the director" asks for an urgent transfer |
| Pretexting | an invented story, such as "I'm from support" |
| Baiting | a USB drive left in the car park |

### Why it works
It uses normal reactions: urgency, authority, fear, curiosity and the wish to help. Attentive people fall too, if it reaches them at a bad moment. So the defence cannot consist of asking everyone never to make a mistake.

With $n$ people and a probability $p$ that each one falls, the probability that *someone* does is $1-(1-p)^n$. With $p=0.03$ and 100 people it is 95%. Training lowers $p$. The system has to withstand one falling.

### Defences that do not depend on attention
- **Passkeys or physical keys**: the key signs only for the true domain, and a false page gets nothing. SMS codes *can* be forwarded in real time.
- **SPF, DKIM and DMARC** in the mail, which make it hard to forge the sender's domain.
- **Confirmation through another channel** for payments and changes of bank account, and two people to approve.
- **Least privilege** ([[Access Control]]), so that one account does not give everything.

### And those that do
Short and frequent practice, and an easy way to report. It matters more that someone reports in five minutes than that nobody ever clicks. If the person who made a mistake is punished, the next one will keep quiet.

## Examples
**A false invoice.** A supplier "changes its bank account" by mail. The message comes from the supplier's true mailbox, which was stolen, so the technical filters see nothing wrong. A call to the number *already in the records*, not to the one in the message, stops it.

## See also
[[Malware]], [[Access Control]], [[Secrets Management]], [[Digital Certificate]], [[Information Security Properties]], [[CIS Controls]], [[Incident Response]]
