---
title: "Order book dynamics"
domain: "Finance & Markets"
course: "Financial Markets"
course_code: "BE367"
course_name: "Big Data in Finance"
unit: "Market Microstructure"
level: MSc
status: drafted
confidence: 0
source: canonical
source_ref: "Cont, Stoikov and Talreja (2010), A stochastic model for order book dynamics; Cont, Kukanov and Stoikov (2014), The price impact of order book events"
tags: [big-data-in-finance, market-microstructure, limit-order-book, stochastic-models]
---
## Definition
**Order book dynamics** describes how the [[Limit Order Books (LOBs)|limit order book]] evolves as three kinds of event arrive: limit orders (add depth), market orders (remove depth at the best price) and cancellations (remove depth anywhere). Prices change when the queue at the best bid or best ask is emptied, or when a new order is placed inside the spread.

## Properties
### A Poisson model of a queue
In the model of Cont, Stoikov and Talreja the events are independent [[Poisson process|Poisson processes]]. At the best quote let limit orders arrive at rate $\lambda$, market orders at rate $\mu$, and let each of the $n$ resting orders be cancelled at rate $\theta$, all of unit size. The queue length is then a birth-death process with birth rate $\lambda$ and death rate $\mu+n\theta$.

### Probability that the price moves up
Suppose the spread is one tick and take $\theta=0$ and $\lambda=\mu$, so that each queue is a symmetric random walk in continuous time. With $n_b$ orders at the bid and $n_a$ at the ask, the price moves up if the ask queue empties first. In the diffusion limit with independent queues this probability is
$$P(\text{up})=\frac{2}{\pi}\arctan\frac{n_b}{n_a}.$$
It equals $\tfrac12$ when the queues are equal, and it tends to 1 when the bid queue is much longer. *Derivation*: $u(x,y)=\frac2\pi\arctan(x/y)$ is the angle of the point $(x,y)$ up to scale, hence harmonic in the positive quadrant. It equals 1 on $y=0$ (ask empty) and 0 on $x=0$ (bid empty), so it is the probability that a two-dimensional [[Brownian motion]] leaves through the ask axis.

### Imbalance and order flow
- **Book imbalance**: $I=\dfrac{B_1-A_1}{B_1+A_1}\in[-1,1]$. A positive value means more waiting buyers, and the next price move is more often up.
- **Order flow imbalance** over an interval is the net change of bid depth minus the net change of ask depth at the best quotes. Cont, Kukanov and Stoikov find an approximately linear relation between it and short-term price changes, with a slope inversely related to depth.

Imbalance is a short-lived [[Alpha signal]] and also the reason why fake orders can move prices ([[Market Manipulation]]).

## Examples
Bid queue $n_b=300$, ask queue $n_a=100$: $I=0.5$ and $P(\text{up})=\frac2\pi\arctan 3=0.795$. With $n_b=n_a$ the probability is $0.5$.

## See also
[[Limit Order Books (LOBs)]], [[Market impact]], [[Birth-Death Process]], [[Poisson process]], [[Price Discovery]]
