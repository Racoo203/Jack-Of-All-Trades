---
title: "Function of Several Variables"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 2 - Funciones de varias variables"
unit: "Functions of Several Variables"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "MA1029 Semana 2 (Funciones de varias variables)"
tags: [multivariable-calculus, multivariable-functions]
---
## Definition
A **real-valued function of $n$ variables** is a rule $f:D\to\mathbb R$, $D\subseteq\mathbb R^n$, assigning one number $f(x_1,\dots,x_n)$ to each point of its **domain** $D$. Its **range** is $f(D)$. When only a formula is given, the domain is the largest set on which the formula makes sense.

For $n=2$ the **graph** $\{(x,y,z):z=f(x,y),\,(x,y)\in D\}$ is a surface in $\mathbb R^3$. A **level curve** (contour) is $\{(x,y):f(x,y)=k\}$, the projection of the trace of the graph at height $k$; a **contour map** draws several of them. For $n=3$ the analogous sets $f(x,y,z)=k$ are **level surfaces**.

## Properties
### Reading level sets
- Level curves for different $k$ never cross, because $f$ takes one value at each point.
- Closely spaced curves (for equally spaced $k$) mean a steep graph, and widely spaced curves a flat one.
- Where $f$ is differentiable with $\nabla f\neq\mathbf 0$, the [[Gradient]] is perpendicular to the level set through the point and points toward larger $k$.
- A linear function $ax+by+c$ has parallel straight level lines. A quadratic one has conic level curves, which is why its graph is a [[Quadric Surface]].

### Vector-valued functions
A function $\mathbf F:D\subseteq\mathbb R^n\to\mathbb R^m$ is a list of $m$ real-valued component functions. The case $n=1$ is a [[Parametric Curve]], and $n=m$ is a vector field (see [[Divergence]], [[Curl]]). Limits, continuity and differentiability are defined componentwise, and the derivative is the $m\times n$ Jacobian matrix (see [[Chain Rule (Multivariable)]]).

### Models
Most modeling quantities depend on several inputs: the volume of a cylinder $V(r,h)=\pi r^2h$, the wind chill $W(T,v)$, a production function $P(L,K)=bL^\alpha K^{1-\alpha}$ (Cobb–Douglas), a temperature field $T(x,y,z,t)$. Partial rates of change are [[Partial Derivative|partial derivatives]].

## Examples
**Domain.** For $f(x,y)=\dfrac{\sqrt{x+y+1}}{x-1}$ the domain is $\{(x,y):y\ge-x-1,\ x\neq1\}$, a closed half-plane with the line $x=1$ removed.

**Level curves.**
- $f(x,y)=\sqrt{9-x^2-y^2}$ has domain the disk $x^2+y^2\le9$ and range $[0,3]$. Its graph is the upper hemisphere of radius $3$, and its level curves are the circles $x^2+y^2=9-k^2$, $0\le k\le3$.
- $g(x,y)=y^2-x^2$ has level curves that are hyperbolas, with the pair of lines $y=\pm x$ at $k=0$. Its graph is a saddle (hyperbolic paraboloid).
- $h(x,y,z)=x^2+y^2+z^2$ has level surfaces that are spheres.

## See also
[[Limit and Continuity (Multivariable)]], [[Partial Derivative]], [[Gradient]], [[Quadric Surface]], [[Parametric Curve]]
