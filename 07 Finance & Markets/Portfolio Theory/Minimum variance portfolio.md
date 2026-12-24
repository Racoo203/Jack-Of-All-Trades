---
title: "Minimum variance portfolio"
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
The **global minimum variance portfolio** has the least variance of all, whatever its expected return:
$$
\min_ww^TVw\ \text{ s.t. }\ w^T\mathbf 1=1\qquad\Longrightarrow\qquad w_{MV}=\frac{V^{-1}\mathbf 1}{\mathbf 1^TV^{-1}\mathbf 1},\quad\sigma^2_{MV}=\frac1{\mathbf 1^TV^{-1}\mathbf 1}.
$$

## Properties
### Derivation
The Lagrangian $\frac12w^TVw-\eta(w^T\mathbf 1-1)$ gives $Vw=\eta\mathbf 1$, that is $w=\eta V^{-1}\mathbf 1$, and the constraint fixes $\eta=\frac1{\mathbf 1^TV^{-1}\mathbf 1}$. Then $\sigma^2=w^TVw=\eta w^T\mathbf 1=\eta$. $\blacksquare$

### Two assets
$$
w_1=\frac{\sigma_2^2-\rho_{12}\sigma_1\sigma_2}{\sigma_1^2+\sigma_2^2-2\rho_{12}\sigma_1\sigma_2},\qquad\sigma_{MV}^2=\frac{\sigma_1^2\sigma_2^2(1-\rho_{12}^2)}{\sigma_1^2+\sigma_2^2-2\rho_{12}\sigma_1\sigma_2}.
$$
*Proof.* Set to zero the derivative with respect to $w_1$ of the formula of the [[Portfolio variance]]. The second derivative is $2\operatorname{Var}(R_1-R_2)>0$. $\blacksquare$

If $\sigma_1>\sigma_2$, $w_1$ is negative when $\rho_{12}>\sigma_2/\sigma_1$. Without short sales, the solution is then to put everything in asset 2.

### Uncorrelated assets
$w_i\propto1/\sigma_i^2$.

### Same covariance with every portfolio
$\operatorname{Cov}(R_{MV},R_P)=w_P^TVw_{MV}=\eta\,w_P^T\mathbf 1=\sigma_{MV}^2$ for any $P$. If it were not so, moving a little towards or against $P$ would reduce the variance.

### It does not use expected returns
It is its advantage: $V$ is estimated better than $\mu$. It is the vertex of the [[Efficient frontier]], and the only efficient portfolio that can be calculated without $\mu$.

## Examples
**Two assets** (course). $\sigma=(0.20,0.18)$, covariance 0.01:
$$
w_1=\frac{0.0324-0.01}{0.04+0.0324-0.02}=0.4275,\qquad\sigma_{MV}=15.1\%,\quad\mu_{MV}=13.72\%.
$$

**Three assets.** With the shares of the [[Markowitz model]], $w_{MV}=(0,\,1.045,\,-0.045)$, $\mu=7.45$ and $\sigma=2.93$: less than the 3 of the least risky share, by selling some of the third short. Without short sales, everything goes to the second.

## See also
[[Portfolio variance]], [[Efficient frontier]], [[Markowitz model]], [[Diversification]], [[Lagrange Multipliers]], [[Zero-Beta CAPM]]
