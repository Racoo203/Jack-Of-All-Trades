---
title: "Submit and Leave policy (SNL)"
domain: "Finance & Markets"
course: "Algorithmic Trading"
course_code: "BE367"
course_name: "Big Data in Finance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "Hambly, Xu and Yang (2023); Nevmyvaka, Kearns, Papandreou and Sycara (2005), Electronic trading in order-driven markets - efficient execution"
tags: [big-data-in-finance, algorithmic-trading, optimal-execution, order-types]
---
## Definition
A **submit-and-leave (SnL) policy** for selling a fixed quantity by time $T$ is: place one [[Limit buy & sell|limit sell order]] for the whole quantity at a fixed price, leave it untouched, and at time $T$ sell whatever is left with a market order. It is a standard baseline in [[Optimal Execution]], because the only decision is the limit price.

## Properties
### The trade-off in the limit price
- A limit far above the market earns more if it fills, but it fills rarely, and the rest is sold at $T$ at whatever price holds then.
- A limit close to the market fills almost surely with little gain.

Plotting expected cost against risk for each limit price gives a curve similar to an efficient frontier.

<!-- ADDED: canonical, not in source notes -->
### Without spread or drift there is no free gain
Let the price change be a driftless [[Brownian motion]] $W_t$ with volatility $\sigma$, and place the limit a distance $\delta$ above the start. Assume a fill at first touch, at time $\tau$, and no spread. The revenue relative to the start is $W_{\tau\wedge T}$. By the optional stopping theorem for a [[Martingale]],
$$E[W_{\tau\wedge T}]=0\quad\text{for every }\delta.$$
The fill probability is $p=2\Phi(-\delta/(\sigma\sqrt T))$, so the average result when *not* filled must be $-\delta p/(1-p)$. The policy exchanges many small gains for fewer, larger losses. Real gains come from earning the spread instead of paying it, or from predictability.

### Improvements
Revising the limit price at several times, depending on the remaining quantity and the state of the book, does better. Learning such a policy is one of the first applications of [[Reinforcement learning for trading]].

## Examples
With $\sigma\sqrt T=1$ and $\delta=0.5$, the fill probability is $0.617$, and the average outcome when unfilled is $-0.5(0.617)/0.383=-0.806$. A simulation with 40,000 paths of 1,000 steps gives $0.605$, $-0.797$ and an overall mean of $-0.012$. The small differences come from checking the price only at discrete times.

## See also
[[Limit buy & sell]], [[Market buy]], [[Optimal Execution]], [[Time-Weighted Average Price (TWAP)]], [[Reinforcement learning for trading]]
