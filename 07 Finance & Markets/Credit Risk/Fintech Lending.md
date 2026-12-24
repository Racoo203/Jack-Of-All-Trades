---
title: "Fintech Lending"
domain: "Finance & Markets"
course: "Credit Risk"
course_code: "BE367"
course_name: "Big Data in Finance"
course_unit: "Lecture 10 - Lending"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "BE367 revision deck (Lecture 10); Berg, Burg, Gombovic and Puri (2020), On the rise of FinTechs - credit scoring using digital footprints"
tags: [big-data-in-finance, credit-risk, lending, fintech]
---
## Definition
**Fintech lending** is the granting of credit through technology-based platforms that use data and automated models to select borrowers. It competes with, and sometimes works together with, banks.

## Properties
### Who lends
| | Banks | Non-bank lenders | Fintech platforms |
|---|---|---|---|
| Funding | mostly deposits | mostly institutional investors | retail and institutional investors |
| Screening | relationship, credit bureau | credit analysis | automated, many data sources |
| Credit risk | on the balance sheet | often retained | retained or passed to investors |
| Regulation | capital and liquidity rules | lighter | varies by country and model |

### Models
- **Online lending**: the platform lends its own funds.
- **Marketplace or peer-to-peer (P2P)**: the platform matches investors and borrowers and charges a fee. The investors bear the losses.
- **Crowdlending**: many people finance one project or firm.
- **Embedded lending**: credit offered at the point of purchase, such as **buy now, pay later (BNPL)**.

### Lending as an information problem
[[Adverse selection]] and [[Moral Hazard]] are the reasons why lending is hard. Data help mainly with the first, through better screening. Berg and co-authors find that simple traces such as the type of device or the time of purchase predict default about as well as a credit bureau score, and that the two complement each other.

### Risks
- A platform that earns fees on volume and passes on the risk has weaker incentives to screen.
- Models trained in good years have not seen a recession.
- Data can act as a proxy for protected characteristics and lead to discrimination ([[Data Ethics and Privacy]]).
- Several small BNPL loans may be invisible to other lenders.

<!-- ADDED: canonical, not in source notes -->
### Break-even interest rate
A loan of 1 has probability of default $PD$, and a fraction $LGD$ of the amount due is lost on default. With funding and operating cost $c$, expected repayment covers cost when
$$(1+r)(1-PD\cdot LGD)=1+c\quad\Longrightarrow\quad r=\frac{1+c}{1-PD\cdot LGD}-1.$$

## Examples
With $c=4\%$, $PD=5\%$ and $LGD=60\%$, the break-even rate is $1.04/0.97-1=7.2\%$. A better model that identifies a group with $PD=2\%$ can offer that group $1.04/0.988-1=5.3\%$. The remaining borrowers are riskier than the original average, so lenders without the model now face adverse selection.

## See also
[[Adverse selection]], [[Moral Hazard]], [[Credit Risk]], [[Alternative Data]], [[Logistic Regression]], [[Decentralized Finance]]
