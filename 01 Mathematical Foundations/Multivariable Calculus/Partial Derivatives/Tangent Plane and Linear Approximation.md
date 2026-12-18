---
title: "Tangent Plane and Linear Approximation"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Partial Derivatives"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, partial-derivatives, differentiability]
---
## Definition
$f:D\subseteq\mathbb R^n\to\mathbb R$ is **differentiable** at an interior point $\mathbf a$ if there is a vector $\nabla f(\mathbf a)$ such that
$$\lim_{\mathbf h\to\mathbf 0}\frac{f(\mathbf a+\mathbf h)-f(\mathbf a)-\nabla f(\mathbf a)\cdot\mathbf h}{\lVert\mathbf h\rVert}=0 .$$
The vector is then necessarily the vector of partial derivatives (take $\mathbf h$ along each axis). For $n=2$ at $(x_0,y_0)$ with $z_0=f(x_0,y_0)$:
- the **tangent plane** is $z-z_0=f_x(x_0,y_0)(x-x_0)+f_y(x_0,y_0)(y-y_0)$, with normal $\langle f_x,f_y,-1\rangle$;
- the **linearization** is $L(x,y)=z_0+f_x(x-x_0)+f_y(y-y_0)$, and $f\approx L$ near the point;
- the **total differential** is $dz=f_x\,dx+f_y\,dy$, the change of $L$, used to approximate $\Delta z$.

## Properties
### Differentiable implies continuous
The definition gives $f(\mathbf a+\mathbf h)-f(\mathbf a)=\nabla f\cdot\mathbf h+o(\lVert\mathbf h\rVert)\to0$.

### Continuous partials imply differentiable
If $f_x,f_y$ exist near $(a,b)$ and are continuous at $(a,b)$, then $f$ is differentiable there.
*Proof.* Write
$$f(a+h,b+k)-f(a,b)=[f(a+h,b+k)-f(a,b+k)]+[f(a,b+k)-f(a,b)]=f_x(c,b+k)\,h+f_y(a,d)\,k$$
by the [[Mean Value Theorem]], with $c$ between $a$ and $a+h$ and $d$ between $b$ and $b+k$. Subtracting $f_x(a,b)h+f_y(a,b)k$ leaves $\varepsilon_1h+\varepsilon_2k$, where $\varepsilon_1=f_x(c,b+k)-f_x(a,b)\to0$ and $\varepsilon_2=f_y(a,d)-f_y(a,b)\to0$ by continuity. Since $\lvert h\rvert,\lvert k\rvert\le\lVert(h,k)\rVert$, the remainder is $o(\lVert(h,k)\rVert)$.

### Neither converse holds
- Partials can exist without differentiability: $\frac{xy}{x^2+y^2}$ with value $0$ at the origin (it is not even continuous; see [[Partial Derivative]]).
- A function can be differentiable with discontinuous partials: $(x^2+y^2)\sin\frac1{\sqrt{x^2+y^2}}$ at the origin.

### Tangent plane to a level surface
If $F(x,y,z)=k$ defines a surface and $\nabla F(P_0)\neq\mathbf 0$, every curve in the surface through $P_0$ has a velocity orthogonal to $\nabla F(P_0)$ (differentiate $F(\mathbf r(t))=k$ with the [[Chain Rule (Multivariable)]]). So the tangent plane is $\nabla F(P_0)\cdot(\mathbf x-\mathbf x_0)=0$, and the normal line has direction $\nabla F(P_0)$. The graph case is $F=f(x,y)-z$.

### Error propagation
If $x,y$ are measured with errors $dx,dy$, the error in $z=f(x,y)$ is about $dz$, and the relative error is $dz/z$. For products of powers $z=Cx^py^q$, $\frac{dz}{z}=p\frac{dx}{x}+q\frac{dy}{y}$.

### Second order
The next term of the approximation is $\tfrac12\mathbf h^TH\mathbf h$, with $H$ the [[Hessian Matrix]] (see [[Taylor's Theorem]]).

## Examples
**Linearization.** $f(x,y)=xe^{xy}$ at $(1,0)$: $f=1$, $f_x=e^{xy}(1+xy)=1$ and $f_y=x^2e^{xy}=1$, so $L(x,y)=x+y$. Then $f(1.1,-0.1)\approx1.0$, against the true value $1.1e^{-0.11}\approx0.9854$.

**Measurement error.** A cone with $r=10$ cm and $h=25$ cm, each measured to within $0.1$ cm. Since $V=\tfrac13\pi r^2h$,
$$dV=\tfrac23\pi rh\,dr+\tfrac13\pi r^2\,dh=\tfrac{500\pi}{3}(0.1)+\tfrac{100\pi}{3}(0.1)=20\pi\approx63\ \text{cm}^3,$$
compared with $V\approx2618$ cm³, a relative error of about $2.4\%$.

## See also
[[Partial Derivative]], [[Gradient]], [[Chain Rule (Multivariable)]], [[Directional Derivative]], [[Lines and Planes in Space]], [[Taylor's Theorem]], [[Linearization]]
