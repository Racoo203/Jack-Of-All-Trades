---
title: "Over-the-Counter (OTC)"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 7 - High-Frequency Finance I"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 7 slides; Hull, Options, Futures, and Other Derivatives"
tags: [big-data-in-finance, market-microstructure, market-structure, trading]
---
## Definition
In an **over-the-counter (OTC)** market two parties trade directly with each other, usually a client and a dealer, instead of through a central order book on an exchange. It is the main *quote-driven* market structure. Most corporate bonds, spot currencies, swaps and non-standard derivatives trade this way.

## Properties
### Compared with an exchange
| | Exchange | OTC |
|---|---|---|
| Contract | standardised | can be tailored (size, date, underlying) |
| Price formation | central book | bilateral quotes |
| Transparency | prices public before and after the trade | lower, often only reported after |
| Counterparty risk | taken by the clearing house | between the two parties, unless centrally cleared |
| Best for | liquid, standard instruments | large, rare or customised trades |

### Search and bargaining
Without a visible best price the client must search. The price depends on how many dealers can be contacted and on the client's bargaining power. Two clients can therefore pay different prices at the same moment. Asking several dealers at once through a [[Request for Quote (RFQ)]] reduces this cost.

### Counterparty risk and reform
If one side defaults, the other loses the positive value of the contract ([[Credit Risk]]). After the 2008 crisis the Dodd-Frank Act in the United States and EMIR in the European Union required central clearing for many standard swaps and the reporting of trades. Part of the OTC market also moved to electronic platforms ([[Multi-dealer-to-client (MD2C)]]).

## Examples
An airline wants to fix the price of 3.7 million litres of jet fuel for a date in 14 months. No listed contract matches the product, size and date. A bank writes a tailored forward and hedges its own risk with listed oil futures. The airline accepts the bank's credit risk in exchange for the exact match.

## See also
[[Electronic Markets]], [[Request for Quote (RFQ)]], [[Multi-dealer-to-client (MD2C)]], [[Types of Financial Markets]], [[Credit Risk]]
