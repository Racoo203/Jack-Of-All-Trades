---
title: "Conditional Expectation"
domain: "Probability & Statistics"
course: "Probability Theory"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [probability, conditioning]
---
## Definition
Let $X$ be a [[Random Variable]] with $E\lvert X\rvert<\infty$.

**Given a value.** With a conditional PMF or density from the [[Joint distribution]],

$$
E[X\mid Y=y]=\sum_x x\,p_{X\mid Y}(x\mid y)\qquad\text{or}\qquad\int x\,f_{X\mid Y}(x\mid y)\,dx .
$$

This is a number $g(y)$ for each $y$. The **conditional expectation** $E[X\mid Y]=g(Y)$ is therefore a *random variable*, a function of $Y$.

**Given information.** For a $\sigma$-algebra $\mathcal G\subseteq\mathcal F$ (see [[Measurable Space]]), $E[X\mid\mathcal G]$ is the almost surely unique random variable $Z$ that is $\mathcal G$-measurable and satisfies $E[Z\mathbf 1_A]=E[X\mathbf 1_A]$ for every $A\in\mathcal G$. The first definition is the case $\mathcal G=\sigma(Y)$.

## Properties
All equalities hold almost surely, for integrable variables.

### Basic rules
1. **Linearity**: $E[aX+bW\mid\mathcal G]=aE[X\mid\mathcal G]+bE[W\mid\mathcal G]$.
2. **Known factors come out**: if $W$ is $\mathcal G$-measurable, $E[WX\mid\mathcal G]=W\,E[X\mid\mathcal G]$.
3. **Independence**: if $X$ is independent of $\mathcal G$, $E[X\mid\mathcal G]=E[X]$.
4. **Jensen**: for convex $\varphi$, $\varphi(E[X\mid\mathcal G])\le E[\varphi(X)\mid\mathcal G]$.

### Tower property
For $\mathcal H\subseteq\mathcal G$: $E\big[E[X\mid\mathcal G]\mid\mathcal H\big]=E[X\mid\mathcal H]$. In particular $E\big[E[X\mid Y]\big]=E[X]$.

*Proof.* Let $Z=E[X\mid\mathcal G]$ and $A\in\mathcal H$. Then $A\in\mathcal G$ too, so $E[Z\mathbf 1_A]=E[X\mathbf 1_A]$. Hence $E[Z\mid\mathcal H]$ satisfies the definition of $E[X\mid\mathcal H]$. $\blacksquare$

### Best predictor
If $E[X^2]<\infty$, $E[X\mid Y]$ minimises $E[(X-h(Y))^2]$ over all functions $h$.

*Proof.* Write $m=E[X\mid Y]$ and $X-h(Y)=(X-m)+(m-h(Y))$. The cross term is $E[(X-m)(m-h(Y))]=E\big[(m-h(Y))\,E[X-m\mid Y]\big]=0$. So $E[(X-h(Y))^2]=E[(X-m)^2]+E[(m-h(Y))^2]$, smallest when $h(Y)=m$. $\blacksquare$

This is why regression targets a conditional mean.

### Law of total variance
$$
\mathrm{Var}(X)=E\big[\mathrm{Var}(X\mid Y)\big]+\mathrm{Var}\big(E[X\mid Y]\big).
$$

*Proof.* $E[\mathrm{Var}(X\mid Y)]=E[X^2]-E[E[X\mid Y]^2]$ and $\mathrm{Var}(E[X\mid Y])=E[E[X\mid Y]^2]-E[X]^2$. Add them. $\blacksquare$

## Examples
**Random sum.** $N$ claims arrive, with i.i.d. sizes $X_i$ (mean $\mu$, variance $\sigma^2$) independent of $N$, and $S=\sum_{i=1}^N X_i$. Then $E[S\mid N]=N\mu$ and $\mathrm{Var}(S\mid N)=N\sigma^2$, so

$$
E[S]=\mu E[N],\qquad \mathrm{Var}(S)=\sigma^2E[N]+\mu^2\mathrm{Var}(N).
$$

**Two dice.** With $X$ the first die and $Y$ the total, symmetry gives $E[X\mid Y]=Y/2$.

## See also
[[Expected Value]], [[Conditional Probability]], [[Law of Total Probability]], [[Martingale]], [[Filtration]], [[Prediction]], [[Bellman equation]], [[State value function]], [[Action value function]]
