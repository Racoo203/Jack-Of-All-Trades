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

### Languages
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
**Solidity** is the most used in Ethereum, and **Vyper**, similar to Python, leaves out features on purpose so that it is easier to audit. **Yul** is an intermediate language. **Rust** is used in Solana, **Go** in Hyperledger Fabric, and **DAML** describes agreements among companies.

### Errors in the code
<!-- ADDED: from MA2005B Cryptography and Security Applications -->
Anyone can read the contract and call it, and it holds money. The best-known error is **reentrancy**: the contract pays *before* noting that it has paid.

```text
function withdraw():                     function withdraw():
    amount = balance[caller]                 amount = balance[caller]
    send(caller, amount)   # calls them      balance[caller] = 0    # first note
    balance[caller] = 0    # too late        send(caller, amount)
```
On receiving, the code of whoever withdraws can call `withdraw` again, and their balance has not changed yet. The version on the right follows the order **check, note, interact**. In 2016 this error cost *The DAO* 3.6 million ether, and Ethereum split in two over whether to reverse it: the origin of Ethereum Classic.

Others: functions without access control, prices taken from a single source that can be moved within the same transaction, and secret keys written in the code, which is public. Reviewing and reusing known libraries helps. An audit reduces the probability, and does not remove it.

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
