---
title: "Byzantine Fault Tolerance"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "MA2005B"
course_name: "Cryptography and Security Applications"
course_unit: "Module 4, Blockchain"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2005B slides, Blockchain Pt. 2 and 3; Lamport, Shostak and Pease (1982), The Byzantine Generals Problem; Castro and Liskov (1999), Practical Byzantine Fault Tolerance"
tags: [digital-assets, blockchain, consensus, distributed-systems]
---
## Definition
A **Byzantine fault** is that of a participant who may do *anything*: stop, lie, or say different things to different people. A system is **Byzantine fault tolerant (BFT)** if the honest participants reach the same decision although up to $f$ of the $n$ are Byzantine.

The **Byzantine generals problem**: several generals surround a city and must all attack or all withdraw. They communicate by messengers, and some are traitors. It is required that
1. all the loyal ones decide the same (**agreement**);
2. if the commander is loyal, they do what the commander ordered (**validity**).

## Properties
### With unsigned messages, $n\ge3f+1$
**Three generals with one traitor cannot.** Lieutenant 1 receives "attack" from the commander, and "the commander told me to withdraw" from lieutenant 2. There are two possibilities:
- lieutenant 2 is the traitor, and by validity one has to attack;
- the commander is the traitor and said different things.

Lieutenant 1 sees *exactly the same* in both. In the first they must attack. In the second, by symmetry, lieutenant 2 (who heard "withdraw" from the commander) must withdraw, and there is no agreement. $\blacksquare$ The general case is reduced to this one by grouping the $n\le3f$ generals into three camps.

### With signatures it is easier
If the messages are signed ([[Digital Signature Scheme]]), no one can invent what another said, and the traitor is discovered with their own signature. If in addition the messages arrive within a known time, it can be solved with any number of traitors.

### In a real network, again $3f+1$
If there is no limit to how long a message takes, one cannot distinguish whoever is slow from whoever is silent. $f$ may not answer, so one can only wait for $n-f$. Of these, $f$ may be lying. For the honest ones to be a majority, $n-2f>f$, that is, $n\ge3f+1$, *also with signatures*.

With $n=3f+1$ decisions need $2f+1$ votes. Two such groups share at least $2(2f+1)-(3f+1)=f+1$ members, so at least one honest one, who does not vote for two things. That is why there are no two contradictory decisions.

| $n$ | Faults tolerated | Votes needed |
|---|---|---|
| 4 | 1 | 3 |
| 7 | 2 | 5 |
| 100 | 33 | 67 |

If the faults are only stops and not lies, $2f+1$ suffice.

### Two families in blockchains
| | BFT voting | Longest chain (Nakamoto) |
|---|---|---|
| Example | PBFT, Tendermint, Hyperledger Fabric (since version 3) | [[Bitcoin]] |
| Participants | known, or by stake | anyone, by [[Proof of Work]] |
| Assumption | fewer than $\frac13$ are bad | less than $\frac12$ of the power |
| Finality | immediate | probabilistic: it grows with each block |
| If the network divides | stops | continues, with two branches |
| Messages | up to $n^2$ in each round | few |

Ethereum combines the two: it advances with a chain, and finalises with votes of $\frac23$ of the stake ([[Proof of Stake]]).

### Proof of work is not in itself the consensus
It makes having many identities cost something: without it, one person with a million computers would have a million votes (**Sybil attack**). The consensus is given by the rule of following the chain with the most work.

> [!warning] Course deck
> The slides say that Ethereum 2.0 "will" use proof of stake. The change took place in September 2022.

## Examples
**Four generals, one traitor.** The loyal commander orders "attack" (A) to $L_1,L_2,L_3$. $L_3$ is the traitor and says "withdraw" (R). Each repeats to the others what they heard:
- $L_1$ has A (commander), A ($L_2$), R ($L_3$): majority A.
- $L_2$ has A, A, R: majority A.

If the traitor is the commander and sends A, A, R, the three lieutenants exchange and *all* have {A, A, R}: they decide A. There is agreement, although the order was contradictory.

## See also
[[Blockchain]], [[Proof of Work]], [[Proof of Stake]], [[Digital Signature Scheme]], [[Bitcoin]]
