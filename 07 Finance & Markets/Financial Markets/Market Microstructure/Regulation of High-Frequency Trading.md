---
title: "Regulation of High-Frequency Trading"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 8 - High-Frequency Finance II"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 Lecture 8 slides; Investor.gov, Stock market circuit breakers; MiFID II (Directive 2014/65/EU); CMS, Italy financial transaction tax"
tags: [big-data-in-finance, market-microstructure, regulation, high-frequency-trading]
---
## Definition
The rules on [[High-frequency trading]] pursue three aims: to forbid manipulation, to limit extreme price moves and operational failures, and to keep access to the market fair. The main tools are bans on specific behaviour, circuit breakers, charges on excessive messages, and rules on co-location.

## Properties
### Overview
| Tool | Problem addressed | Example |
|---|---|---|
| Ban on spoofing | [[Market Manipulation]] | Dodd-Frank Act (US, 2010); market abuse rules in the EU and UK |
| Circuit breakers | [[Flash Crash]] | market-wide and single-stock halts |
| Order-to-trade ratios, fees, taxes | quote stuffing, excessive cancellations | MiFID II venues; Italy's tax |
| Authorisation, testing, kill switches | faulty algorithms | MiFID II; US market access rule |
| Fair access to co-location | unequal speed | non-discriminatory terms under MiFID II |

### Circuit breakers in the United States
| Level | Fall of the S&P 500 from the previous close | Effect |
|---|---|---|
| 1 | 7% | 15-minute halt if before 3:25 p.m. |
| 2 | 13% | 15-minute halt if before 3:25 p.m. |
| 3 | 20% | closed for the rest of the day |

For single stocks, the first rule after 2010 paused trading after a 10% move in five minutes, which is the version on the slides. It was replaced by **Limit Up-Limit Down**: trades may not occur outside a band around the average price of the last five minutes. The width depends on the stock (5% for large stocks priced above \$3), and a five-minute pause follows if the price stays at the band for 15 seconds. The market-wide breakers were triggered four times in March 2020.

*For*: a halt gives time to check information and bring back liquidity. *Against*: traders may rush to sell before the halt (the *magnet effect*).

### Slowing down messages
- **Order-to-trade ratio**: $\text{OTR}=\dfrac{\text{orders sent, changed or cancelled}}{\text{trades}}$ (exact definitions vary). MiFID II requires trading venues to set limits on it.
- **Minimum resting time**: an order may not be cancelled before a set time.
- **Tax**: Italy applies 0.02% to orders that are cancelled or modified within half a second, above a threshold ratio.
- **Speed bumps and frequent batch auctions**: a short delay, or matching in small auctions, removes the gain from being slightly faster.

The cost of all of these is that legitimate market makers also update quotes often. If cancelling is expensive, they quote less and the spread widens.

> [!warning] Two statements on the slides to read with care
> The slides say that the SEC set limits on cancelled versus executed orders. There is no such general limit in US rules; the ratio requirement is European, and some US exchanges charge fees. The slides also describe Italy's tax as applying to transactions lasting less than half a second, but its base is cancelled and modified orders.

### Co-location
Regulators have not banned it. They require equal terms for everyone who pays. The ethical objection remains: equal terms do not make the price affordable for all investors.

## Examples
A firm sends 50,000 messages and completes 400 trades in a stock in one day: $\text{OTR}=125$. If the venue's limit were 100, the firm would pay a charge on the excess of $50{,}000-100\times400=10{,}000$ messages.

## See also
[[High-frequency trading]], [[Market Manipulation]], [[Flash Crash]], [[Market Liquidity]], [[Data Ethics and Privacy]]
