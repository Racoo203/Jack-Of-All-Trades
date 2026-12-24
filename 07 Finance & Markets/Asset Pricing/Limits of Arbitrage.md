---
title: "Limits of Arbitrage"
domain: "Finance & Markets"
course: "Asset Pricing"
course_code: "BE352"
course_name: "Asset Pricing"
course_unit: "Topic 3 - Linear Pricing and Arbitrage"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE352 Topic 3 slides and past tests; Shleifer & Vishny (1997), The Limits of Arbitrage, Journal of Finance 52"
tags: [asset-pricing, arbitrage, behavioural-finance]
---
## Definition
In theory an arbitrage needs no capital and has no risk. The **limits of arbitrage** (Shleifer and Vishny) are the reasons why in reality it needs both, so prices may stay far from their fundamental value although someone knows it.

## Properties
### The limits
| Limit | Why it stops the trader |
|---|---|
| **Fundamental risk** | there is no perfect substitute: the hedge is imperfect |
| **Noise trader risk** | the mispricing can grow before closing |
| **Implementation costs** | commissions, spread, borrowing the share, and sometimes it cannot be borrowed |
| **Capital from others** | those who invest in the fund withdraw their money after a loss |
| **Model risk** | perhaps the price was right |

### Performance-based capital
The central argument of the paper. Arbitrage is carried out by few specialists with other people's money. If the mispricing grows, the fund shows losses, clients withdraw and it must close positions *just when the opportunity is best*. So arbitrage is least effective in extreme situations. Foreseeing this, managers take smaller positions from the beginning.

### It does not contradict the theorem
The [[Fundamental Theorem of Asset Pricing]] assumes free short sales, no costs and no margin calls. A trade that may require money before the end is not an arbitrage as defined there.

### Consequences
- Anomalies concentrate where arbitrage is expensive: small, illiquid, volatile and hard-to-short shares ([[Asset Pricing Anomalies]], [[Investor Sentiment]]).
- "No free lunch" does not imply "prices are right". The reverse does hold ([[Efficient Market Hypothesis]]).

## Examples
**A carve-out.** In a carve-out the parent sells to the public part of a subsidiary. In 2000, 3Com sold about 5 % of Palm and announced that it would hand over the rest to its shareholders, some 1.5 Palm shares for each one of 3Com. On the first day Palm closed at about \$95 and 3Com at about \$82, although one 3Com share contained 1.5 of Palm, worth more than \$140. The rest of 3Com was valued at less than $-60$ dollars per share. The trade was obvious: buy 3Com and sell Palm short. Very few Palm shares could be borrowed, and it took months for the difference to disappear.

**Being right and going bankrupt.** A fund with £100 of capital has positions of £1,000 in a difference that it knows will close with a gain of 5 %. If it first widens by 6 %, it loses £60 and the lender demands more margin. It closes with a loss, and afterwards the difference disappears.

## See also
[[No-arbitrage principle]], [[Fundamental Theorem of Asset Pricing]], [[Law of One Price]], [[Investor Sentiment]], [[Asset Pricing Anomalies]], [[Long and Short Positions]], [[Efficient Market Hypothesis]]
