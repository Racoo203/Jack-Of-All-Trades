---
title: "Homogeneous Linear ODE with Constant Coefficients"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "2. Ecuaciones diferenciales ordinarias de segundo orden"
unit: "Higher-Order Linear Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 S3_A1 Masa resorte EDL de segundo orden, S3_A4 Actividad EDCC H y NH, Quiz AC3 Polinomio auxiliar; Zill & Cullen §4.3"
tags: [differential-equations, second-order-odes, linear-odes]
---
## Definition
For $y''+ay'+by=0$ with real constants $a,b$, try $y=e^{mx}$. Substituting gives $e^{mx}(m^2+am+b)=0$, so $m$ must be a root of the **characteristic (auxiliary) equation**
$$m^2+am+b=0,\qquad m=\frac{-a\pm\sqrt{a^2-4b}}{2}.$$
| Roots | General solution |
|---|---|
| real, distinct $m_1\neq m_2$ ($a^2>4b$) | $y=c_1e^{m_1x}+c_2e^{m_2x}$ |
| real, repeated $m$ ($a^2=4b$) | $y=(c_1+c_2x)e^{mx}$ |
| complex $p\pm qi$ ($a^2<4b$) | $y=e^{px}(c_1\cos qx+c_2\sin qx)$ |

The same recipe works for order $n$: each root $m$ of multiplicity $k$ contributes $e^{mx},xe^{mx},\dots,x^{k-1}e^{mx}$, and each complex pair of multiplicity $k$ contributes $x^je^{px}\cos qx,\ x^je^{px}\sin qx$ for $j<k$.

## Properties
### Each case gives a fundamental set
- Distinct real roots: $e^{m_1x}/e^{m_2x}=e^{(m_1-m_2)x}$ is not constant, so the two are independent.
- Repeated root: the second solution $xe^{mx}$ comes from [[Reduction of Order]] (here $m=-a/2$, $e^{-\int a}/e^{2mx}=1$); independence since $x$ is not constant.
- Complex roots: $e^{(p\pm qi)x}=e^{px}(\cos qx\pm i\sin qx)$ by Euler's formula (see [[Complex Exponential and Logarithm]]). Real and imaginary parts of a complex solution are real solutions (the operator has real coefficients), and their Wronskian is $qe^{2px}\neq0$.
In every case the [[Linear Ordinary Differential Equation|general theory]] says two independent solutions span the whole solution space.

### Operator view
Write $D=\frac{d}{dx}$. Then $D^2+aD+b=(D-m_1)(D-m_2)$, and $(D-m)[x^je^{mx}]=jx^{j-1}e^{mx}$, so $(D-m)^k$ kills $x^je^{mx}$ for $j<k$. This is the reason for the multiplicity rule, and it also underlies the annihilator form of the [[Method of Undetermined Coefficients]].

<!-- ADDED: canonical, not in course sources -->
### Link to systems and stability
The substitution $u_1=y$, $u_2=y'$ turns the equation into $\mathbf u'=A\mathbf u$ with $A=\begin{pmatrix}0&1\\-b&-a\end{pmatrix}$, whose characteristic polynomial is $\lambda^2+a\lambda+b$: the characteristic roots are the eigenvalues used in the [[Eigenvalue Method for Linear Systems]], and all solutions decay to $0$ iff both roots have negative real part ($a>0$, $b>0$; see [[Trace-Determinant Plane]]).

## Examples
- $y''-5y'+6y=0$: $m=2,3$, $y=c_1e^{2x}+c_2e^{3x}$.
- $y''+4y'+4y=0$: $m=-2$ double, $y=(c_1+c_2x)e^{-2x}$.
- $y''+2y'+5y=0$: $m=-1\pm2i$, $y=e^{-x}(c_1\cos2x+c_2\sin2x)$. With $y(0)=1$, $y'(0)=0$: $c_1=1$, $-c_1+2c_2=0\Rightarrow c_2=\tfrac12$.

## See also
[[Linear Ordinary Differential Equation]], [[Method of Undetermined Coefficients]], [[Variation of Parameters]], [[Cauchy-Euler Equation]], [[Mass-Spring System]], [[Eigenvalue Method for Linear Systems]], [[Second-Order System Response]]
