---
title: Optional stopping theorem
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
Let $\{M_n\}$ be a [[Martingale]] and $\tau$ a [[Stopping time]] for the same [[Filtration]]. Then

$$
E[M_\tau]=E[M_0]
$$

if **any one** of the following holds:

1. $\tau$ is bounded: $\tau\le N$ for a constant $N$;
2. $\tau<\infty$ almost surely and $\lvert M_{n\wedge\tau}\rvert\le K$ for all $n$;
3. $E[\tau]<\infty$ and $E\big[\lvert M_{n+1}-M_n\rvert\,\big|\,\mathcal F_n\big]\le K$ for all $n<\tau$.

In words: no rule for quitting makes a fair game favourable, provided the player has bounded time or bounded means.

## Properties
### Proof
The stopped process $M_{n\wedge\tau}$ is a martingale (proved in [[Stopping time]]), so $E[M_{n\wedge\tau}]=E[M_0]$ for every $n$.

1. Take $n=N$: then $n\wedge\tau=\tau$.
2. $M_{n\wedge\tau}\to M_\tau$ almost surely and is dominated by $K$, so dominated convergence lets $n\to\infty$.
3. $\lvert M_{n\wedge\tau}\rvert\le\lvert M_0\rvert+\sum_{k=0}^\infty\lvert M_{k+1}-M_k\rvert\mathbf 1_{\{\tau>k\}}$. Since $\{\tau>k\}\in\mathcal F_k$, the right side has expectation at most $E\lvert M_0\rvert+K\sum_kP(\tau>k)=E\lvert M_0\rvert+KE[\tau]<\infty$. It dominates, so dominated convergence applies again. $\blacksquare$

### The conditions are needed
Let $S_n$ be the symmetric [[Simple Random Walk]] from $0$ and $\tau$ the first time it reaches $1$. The walk is recurrent, so $\tau<\infty$ almost surely, yet $E[S_\tau]=1\ne0=E[S_0]$. Each condition fails: $\tau$ is unbounded, the walk is unbounded below before $\tau$, and $E[\tau]=\infty$. The doubling strategy fails for the same kind of reason: it needs unlimited credit.

### Super- and submartingales
Under the same conditions, a supermartingale satisfies $E[M_\tau]\le E[M_0]$ and a submartingale $E[M_\tau]\ge E[M_0]$.

## Examples
**[[Gambler's Ruin]], fair game.** Start at $a$ and stop at $\tau$, the first visit to $0$ or $b$, with $0<a<b$. Condition 2 holds, since the walk stays in $[0,b]$ until $\tau$. With $p=P(\text{reach }b)$,

$$
a=E[S_\tau]=bp\quad\Rightarrow\quad p=\frac ab .
$$

**Expected duration.** $S_n^2-n$ is also a martingale: $E[S_{n+1}^2\mid\mathcal F_n]=S_n^2+1$. Condition 3 applies, as $E[\tau]<\infty$ and $S$ is bounded before $\tau$. So $a^2=E[S_\tau^2]-E[\tau]=b^2\cdot\frac ab-E[\tau]$, giving

$$
E[\tau]=a(b-a).
$$

With $a=3$, $b=10$: the chance of reaching 10 is $0.3$, and the game lasts $21$ steps on average.

**Biased game**, $P(+1)=p\ne\tfrac12$, $q=1-p$: $(q/p)^{S_n}$ is a martingale, and the same argument gives $P(\text{reach }b)=\dfrac{1-(q/p)^a}{1-(q/p)^b}$.

## See also
[[Martingale]], [[Stopping time]], [[Filtration]], [[Gambler's Ruin]], [[Simple Random Walk]], [[Risk-neutral pricing]], [[Lundberg's inequality]]
