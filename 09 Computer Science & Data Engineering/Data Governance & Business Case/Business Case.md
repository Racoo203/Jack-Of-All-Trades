---
title: "Business Case"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Introduccion a Gobierno de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [data-governance, finance, project-management]
---
## Definition
A **business case** is the document that justifies an investment. It says which problem is solved, which options there are, what each one costs and gives, what can go wrong, and what decision is requested.

Usual parts: summary with the decision requested · problem and its cost today · options, always including *do nothing* · costs and benefits · risks and assumptions · plan and measures of success.

## Properties
### From use cases to one project
A **use case** states who does what differently thanks to the data. "Use AI in customer service" is not one. "Each Monday, the front desk calls the 50 members most likely to cancel" is.

Order them by value and feasibility (are the data there, is it legal, will someone act?). Begin with one of high feasibility, although it is not the one of most value: it pays for the trust that the next ones need.

### The value of a model is that of the decisions it changes
For a model that selects cases to act on,
$$
\text{annual benefit}=N\,(\pi\,s\,v-c),
$$
with $N$ actions a year, $\pi$ the precision among those selected, $s$ the probability that the action works on a true case, $v$ the value of each success and $c$ the cost of each action. The accuracy of the model enters only through $\pi$. If $s$ is close to 0, a perfect model is worth nothing.

It is compared with what is done *today*, and not with doing nothing at random.

### Net present value
Money later is worth less than money now. With discount rate $r$, initial investment $I$ and net cash flows $F_t$,
$$
\mathrm{NPV}=-I+\sum_{t=1}^{T}\frac{F_t}{(1+r)^t}.
$$
Accept if $\mathrm{NPV}>0$: the project gives more than investing the same at rate $r$. For constant $F$, the geometric sum gives
$$
\sum_{t=1}^{T}\frac{F}{(1+r)^t}=F\,a_{T,r},\qquad a_{T,r}=\frac{1-(1+r)^{-T}}{r}.
$$

### Internal rate of return
The **IRR** is the rate at which $\mathrm{NPV}=0$. If $I>0$, all $F_t\ge0$ and $\sum F_t>I$, there is exactly one positive rate.
*Proof.* As a function of $r\ge0$, NPV is continuous and strictly decreasing, because each term $F_t(1+r)^{-t}$ with $F_t>0$ is. At $r=0$ it equals $\sum F_t-I>0$, and it tends to $-I<0$. By the intermediate value theorem it crosses zero once. $\blacksquare$

If the flows change sign more than once there may be several rates or none, and only the NPV is reliable. To choose between projects of different size, use the NPV as well: a high percentage of a small amount is still small.

The **payback period** (time until the investment is recovered) is easy to explain and ignores everything that comes later.

### Say what the result depends on
For each assumption, calculate the value that makes $\mathrm{NPV}=0$. The one closest to its estimate is what should be tested first, with a pilot.

### Costs that are forgotten
Preparing the data, integration with existing systems, training people, monitoring and retraining ([[Data Drift and Model Monitoring]]), and the time of those who act on the predictions.

## Examples
**Retention at a gym.** 50 calls a week, $N=2600$ a year. Assumptions: $\pi=0.25$, $s=0.15$, $v=1000$, $c=10$.
$$
2600\,(0.25\cdot0.15\cdot1000-10)=97{,}500-26{,}000=71{,}500.
$$
Maintenance costs 11,500 a year, so $F=60{,}000$. With $I=120{,}000$, $T=3$ and $r=12\%$, $a_{3,0.12}=2.4018$:
$$
\mathrm{NPV}=60{,}000\cdot2.4018-120{,}000\approx24{,}110 .
$$
The IRR is 23.4% and the payback, 2 years.

**What it depends on.** NPV is zero when $F=120{,}000/2.4018=49{,}962$, that is, $s=0.135$. The estimate was 0.15, so a small error in the effect of a call makes the project lose money. If $s$ is modelled as triangular between 0.08 and 0.20 with mode 0.15, the probability of a negative NPV is about 35%.

The decision requested should therefore not be the 120,000. It should be a pilot with a control group that measures $s$ ([[Expected Value of Perfect Information]]).

## See also
[[Data Governance]], [[Machine Learning Problem Definition]], [[Decision Making Under Risk]], [[Expected Value of Perfect Information]], [[Discount factor]], [[Monte Carlo Method]], [[CRISP-DM]]
