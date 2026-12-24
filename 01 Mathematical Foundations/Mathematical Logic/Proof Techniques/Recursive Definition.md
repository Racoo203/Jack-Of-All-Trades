---
title: "Recursive Definition"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC1003B"
course_name: "Computational Mathematics"
course_unit: "Module 2, Recursion"
unit: "Proof Techniques"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "TC1003B module 2 contents list"
tags: [computational-mathematics, mathematical-logic, recursion]
---
## Definition
A **recursive definition** describes an object through smaller cases of itself. It has:
1. **base cases**, given directly;
2. a **recursive rule**, which reduces each case to earlier ones.

For example, $0!=1$ and $n!=n\,(n-1)!$; or the Fibonacci numbers $F_0=0$, $F_1=1$, $F_n=F_{n-1}+F_{n-2}$.

A sequence defined like this satisfies a **recurrence relation**. A **closed form** calculates $a_n$ without the previous terms.

## Properties
### It is well defined
If each case is reduced to strictly smaller natural numbers until a base, there is exactly one function that satisfies the definition. *Proof*, by strong induction: the bases are fixed, and the value at $n$ is determined by values already determined. $\blacksquare$

If the cases do not get smaller there is no guarantee. $f(n)=f(n+1)$ is satisfied by any constant, and a program with it does not end.

### Linear recurrences with constant coefficients
<!-- ADDED: canonical, not in source notes -->
For $a_n=c_1a_{n-1}+c_2a_{n-2}$, try $a_n=r^n$: it works if $r^2=c_1r+c_2$ (**characteristic equation**).
- Two distinct roots: $a_n=\alpha r_1^n+\beta r_2^n$.
- One double root: $a_n=(\alpha+\beta n)r^n$.

$\alpha$ and $\beta$ come from the two initial values. It is the discrete version of [[Homogeneous Linear ODE with Constant Coefficients]] (see also [[Second Order Difference Equation]]).

### Recursion in programs
Each pending call occupies a place on the [[Stack]], so depth costs memory. And the same case may be calculated many times: the direct function for $F_n$ makes $2F_{n+1}-1$ calls, which is exponential. Storing the results (**memoisation**) leaves $O(n)$.

### Divide and conquer
$T(n)=aT(n/b)+O(n^d)$ describes splitting into $a$ parts of size $n/b$. With $a=2$, $b=2$, $d=1$ (as in [[Merge Sort]]) there are $\log_2n$ levels of cost $n$, that is, $O(n\log n)$.

## Examples
**Fibonacci.** $r^2=r+1$ has roots $\varphi=\frac{1+\sqrt5}2$ and $\psi=\frac{1-\sqrt5}2$. From $F_0=0$, $\beta=-\alpha$; from $F_1=1$, $\alpha(\varphi-\psi)=\alpha\sqrt5=1$. So
$$
F_n=\frac{\varphi^n-\psi^n}{\sqrt5}.
$$
As $\lvert\psi^n/\sqrt5\rvert<\tfrac12$, $F_n$ is the integer nearest to $\varphi^n/\sqrt5$.

**Towers of Hanoi.** To move $n$ disks, move $n-1$, then the largest, then $n-1$: $T_n=2T_{n-1}+1$, $T_1=1$. Adding 1, $T_n+1=2(T_{n-1}+1)$, so $T_n=2^n-1$.

## See also
[[Mathematical Induction]], [[Sequences and Summations]], [[Second Order Difference Equation]], [[Merge Sort]], [[Stack]], [[Function]], [[Recursion]]
