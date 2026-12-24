---
title: "System of Linear Equations"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 3, Sistemas de ecuaciones lineales"
unit: "Linear Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1003B decks M3-02 and AplicacionesSistEcLineales; Chapra & Canale, Numerical Methods for Engineers"
tags: [computational-mathematics, linear-algebra, linear-systems]
---
## Definition
A **linear system** of $m$ equations with $n$ unknowns is
$$
a_{i1}x_1+\dots+a_{in}x_n=b_i,\quad i=1,\dots,m,\qquad\text{or}\qquad Ax=b,
$$
with $A$ the $m\times n$ matrix of coefficients. The **augmented** matrix is $[A\mid b]$. If $b=0$ the system is **homogeneous**.

It is **consistent** if it has some solution.

Two readings of $Ax=b$:
- by rows: the intersection of $m$ hyperplanes;
- by columns: $x_1a_1+\dots+x_na_n=b$. Is $b$ a combination of the columns of $A$?

## Properties
### None, one, or infinitely many
*Proof.* If $x\neq y$ are solutions, so is $x+t(y-x)$ for every $t\in\mathbb R$, because $A(x+t(y-x))=b+t(b-b)=b$. So there cannot be exactly two. $\blacksquare$

### Which one: the ranks
| Condition | Solutions |
|---|---|
| $\operatorname{rank}A<\operatorname{rank}[A\mid b]$ | none |
| $\operatorname{rank}A=\operatorname{rank}[A\mid b]=n$ | one |
| $\operatorname{rank}A=\operatorname{rank}[A\mid b]<n$ | infinitely many, with $n-\operatorname{rank}A$ free parameters |

The first says that $b$ is not in the space of the columns. For a square $A$, "one for each $b$" is one of the conditions of the [[Invertible Matrix Theorem]].

### Structure of the solutions
If $x_p$ is one solution, all the others are $x_p+z$ with $Az=0$. *Proof*: $A(x-x_p)=0$ if and only if $x$ is a solution. $\blacksquare$ A homogeneous system is always consistent, and with $n>m$ it has non-zero solutions.

### Ways to solve it
| Method | Cost | When |
|---|---|---|
| [[Gaussian Elimination]] | $\approx\frac23n^3$ | the general one |
| [[LU Factorization]] | the same, and $2n^2$ for each new $b$ | many right-hand sides |
| [[Cramer's Rule]] | $n+1$ determinants | $n=2,3$, or formulas |
| Inverse, $x=A^{-1}b$ | $\approx2n^3$ | almost never; it is slower and less precise |
| [[Jacobi and Gauss-Seidel Methods]] | per iteration, the non-zero entries | large matrices with many zeros |

With more equations than unknowns there is usually no exact solution, and one minimises the error instead ([[Simple Linear Regression and Least Squares]]). How much an error in $b$ is amplified is measured by the [[Condition Number]].

## Examples
**From words to a system** (course). A hotel buys 200 units of pillows, blankets and duvets for 7500 euros. They cost 16, 50 and 80 euros, and there are as many pillows as blankets and duvets together. With $x,y,z$ units of each,
$$
x+y+z=200,\qquad16x+50y+80z=7500,\qquad x-y-z=0 .
$$
Adding the first and third, $2x=200$ and $x=100$. Then $y+z=100$ and $50y+80z=5900$, so $30z=900$: $z=30$, $y=70$. The last step is to interpret it: 100 pillows, 70 blankets and 30 duvets, all of them positive integers, as they had to be.

**Three cases** with $x+y=1$ as first equation. Adding $x-y=1$: one solution, $(1,0)$. Adding $2x+2y=2$: infinitely many, $(1-t,t)$. Adding $2x+2y=3$: none.

## See also
[[Gaussian Elimination]], [[Matrix Operations]], [[Invertible Matrix Theorem]], [[LU Factorization]], [[Cramer's Rule]], [[Jacobi and Gauss-Seidel Methods]], [[Condition Number]]
