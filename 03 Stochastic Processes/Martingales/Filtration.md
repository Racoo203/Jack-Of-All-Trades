---
title: Filtration
domain: Stochastic Processes
course: "Martingales"
course_code: "MA319"
course_name: "Stochastic Processes"
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [stochastic-processes, measure-theory]
---
## Definition
On a [[Probability Space]] $(\Omega,\mathcal F,P)$, a **filtration** is an increasing family of $\sigma$-algebras $\{\mathcal F_t\}_{t\in T}$:

$$
\mathcal F_s\subseteq\mathcal F_t\subseteq\mathcal F\qquad\text{for }s\le t .
$$

$\mathcal F_t$ is the collection of events whose occurrence is known by time $t$. The inclusion says that nothing is forgotten.

A process $\{X_t\}$ is **adapted** if each $X_t$ is $\mathcal F_t$-measurable: its value at $t$ is known at $t$.

The unrelated notion in topological data analysis is [[Simplicial Filtration]].

## Properties
### Natural filtration
$\mathcal F_t^X=\sigma(X_s:s\le t)$ contains only the history of $X$. It is the smallest filtration to which $X$ is adapted. A larger one models an observer who sees more, such as other prices.

### Adapted versus predictable
In discrete time, $H_n$ is **predictable** if it is $\mathcal F_{n-1}$-measurable: it is decided *before* step $n$. Bets and portfolio positions must be predictable. If $M$ is a [[Martingale]] and $H$ is bounded and predictable, then

$$
(H\cdot M)_n=\sum_{k=1}^nH_k(M_k-M_{k-1})
$$

is a martingale, because $E[H_n(M_n-M_{n-1})\mid\mathcal F_{n-1}]=H_nE[M_n-M_{n-1}\mid\mathcal F_{n-1}]=0$. No betting system beats a fair game. The [[Itô Integral]] is the continuous-time version.

### Martingales depend on the filtration
"Martingale" always means *with respect to* $\{\mathcal F_t\}$. If $M$ is a martingale for a larger filtration and adapted to a smaller one $\{\mathcal G_t\}$, it is one for the smaller too, by the tower property (see [[Conditional Expectation]]). The converse fails: an observer who already knows tomorrow's price does not see a fair game.

### Usual conditions
In continuous time one normally assumes that $\mathcal F_0$ contains all null sets and that $\mathcal F_t=\bigcap_{s>t}\mathcal F_s$ (right-continuity). This makes first entry times into open sets [[Stopping time|stopping times]].

## Examples
Two coin tosses, $\Omega=\{HH,HT,TH,TT\}$:

- $\mathcal F_0=\{\varnothing,\Omega\}$;
- $\mathcal F_1=\{\varnothing,\{HH,HT\},\{TH,TT\},\Omega\}$, the first toss is known;
- $\mathcal F_2=2^\Omega$, with 16 events.

The number of heads after two tosses is $\mathcal F_2$-measurable but not $\mathcal F_1$-measurable. Its conditional expectation given $\mathcal F_1$ is $\mathbf 1_{\{\text{first is }H\}}+\tfrac12$.

## See also
[[Martingale]], [[Stopping time]], [[Conditional Expectation]], [[Measurable Space]], [[Itô Integral]], [[Poisson Process]], [[Prediction]]
