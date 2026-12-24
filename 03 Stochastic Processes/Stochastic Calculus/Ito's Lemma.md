---
title: "Ito's Lemma"
domain: Stochastic Processes
course: "Stochastic Calculus"
course_code: "MA319"
course_name: "Stochastic Processes"
level: MSc
status: drafted
confidence: 0
source: canonical
tags: [stochastic-calculus, ito-calculus]
---
## Definition
Let $X_t$ be an **Itô process**, $dX_t=\mu_t\,dt+\sigma_t\,dB_t$, where $B_t$ is a [[Brownian motion]] and $\mu_t,\sigma_t$ are adapted. If $f(x,t)$ is twice continuously differentiable in $x$ and once in $t$, then

$$
df(X_t,t)=\Big(\frac{\partial f}{\partial t}+\mu_t\frac{\partial f}{\partial x}+\tfrac12\sigma_t^2\frac{\partial^2f}{\partial x^2}\Big)dt+\sigma_t\frac{\partial f}{\partial x}\,dB_t .
$$

It is the chain rule of stochastic calculus. The extra term $\tfrac12\sigma_t^2f_{xx}\,dt$ has no counterpart in ordinary calculus.

## Properties
### Where the extra term comes from
Ordinary calculus drops $(dX)^2$ because it is of order $dt^2$. Brownian increments are of size $\sqrt{dt}$, so $(dB)^2$ is of order $dt$ and must be kept. The working rules are

$$
(dB_t)^2=dt,\qquad dt\,dB_t=0,\qquad(dt)^2=0 .
$$

With them, a second-order Taylor expansion $df=f_t\,dt+f_x\,dX+\tfrac12f_{xx}(dX)^2$ gives the lemma, since $(dX_t)^2=\sigma_t^2\,dt$.

### Why $(dB)^2=dt$
Take $f=f(B_t)$ with $f''$ bounded by $K$, a partition of $[0,t]$ with steps $\Delta_i$, and increments $\Delta B_i\sim N(0,\Delta_i)$. Taylor gives

$$
f(B_t)-f(B_0)=\sum_if'(B_{t_i})\Delta B_i+\tfrac12\sum_if''(B_{t_i})(\Delta B_i)^2+\text{remainder}.
$$

The first sum tends to the [[Itô Integral]] $\int_0^tf'(B_s)\,dB_s$. In the second, replace $(\Delta B_i)^2$ by $\Delta_i$. The error $\sum_if''(B_{t_i})\big((\Delta B_i)^2-\Delta_i\big)$ has terms with conditional mean zero, so cross terms vanish and

$$
E\Big[\Big(\sum_if''(B_{t_i})\big((\Delta B_i)^2-\Delta_i\big)\Big)^2\Big]\le K^2\sum_i\mathrm{Var}\big((\Delta B_i)^2\big)=2K^2\sum_i\Delta_i^2\le2K^2t\max_i\Delta_i\to0 .
$$

So the second sum tends to $\tfrac12\int_0^tf''(B_s)\,ds$. The remainder vanishes because $f''$ is continuous along the path. The general statement follows by localisation and by adding the $dt$ terms. $\blacksquare$

### Product rule
For two Itô processes, $d(X_tY_t)=X_t\,dY_t+Y_t\,dX_t+dX_t\,dY_t$. The last term is $\sigma^X_t\sigma^Y_t\,dt$ when both are driven by the same $B$. See [[Multivariate Itô's Lemma]].

### When is $f(X_t,t)$ a martingale?
The drift must vanish: $f_t+\mu f_x+\tfrac12\sigma^2f_{xx}=0$, plus an integrability condition on $\sigma f_x$. Setting the drift of a discounted price to zero in this way produces the Black–Scholes equation. See [[Black-Scholes model]].

## Examples
**$f=x^2$ on Brownian motion.** $d(B_t^2)=2B_t\,dB_t+dt$, so $\int_0^tB_s\,dB_s=\tfrac12(B_t^2-t)$. Ordinary calculus would miss the $-t/2$, and then the integral would not have mean zero.

**[[Geometric Brownian Motion]].** $dS_t=\mu S_t\,dt+\sigma S_t\,dB_t$ with $f=\ln x$: $f_x=1/x$, $f_{xx}=-1/x^2$, so

$$
d(\ln S_t)=\big(\mu-\tfrac12\sigma^2\big)dt+\sigma\,dB_t\quad\Rightarrow\quad S_t=S_0\,e^{(\mu-\sigma^2/2)t+\sigma B_t}.
$$

With $\mu=8\%$ and $\sigma=20\%$, the expected price grows at $8\%$ a year but the median only at $8\%-2\%=6\%$.

## See also
[[Itô Integral]], [[Brownian motion]], [[Multivariate Itô's Lemma]], [[Geometric Brownian Motion]], [[Ornstein-Uhlenbeck Process]], [[Black-Scholes model]], [[Lognormal distribution]], [[Martingale]]
