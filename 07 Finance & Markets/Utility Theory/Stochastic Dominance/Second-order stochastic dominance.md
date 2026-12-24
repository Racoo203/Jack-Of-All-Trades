---
title: "Second-order stochastic dominance"
domain: "Finance & Markets"
course: "Utility Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 1 (Utility Theory and Investment Risk)"
unit: "Stochastic Dominance"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 1 slides (Risk); problem sheet for topic 2"
tags: [mathematics-of-portfolios, utility-theory, stochastic-dominance]
---
## Definition
$A$ **dominates $B$ in the second order** if
$$
\int_a^xF_A(y)\,dy\le\int_a^xF_B(y)\,dy\quad\text{for all }x,
$$
with strict inequality for some $x$, where $a$ is the lowest possible return. The curves may cross, provided the accumulated area under $F_A$ is never greater.

## Properties
### Every risk-averse investor chooses $A$
$A$ dominates weakly in the second order if and only if $E[U(A)]\ge E[U(B)]$ for every $U$ that is increasing and concave.

*Proof* (values in $[a,b]$, $U$ twice differentiable). Let $D(x)=\int_a^x(F_B-F_A)\,dy\ge0$. From the formula of the first order and integrating by parts again,
$$
E[U(A)]-E[U(B)]=\int_a^bU'(x)D'(x)\,dx=U'(b)D(b)-\int_a^bU''(x)D(x)\,dx\ge0,
$$
because $U'\ge0$ and $U''\le0$. Conversely, $U(x)=-\max(t-x,0)$ is increasing and concave, and $E[\max(t-X,0)]=\int_a^tF_X$. $\blacksquare$

That last identity gives another reading: $A$ dominates if and only if its [[Expected shortfall]] below **every** benchmark $t$ is at most that of $B$.

### Relation with mean and variance
- $E[A]\ge E[B]$.
- If the means are equal, $\operatorname{Var}(A)\le\operatorname{Var}(B)$. *Proof*: apply it to the concave $U(x)=-(x-c)^2$, which is increasing below $c$, with $c\geq b$. $\blacksquare$
- The converse is **false**: greater mean and smaller variance do not guarantee dominance. For normal returns they do, and that is one of the justifications of the [[Markowitz model]].

### First order implies second
If $F_A\le F_B$, so are their integrals.

### Mean-preserving spreads
<!-- ADDED: canonical (Rothschild and Stiglitz), not in source notes -->
With equal means, $A$ dominates $B$ if and only if $B$ has the distribution of $A+\varepsilon$ with $E[\varepsilon\mid A]=0$. $B$ is $A$ with noise.

## Examples
**From the course.** $U$: 6, 7, 8, 9 % with probability ¼ each. $V$: 7 % with probability ¾ and 9 % with ¼. Both have mean 7.5 %; the variances are 1.25 and 0.75.

| Return | $F_U$ | $F_V$ | Sum $F_U$ | Sum $F_V$ |
|---|---|---|---|---|
| 6 % | 0.25 | 0 | 0.25 | 0 |
| 7 % | 0.50 | 0.75 | 0.75 | 0.75 |
| 8 % | 0.75 | 0.75 | 1.50 | 1.50 |
| 9 % | 1 | 1 | 2.50 | 2.50 |

There is no first order (the columns of $F$ cross). In the second, $V$ dominates: its sums are never greater, and one is smaller. With returns equally spaced, adding the column is the same as integrating the step function up to the next value.

**A greater mean and a smaller variance are not enough.** $A$ is 1 with probability 0.9 and 0 with 0.1 ($\mu=0.9$, $\sigma=0.3$). $E$ is 0.5 or 1.2 with probability ½ each ($\mu=0.85$, $\sigma=0.35$). Even so $A$ does not dominate $E$: between 0 and 0.5, $F_A=0.1$ and $F_E=0$, so the area of $A$ is greater there. An investor very averse to ending with 0 prefers $E$.

## See also
[[First-order stochastic dominance]], [[Risk Aversion]], [[Expected shortfall]], [[Expected utility]], [[Markowitz model]], [[Variance and semi-variance]]
