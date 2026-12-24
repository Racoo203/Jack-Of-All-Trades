---
title: "Contraction Mapping"
domain: "Mathematical Foundations"
course: "Topology"
unit: "Metric Spaces"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [topology, metric-spaces, fixed-points]
---
## Definition
Let $(X,d)$ be a [[Metric Space]]. A map $T:X\to X$ is a **contraction** if there is a constant $0\le\gamma<1$ with

$$
d(Tx,Ty)\le\gamma\,d(x,y)\qquad\text{for all }x,y\in X .
$$

The same $\gamma$ must work for every pair. A contraction is Lipschitz, hence continuous.

## Properties
### Banach fixed-point theorem
**If $X$ is complete and non-empty and $T$ is a contraction, then $T$ has exactly one fixed point $x^*$, and $x_{n+1}=Tx_n$ converges to it from any start $x_0$.**

*Proof.* Applying the contraction $n$ times, $d(x_{n+1},x_n)\le\gamma^n d(x_1,x_0)$. For $m>n$, the triangle inequality and the geometric series give

$$
d(x_m,x_n)\le\sum_{k=n}^{m-1}\gamma^k d(x_1,x_0)\le\frac{\gamma^n}{1-\gamma}\,d(x_1,x_0)\longrightarrow0 .
$$

So $(x_n)$ is Cauchy, and by completeness $x_n\to x^*$. Continuity gives $Tx^*=\lim Tx_n=\lim x_{n+1}=x^*$. If $Ty=y$ as well, then $d(x^*,y)=d(Tx^*,Ty)\le\gamma\,d(x^*,y)$, which forces $d(x^*,y)=0$. $\blacksquare$

### Error bounds
- **A priori** (let $m\to\infty$ above): $d(x_n,x^*)\le\dfrac{\gamma^n}{1-\gamma}\,d(x_1,x_0)$. It tells how many iterations are enough before starting.
- **A posteriori**: $d(x_n,x^*)\le\dfrac{\gamma}{1-\gamma}\,d(x_n,x_{n-1})$. It gives a stopping rule. It follows from $d(x_n,x^*)\le\gamma\,d(x_{n-1},x^*)\le\gamma\big(d(x_{n-1},x_n)+d(x_n,x^*)\big)$.

### Each hypothesis is needed
- **Completeness**: $Tx=x/2$ on $(0,1]$ is a contraction with no fixed point, because the limit $0$ is missing.
- **A uniform $\gamma<1$**: on $[1,\infty)$, $Tx=x+1/x$ satisfies $\lvert Tx-Ty\rvert<\lvert x-y\rvert$ for $x\ne y$, yet $Tx>x$ always, so there is no fixed point.

### The Bellman operator is a contraction
For a finite [[Markov Decision Process]] with rewards $r$ and discount $\gamma<1$, let $(\mathcal TV)(s)=\max_a\big[r(s,a)+\gamma\sum_{s'}p(s'\mid s,a)V(s')\big]$. Since $\lvert\max_a f(a)-\max_a g(a)\rvert\le\max_a\lvert f(a)-g(a)\rvert$,

$$
\lvert(\mathcal TV)(s)-(\mathcal TW)(s)\rvert\le\gamma\max_a\sum_{s'}p(s'\mid s,a)\lvert V(s')-W(s')\rvert\le\gamma\,\lVert V-W\rVert_\infty .
$$

So value iteration converges to the unique optimal value function at rate $\gamma^n$ in the supremum norm.

## Examples
$T(x)=\cos x$ maps $[0,1]$ into itself, and $\lvert T'(x)\rvert=\sin x\le\sin1\approx0.842$, so by the [[Mean Value Theorem]] it is a contraction. Iterating from any point of $[0,1]$ gives the unique solution of $\cos x=x$, $x^*\approx0.7391$.

With $\gamma=0.9$ and $\lVert V_1-V_0\rVert_\infty=1$, an error below $0.01$ is guaranteed when $0.9^n/0.1\le0.01$, that is $n\ge66$.

## See also
[[Metric Space]], [[Normed Vector Space]], [[Bellman equation]], [[Value Iteration Equation]], [[Dynamic programming]], [[Q-learning]], [[Existence and Uniqueness Theorem (ODE)]], [[Mean Value Theorem]]
