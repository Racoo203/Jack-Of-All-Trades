---
title: "Price Discovery"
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
source_ref: "BE367 Lectures 7-8 slides; Hasbrouck (1995); Brogaard, Hendershott and Riordan (2014)"
tags: [big-data-in-finance, market-microstructure, information, trading]
---
## Definition
**Price discovery** is the process by which trading turns dispersed information about an asset into a price. Buyers and sellers place orders according to what they know, and the price at which they meet aggregates this information.

## Properties
### Permanent and temporary price changes
A common model writes the observed price as $p_t=m_t+s_t$. The **efficient price** $m_t=m_{t-1}+w_t$ is a random walk that moves only with new information. The **pricing error** $s_t$ is stationary and reflects the spread, inventory and temporary pressure. Price discovery is about $w_t$: a trade that contributes to it has a permanent effect, while a trade that moves only $s_t$ is reversed.

### Who contributes
Hasbrouck's **information share** splits the variance of $w_t$ among venues or groups of traders. In the evidence covered in the lectures:
- Brogaard, Hendershott and Riordan find that market orders of high-frequency traders point in the direction of permanent price changes and against pricing errors.
- Their limit orders are adversely selected, so they contribute in the opposite direction.
- Benos and Sagade attribute 14% of price discovery to high-frequency traders in their UK sample.

### Tension with liquidity
[[Informed traders]] make prices accurate but impose losses on [[Market makers]], who widen the spread. A market needs uninformed trading to be liquid and informed trading to be accurate.

### Speed and efficiency
If all public information were priced instantly, nobody would be paid to process it (the Grossman-Stiglitz paradox). The [[Efficient Market Hypothesis]] is thus better read as "priced quickly enough to leave no profit after costs".

## Examples
A company reports earnings well above expectations when its stock trades at \$40. Within milliseconds, automated traders buy the offers up to \$42. Other investors read the report over the next hour and trade between \$42 and \$43, and the price settles at \$42.60. The jump and the later adjustment are both price discovery.

## See also
[[Market Liquidity]], [[Informed traders]], [[Efficient Market Hypothesis]], [[Random Walk]], [[High-frequency trading]]
