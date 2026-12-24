---
title: "Optimal risky portfolio"
domain: "Finance & Markets"
course: "Portfolio Theory"
course_code: "MA311"
course_name: "Mathematics of Portfolios"
course_unit: "Section 2 (Mean Variance Analysis)"
level: MSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA311 Section 2 slides (Mean variance); problem sheet 3"
tags: [mathematics-of-portfolios, portfolio-theory]
---
## Definition
With a [[Risk-free asset]], the **optimal risky portfolio** (or **tangency portfolio**) is the portfolio of risky assets with the greatest [[Sharpe ratio]]:
$$
\max_w\ \theta(w)=\frac{w^T\mu-R_F}{\sqrt{w^TVw}}\quad\text{s.t. }w^T\mathbf 1=1 .
$$
It is where the line from $(0,R_F)$ touches the frontier of the risky assets.

## Properties
### Solution
Solve $VZ=\mu-R_F\mathbf 1$ and normalise:
$$
Z=V^{-1}(\mu-R_F\mathbf 1),\qquad w_i=\frac{Z_i}{\sum_jZ_j}.
$$
*Proof.* As $w^T\mathbf 1=1$, $\theta=\frac{w^T(\mu-R_F\mathbf 1)}{\sqrt{w^TVw}}$. This expression does not change on multiplying $w$ by a positive number, so the constraint can be ignored and applied at the end. The derivative with respect to $w_i$ is zero when
$$
\mu_i-R_F=\frac{\mu_P-R_F}{\sigma_P^2}\,(Vw)_i .
$$
With $Z=\frac{\mu_P-R_F}{\sigma_P^2}w$ it is the system above. $\blacksquare$

It is a maximum if $\sum_jZ_j>0$, that is, if $R_F$ is less than the return $\frac\beta\alpha$ of the [[Minimum variance portfolio]]. If it is greater, the tangency is on the inefficient branch.

### Greatest Sharpe ratio
$\theta_{\max}^2=(\mu-R_F\mathbf 1)^TV^{-1}(\mu-R_F\mathbf 1)$, by the Cauchy-Schwarz inequality.

### The first-order condition is the CAPM
Rewritten, it is $\mu_i-R_F=\beta_i(\mu_P-R_F)$ with $\beta_i=\frac{\operatorname{Cov}(R_i,R_P)}{\sigma_P^2}$. It is pure algebra, true for any tangency portfolio. The [[CAPM]] adds that this portfolio is the market.

### It does not depend on the investor
Risk aversion decides only how much goes into it ([[Two-fund separation theorem]]). Minimising $\frac A2\alpha^2\sigma^2-\alpha(\mu-R_F)$, the fraction is $\alpha^*=\frac{\mu-R_F}{A\sigma^2}$.

## Examples
**From the course.** $\mu=(14,8,20)$, $\sigma=(6,3,15)$, $\rho=(0.5,0.2,0.4)$, $R_F=5$:
$$
\begin{aligned}
9&=36Z_1+9Z_2+18Z_3\\3&=9Z_1+9Z_2+18Z_3\\15&=18Z_1+18Z_2+225Z_3
\end{aligned}
\qquad Z=\Big(\tfrac{14}{63},\tfrac1{63},\tfrac3{63}\Big),\quad w=\Big(\tfrac{14}{18},\tfrac1{18},\tfrac3{18}\Big).
$$
$\mu_P=14.67$, $\sigma_P^2=33.83$ and Sharpe ratio $1.66$. The third share has the greatest return and gets only 17 %, because of its risk.

**Second problem.** $\mu=(2,4,8)$, $\sigma=(2,5,10)$, $\rho_{12}=-0.2$, $\rho_{13}=0.7$, $\rho_{23}=-0.2$, $R_F=1$: $w=\left(\frac5{26},\frac{14}{26},\frac7{26}\right)$, $\mu_P=4.69$ and $\sigma_P^2=12.78$. The solution sheet prints another mean, 5.77, that does not correspond to these weights.

## See also
[[Sharpe ratio]], [[Risk-free asset]], [[Two-fund separation theorem]], [[Capital market line]], [[Efficient frontier]], [[CAPM]]
