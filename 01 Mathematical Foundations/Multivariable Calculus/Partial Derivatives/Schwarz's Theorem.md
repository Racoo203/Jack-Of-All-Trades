---
title: "Schwarz's Theorem"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Partial Derivatives"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, partial-derivatives]
---
## Definition
**Schwarz's theorem** (also Clairaut's theorem, symmetry of second derivatives). Let $f$ be defined on an open set containing $(a,b)$. Suppose $f_x$, $f_y$ and $f_{xy}$ exist on that set and $f_{xy}$ and $f_{yx}$ are continuous at $(a,b)$. Then
$$f_{xy}(a,b)=f_{yx}(a,b).$$
In particular this holds for every $f\in C^2$, and for $f\in C^k$ the order of any $k$ partial differentiations is irrelevant.

## Properties
### Proof
For small $h\neq0$ consider the double difference
$$\Delta(h)=f(a+h,b+h)-f(a+h,b)-f(a,b+h)+f(a,b).$$
*First way.* Let $g(x)=f(x,b+h)-f(x,b)$, so $\Delta(h)=g(a+h)-g(a)$. Since $f_x$ exists, $g$ is differentiable, and the [[Mean Value Theorem]] gives $c_1$ between $a$ and $a+h$ with
$$\Delta(h)=h\,g'(c_1)=h\,[f_x(c_1,b+h)-f_x(c_1,b)].$$
Since $f_{xy}=(f_x)_y$ exists, the Mean Value Theorem in $y$ gives $d_1$ between $b$ and $b+h$ with $\Delta(h)=h^2f_{xy}(c_1,d_1)$.

*Second way.* Let $k(y)=f(a+h,y)-f(a,y)$, so $\Delta(h)=k(b+h)-k(b)$. The same two steps, in the other order, give $\Delta(h)=h^2f_{yx}(c_2,d_2)$ for some $(c_2,d_2)$ in the same square.

Hence $f_{xy}(c_1,d_1)=f_{yx}(c_2,d_2)$. As $h\to0$ both points tend to $(a,b)$, and continuity of the two mixed partials at $(a,b)$ gives the equality. (Applying the MVT in the second way needs $f_{yx}$ to exist near the point; this is part of the continuity hypothesis.)

### The hypothesis matters
For
$$f(x,y)=\frac{xy(x^2-y^2)}{x^2+y^2},\qquad f(0,0)=0,$$
one computes $f_x(0,y)=-y$ and $f_y(x,0)=x$. So $f_{xy}(0,0)=\frac{\partial}{\partial y}(-y)=-1$ but $f_{yx}(0,0)=\frac{\partial}{\partial x}(x)=1$. The mixed partials exist everywhere but are not continuous at the origin.

### Consequences
- The [[Hessian Matrix]] of a $C^2$ function is symmetric, so it has real eigenvalues and an orthonormal eigenbasis ([[Spectral Theorem]]).
- **Test for gradient fields.** If $\mathbf F=\langle P,Q\rangle=\nabla f$ with $f\in C^2$, then $P_y=f_{xy}=f_{yx}=Q_x$. So $P_y\neq Q_x$ proves that $\mathbf F$ is not a gradient field. The converse needs a simply connected domain (see [[Gradient]], [[Curl]]).
- $\operatorname{curl}(\nabla f)=\mathbf 0$ and $\operatorname{div}(\operatorname{curl}\mathbf F)=0$ for smooth fields are both mixed-partial cancellations.

## Examples
$f(x,y)=x^3+x^2y^3-2y^2$: $f_{xy}=(3x^2+2xy^3)_y=6xy^2$ and $f_{yx}=(3x^2y^2-4y)_x=6xy^2$, equal as predicted.

$\mathbf F=\langle y,-x\rangle$: $P_y=1\neq-1=Q_x$, so $\mathbf F$ is not the gradient of any function.

## See also
[[Partial Derivative]], [[Hessian Matrix]], [[Mean Value Theorem]], [[Gradient]], [[Curl]]
