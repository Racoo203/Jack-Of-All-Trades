---
title: "Hessian Matrix"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Partial Derivatives"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, partial-derivatives, optimization]
---
## Definition
For $f:\mathbb R^n\to\mathbb R$ with second partial derivatives at $\mathbf x$, the **Hessian matrix** is
$$H_f(\mathbf x)=\left[\frac{\partial^2f}{\partial x_i\,\partial x_j}(\mathbf x)\right]_{i,j=1}^n,\qquad H=\begin{pmatrix}f_{xx}&f_{xy}\\f_{yx}&f_{yy}\end{pmatrix}\ (n=2).$$
It is the Jacobian matrix of the gradient map $\mathbf x\mapsto\nabla f(\mathbf x)$.

## Properties
### Symmetry
If $f\in C^2$, $H_f$ is symmetric by [[Schwarz's Theorem]]. By the [[Spectral Theorem]] it then has real eigenvalues and an orthonormal eigenbasis: the **principal directions** of curvature of $f$ at the point.

### Second-order approximation
For $f\in C^2$, [[Taylor's Theorem]] gives
$$f(\mathbf x+\mathbf h)=f(\mathbf x)+\nabla f(\mathbf x)\cdot\mathbf h+\tfrac12\mathbf h^TH_f(\mathbf x)\mathbf h+o(\lVert\mathbf h\rVert^2).$$
The quadratic term $\tfrac12\mathbf h^TH\mathbf h$ is a quadratic form. Its sign behaviour ([[Definiteness of Quadratic Forms]]) decides how $f$ bends: in the eigenbasis it is $\tfrac12\sum\lambda_iu_i^2$, a [[Quadric Surface]] model of the graph.

### Classifying critical points
At a critical point ($\nabla f=\mathbf 0$), the linear term vanishes:
- $H$ positive definite (all $\lambda_i>0$) ⇒ strict local minimum;
- $H$ negative definite ⇒ strict local maximum;
- $H$ indefinite (eigenvalues of both signs) ⇒ saddle point;
- $H$ singular semidefinite ⇒ the test is inconclusive.

For $n=2$ this is the test on $D=\det H=f_{xx}f_{yy}-f_{xy}^2$. Proofs and the two-variable version are in [[Optimality Conditions (Unconstrained)]].

### Convexity
For $f\in C^2$ on an open convex set, $f$ is convex iff $H_f$ is positive semidefinite everywhere; positive definite everywhere implies strictly convex (see [[Convex Function]]). The converse of the last statement fails: $x^4$ is strictly convex with $f''(0)=0$.

### Uses in algorithms
[[Newton's Method (Optimization)]] steps by $-H^{-1}\nabla f$, which minimizes the quadratic model. Quasi-Newton methods build an approximation of $H$ (or $H^{-1}$) from gradient differences.

## Examples
$f(x,y)=x^3-3xy+y^3$: $\nabla f=\langle3x^2-3y,\,3y^2-3x\rangle$ vanishes at $(0,0)$ and $(1,1)$, and
$$H=\begin{pmatrix}6x&-3\\-3&6y\end{pmatrix}.$$
- At $(0,0)$: $\det H=-9<0$, eigenvalues $\pm3$, so it is a saddle.
- At $(1,1)$: $\det H=36-9=27>0$ and $f_{xx}=6>0$ (eigenvalues $3$ and $9$), so it is a local minimum, with $f(1,1)=-1$. It is not global, since $f\to-\infty$ along $x=y\to-\infty$.

## See also
[[Partial Derivative]], [[Schwarz's Theorem]], [[Taylor's Theorem]], [[Definiteness of Quadratic Forms]], [[Optimality Conditions (Unconstrained)]], [[Convex Function]], [[Newton's Method (Optimization)]], [[Linearization]]
