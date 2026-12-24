---
title: "Smart Contract"
domain: "Finance & Markets"
course: "Digital Assets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 9 - Blockchain and the Future of Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 9 slides; Ethereum documentation (ethereum.org), Introduction to smart contracts"
tags: [big-data-in-finance, digital-assets, smart-contracts, blockchain]
---
## Definition
A **smart contract** is a program stored on a [[Blockchain]] that executes its terms automatically when it is called and its conditions are met. Every node runs the same code on the same data and reaches the same result, so no intermediary is needed to enforce it.

## Properties
### How it runs
- Users call a function by sending a transaction. A contract does not start by itself: "automatic" means that *once called*, nobody can stop or alter the result.
- Each operation costs a fee (*gas*), which also prevents endless loops.
- If an operation fails, the whole transaction is reversed. Either all steps happen or none (**atomicity**), as in a [[Database Transaction]].

### Immutability has two sides
Deployed code cannot be edited, which makes the promise credible. It also means that an error stays. Many projects therefore call the logic through a *proxy* that can point to a new version. This allows repairs but returns some trust to whoever controls the proxy.

### Limits
- **Oracle problem**: a contract sees only on-chain data. If it depends on a price or on rainfall, it must trust a data provider, and a wrong input gives a wrong payment.
- **Code is not law**: a court may still judge the agreement, and the code cannot force anything off the chain.
- **Incomplete contracts**: not every future event can be written in advance.

## Examples
Rainfall insurance for a farmer. The insurer deposits \$10,000 and the farmer pays a premium of \$800. The rule is: if the oracle reports more than 100 mm of rain in the week, pay the farmer, and otherwise return the deposit to the insurer.
```text
function settle():
    require(today >= end_date and not settled)
    rain = oracle.rainfall(region, week)
    if rain > 100: transfer(farmer, 10000)
    else:          transfer(insurer, 10000)
    settled = true
```
There is no claim and no inspection. The farmer still bears **basis risk**: the station may measure 95 mm while their field is flooded.

## See also
[[Blockchain]], [[Decentralized Finance]], [[Automated Market Maker]], [[Tokenization]], [[Database Transaction]]
