---
title: "Sequences and Summations"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 1, Sucesiones y Sumatorias"
unit: "Proof Techniques"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC1003B module 1 contents list"
tags: [computational-mathematics, mathematical-logic, sums]
---
## Definition
A **sequence** is a [[Function]] with domain $\mathbb N$ (or $\{0,1,\dots\}$), written $a_1,a_2,\dots$ A **summation** adds its terms:
$$
\sum_{i=m}^na_i=a_m+a_{m+1}+\dots+a_n,
$$
and it is $0$ if $n<m$. The index is a dummy variable: $\sum_ia_i=\sum_ja_j$.

- **Arithmetic**: $a_i=a+(i-1)d$. **Geometric**: $a_i=ar^{i-1}$.

## Properties
### Rules
- Linearity: $\sum(\alpha a_i+\beta b_i)=\alpha\sum a_i+\beta\sum b_i$. But $\sum a_ib_i\ne\sum a_i\sum b_i$.
- Change of index: $\sum_{i=m}^na_i=\sum_{j=0}^{n-m}a_{j+m}$.
- Finite double sums can be exchanged. In a triangle the limits change:
$$
\sum_{i=1}^n\sum_{j=1}^ia_{ij}=\sum_{j=1}^n\sum_{i=j}^na_{ij}.
$$

### Closed forms
| Sum | Value |
|---|---|
| $\sum_{i=1}^ni$ | $\frac{n(n+1)}2$ |
| $\sum_{i=1}^ni^2$ | $\frac{n(n+1)(2n+1)}6$ |
| $\sum_{i=1}^ni^3$ | $\left(\frac{n(n+1)}2\right)^2$ |
| $\sum_{i=0}^{n}r^i$, $r\ne1$ | $\frac{r^{n+1}-1}{r-1}$ |
| $\sum_{i=1}^{n}i\,r^{i}$, $r\neq1$ | $\frac{r\,(1-(n+1)r^n+nr^{n+1})}{(1-r)^2}$ |

**Geometric.** With $S=\sum_{i=0}^nr^i$, $rS-S=r^{n+1}-1$: everything in the middle cancels. If $\lvert r\rvert<1$, letting $n\to\infty$ gives $\frac1{1-r}$.

**The last** is $r$ times the derivative of the geometric one with respect to $r$.

### Telescoping
$\sum_{i=1}^n(b_{i+1}-b_i)=b_{n+1}-b_1$. It is the discrete version of the fundamental theorem of calculus, and it *finds* formulas: from $(i+1)^3-i^3=3i^2+3i+1$, adding from 1 to $n$,
$$
(n+1)^3-1=3\sum i^2+3\,\frac{n(n+1)}2+n,
$$
and solving gives $\sum i^2$. $\blacksquare$

### Comparison with an integral
If $f$ is positive and decreasing, $\int_1^{n+1}f\le\sum_{i=1}^nf(i)\le f(1)+\int_1^nf$. For $f(x)=1/x$: $\ln(n+1)\le H_n\le1+\ln n$. The harmonic sum grows like a logarithm.

## Examples
**Cost of a double loop.** `for i in 1..n: for j in i..n:` executes its body $\sum_{i=1}^n(n-i+1)=\frac{n(n+1)}2$ times, which is $O(n^2)$ ([[Big-O Notation]]).

**Telescoping.** $\sum_{i=1}^n\frac1{i(i+1)}=\sum\left(\frac1i-\frac1{i+1}\right)=1-\frac1{n+1}$.

**Payments.** The present value of $n$ payments of 1 at rate $r$ is geometric with ratio $\frac1{1+r}$, and gives the annuity factor of [[Business Case]].

## See also
[[Mathematical Induction]], [[Recursive Definition]], [[Big-O Notation]], [[Function]], [[Business Case]]
