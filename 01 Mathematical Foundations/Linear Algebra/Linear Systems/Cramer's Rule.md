---
title: "Cramer's Rule"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Metodos directos"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B deck M3-02 (Sistemas de ecuaciones lineales)"
tags: [computational-mathematics, linear-algebra, linear-systems, determinants]
---
## Definition
If $A$ is $n\times n$ with $\det A\ne0$, the solution of $Ax=b$ is
$$
x_i=\frac{\det A_i}{\det A},\qquad i=1,\dots,n,
$$
where $A_i$ is $A$ with column $i$ replaced by $b$.

## Properties
### Proof
$b=\sum_jx_ja_j$, with $a_j$ the columns of $A$. The [[Determinant]] is linear in column $i$:
$$
\det A_i=\det(a_1,\dots,\textstyle\sum_jx_ja_j,\dots,a_n)=\sum_jx_j\det(a_1,\dots,a_j,\dots,a_n).
$$
If $j\ne i$, column $a_j$ is repeated and the determinant is 0. Only $x_i\det A$ remains. $\blacksquare$

### When $\det A=0$
The rule does not apply. If some $\det A_i\neq0$, there is no solution, since $x_i\cdot0=\det A_i$ is impossible (the calculation of the proof holds for any solution). If all are 0, the determinants do not decide it: $x+y+z=1$, $x+y+z=2$, $x+y+z=3$ has all of them at zero and no solution.

### Cost
It needs $n+1$ determinants. With elimination that is $O(n^4)$, against $\frac23n^3$ of [[Gaussian Elimination]], and with cofactors $O((n+1)!)$, impossible already for $n=20$. It is used for $n=2$ and $3$, and for formulas with letters: for example, how the solution varies with a parameter. The formulas of variation of parameters in differential equations come from it ([[Variation of Parameters]]).

### Consequences
- If $A$ and $b$ have integer entries and $\det A=\pm1$, the solution is integer. It is the idea behind total unimodularity ([[Integer Programming]]).
- The inverse: $A^{-1}=\frac1{\det A}\operatorname{adj}A$, taking $b=e_j$.

## Examples
$4x+y+2z=9$, $\ 2x+4y-z=-5$, $\ x+y-3z=-9$:
$$
\det A=4(-12+1)-1(-6+1)+2(2-4)=-44+5-4=-43 .
$$
$$
\det A_1=9(-11)-1(15-9)+2(-5+36)=-99-6+62=-43,
$$
so $x=1$. In the same way $\det A_2=43$ and $\det A_3=-129$: $y=-1$, $z=3$.

## See also
[[Determinant]], [[System of Linear Equations]], [[Gaussian Elimination]], [[Invertible Matrix Theorem]], [[Integer Programming]]
