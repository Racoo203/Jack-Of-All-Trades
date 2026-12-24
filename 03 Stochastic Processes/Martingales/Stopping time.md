---
title: Stopping time
domain: Stochastic Processes
course: "Martingales"
course_code: "MA319"
course_name: "Stochastic Processes"
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [stochastic-processes, martingales]
---
## Definition
Given a [[Filtration]] $\{\mathcal F_t\}$, a random time $\tau:\Omega\to T\cup\{\infty\}$ is a **stopping time** if

$$
\{\tau\le t\}\in\mathcal F_t\qquad\text{for every }t .
$$

Whether to have stopped by time $t$ can be decided from what is known at time $t$, without looking ahead. In discrete time it is equivalent to ask $\{\tau=n\}\in\mathcal F_n$ for all $n$, since $\{\tau=n\}=\{\tau\le n\}\setminus\{\tau\le n-1\}$.

## Properties
### Combining stopping times
If $\sigma,\tau$ are stopping times, so are $\min(\sigma,\tau)$ and $\max(\sigma,\tau)$, because

$$
\{\sigma\wedge\tau\le t\}=\{\sigma\le t\}\cup\{\tau\le t\},\qquad\{\sigma\vee\tau\le t\}=\{\sigma\le t\}\cap\{\tau\le t\}.
$$

So is $\sigma+\tau$ (for times in $\mathbb N$, $\{\sigma+\tau=n\}=\bigcup_{k\le n}\{\sigma=k\}\cap\{\tau=n-k\}$). A constant is a stopping time, hence so is the truncation $\tau\wedge n$, a device used in most proofs. In general $\tau-1$ is **not** one: it would need a warning one step early.

### Stopped martingales
If $M$ is a discrete-time [[Martingale]] and $\tau$ a stopping time, then $M_{n\wedge\tau}$ is a martingale. *Proof.* $M_{(n+1)\wedge\tau}-M_{n\wedge\tau}=\mathbf 1_{\{\tau>n\}}(M_{n+1}-M_n)$, and $\{\tau>n\}=\{\tau\le n\}^c\in\mathcal F_n$, so the conditional expectation given $\mathcal F_n$ is $0$. $\blacksquare$ The [[Optional stopping theorem]] asks when $n$ can be sent to infinity.

### Strong Markov property
A discrete-time Markov chain restarts afresh at a finite stopping time: given $X_\tau=i$, the future is a chain started at $i$, independent of the past. For a random time that looks ahead, this fails. See [[Markov Property]] and [[Recurrent State]].

### Wald's identity
If $X_i$ are i.i.d. with finite mean $\mu$ and $\tau$ is a stopping time with $E[\tau]<\infty$, then $E\big[\sum_{i=1}^\tau X_i\big]=\mu E[\tau]$. *Proof.* Write the sum as $\sum_iX_i\mathbf 1_{\{\tau\ge i\}}$. The event $\{\tau\ge i\}=\{\tau\le i-1\}^c$ depends only on $X_1,\dots,X_{i-1}$, so it is independent of $X_i$ and $E[X_i\mathbf 1_{\{\tau\ge i\}}]=\mu P(\tau\ge i)$. Summing gives $\mu E[\tau]$; the interchange is justified by $\sum_iE\lvert X_i\rvert P(\tau\ge i)<\infty$. $\blacksquare$

## Examples
| Time | Stopping time? |
|---|---|
| first $n$ with $S_n=5$ | yes |
| the 10th toss | yes |
| last visit to $0$ before time $100$ | no: needs the rest of the path |
| the time of the maximum on $[0,100]$ | no |
| sell when the price has fallen 10% from its running maximum | yes |

Roll a die until the first six: $E[\tau]=6$, so by Wald the expected total of all rolls is $3.5\times6=21$.

## See also
[[Optional stopping theorem]], [[Martingale]], [[Filtration]], [[Gambler's Ruin]], [[American Options]], [[Markov Property]]
