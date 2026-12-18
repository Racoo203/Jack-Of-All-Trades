---
title: "Curvilinear Coordinates"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Coordinate Systems"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Tarea 2 (transformaciones curvilíneas); F1009 Formulario P1 (5)–(6); F1010 Curvilineas and CoordenadasCurvilineas-SdV (factores de escala; Boas §10.8)"
tags: [vector-calculus, coordinates, jacobian]
---
## Definition
A **change of coordinates** is a $C^1$ bijection $T:(u,v,w)\mapsto(x,y,z)$ with $C^1$ inverse. Its **Jacobian matrix** is $\frac{\partial(x,y,z)}{\partial(u,v,w)}$. Homework 2 lays it out with rows $=$ the gradients with respect to $(u,v,w)$ of $x,y,z$ stacked as columns, i.e. the transpose of the usual layout. Determinants are the same either way.

The coordinates are **orthogonal curvilinear** if the tangent vectors $\partial_u T,\partial_v T,\partial_w T$ are mutually orthogonal. Then
$$h_u=\lVert\partial_uT\rVert,\quad h_v=\lVert\partial_vT\rVert,\quad h_w=\lVert\partial_wT\rVert$$
are the **scale factors**, and $e_u=\partial_uT/h_u$, etc. form a moving orthonormal frame.

| System | Map | Scale factors | Volume element |
|---|---|---|---|
| Cylindrical $(r,\theta,z)$ | $(r\cos\theta,\ r\sin\theta,\ z)$ | $1,\ r,\ 1$ | $r\,dr\,d\theta\,dz$ |
| Spherical $(r,\theta,\phi)$, $\theta$ azimuth, $\phi$ polar from $+z$ | $(r\cos\theta\sin\phi,\ r\sin\theta\sin\phi,\ r\cos\phi)$ | $1,\ r\sin\phi,\ r$ | $r^2\sin\phi\,dr\,d\theta\,d\phi$ |

Notation: this is the Marsden (mathematics) convention used in the course. Physics texts swap the roles of $\theta$ and $\phi$.

## Properties
### Change of variables
$\displaystyle\iiint_{T(R)}f\,dx\,dy\,dz=\iiint_Rf(T(u,v,w))\left\lvert\det\frac{\partial(x,y,z)}{\partial(u,v,w)}\right\rvert du\,dv\,dw$. The Jacobian determinant is the local volume scale factor (the [[Determinant]] of the linearization). For orthogonal coordinates it equals $h_uh_vh_w$.

### Chain rule for the gradient (homework 2, part 1)
$\left(f_u,f_v,f_w\right)^T=J^T\left(f_x,f_y,f_z\right)^T$, with $J=\frac{\partial(x,y,z)}{\partial(u,v,w)}$ in the usual layout, by the chain rule $f_u=f_xx_u+f_yy_u+f_zz_u$. Inverting expresses the Cartesian partials through the new ones.

### Frames
Cylindrical: $e_r=(\cos\theta,\sin\theta,0)$, $e_\theta=(-\sin\theta,\cos\theta,0)$, $e_z=e_3$.
Spherical: $e_r=(\cos\theta\sin\phi,\sin\theta\sin\phi,\cos\phi)$, $e_\theta=(-\sin\theta,\cos\theta,0)$, $e_\phi=(\cos\theta\cos\phi,\sin\theta\cos\phi,-\sin\phi)$.
The frames depend on position, so $\partial_\theta e_r=e_\theta$ (cylindrical) and similar terms appear when differentiating vector fields.

### Operators in orthogonal coordinates
$$\nabla f=\sum_i\frac{1}{h_i}\frac{\partial f}{\partial q_i}e_i,\qquad\nabla\cdot F=\frac{1}{h_1h_2h_3}\sum_{\text{cyc}}\partial_1(h_2h_3F_1),$$
$$\nabla^2f=\frac{1}{h_1h_2h_3}\sum_{\text{cyc}}\partial_1\!\left(\frac{h_2h_3}{h_1}\partial_1f\right).$$
The curl in orthogonal coordinates is the determinant formula in [[Curl]].
*Derivation of the gradient (homework 2 method).* Project the Cartesian $\nabla f$ onto the new frame: $\nabla f\cdot e_i=\frac{1}{h_i}\nabla f\cdot\partial_{q_i}T=\frac{1}{h_i}\partial_{q_i}f$ by the chain rule. The divergence formula follows from flux through a small curvilinear box of volume $h_1h_2h_3\,dq_1dq_2dq_3$ (or from $\nabla\cdot(F_1e_1)$ with $e_1=h_2h_3\nabla q_2\times\nabla q_3$).

Spherical Laplacian: $\nabla^2f=\frac{1}{r^2}\partial_r(r^2f_r)+\frac{1}{r^2\sin^2\phi}f_{\theta\theta}+\frac{1}{r^2\sin\phi}\partial_\phi(\sin\phi\,f_\phi)$.

### Polar velocity and acceleration
<!-- ADDED: F1010 homework (factores de escala) -->
Notation: F1010 writes $(\rho,\varphi)$ for polar coordinates. Since $\partial_\varphi e_\rho=e_\varphi$ and $\partial_\varphi e_\varphi=-e_\rho$, along a path $\dot e_\rho=\dot\varphi\,e_\varphi$ and $\dot e_\varphi=-\dot\varphi\,e_\rho$. Differentiating $\mathbf r=\rho\,e_\rho$ twice:
$$\mathbf v=\dot\rho\,e_\rho+\rho\dot\varphi\,e_\varphi,\qquad\mathbf a=(\ddot\rho-\rho\dot\varphi^2)\,e_\rho+(\rho\ddot\varphi+2\dot\rho\dot\varphi)\,e_\varphi .$$
The centripetal term $-\rho\dot\varphi^2$ and the Coriolis term $2\dot\rho\dot\varphi$ come only from the rotation of the frame.

### Other orthogonal systems
<!-- ADDED: F1010 homework (factores de escala) -->
Parabolic cylindrical coordinates $x=uv$, $y=\tfrac12(u^2-v^2)$, $z=z$: $\partial_u\mathbf r=(v,u,0)$ and $\partial_v\mathbf r=(u,-v,0)$ are orthogonal, with $h_u=h_v=\sqrt{u^2+v^2}$, $h_z=1$, so $\nabla^2f=\frac{f_{uu}+f_{vv}}{u^2+v^2}+f_{zz}$. The Laplacian in each system is what [[Separation of Variables (PDE)]] separates; in cylindrical coordinates it leads to [[Bessel Functions]].

## Examples
Cylindrical divergence (the template homework 2 asks you to replicate in spherical coordinates): with $h=(1,r,1)$,
$$\nabla\cdot F=\frac{1}{r}\left[\partial_r(rF_r)+\partial_\theta F_\theta+\partial_z(rF_z)\right]=\frac1r\partial_r(rF_r)+\frac1r\partial_\theta F_\theta+\partial_zF_z .$$
Spherical, with $(h_r,h_\theta,h_\phi)=(1,r\sin\phi,r)$:
$$\nabla\cdot F=\frac{1}{r^2\sin\phi}\left[\partial_r(r^2\sin\phi\,F_r)+\partial_\theta(rF_\theta)+\partial_\phi(r\sin\phi\,F_\phi)\right].$$
Check on $F=r\,e_r=(x,y,z)$: $\frac{1}{r^2}\partial_r(r^3)=3$ ✓.

## See also
[[Gradient]], [[Divergence]], [[Curl]], [[Determinant]], [[Surface Integral]], [[Divergence Theorem]], [[Separation of Variables (PDE)]], [[Laplace's Equation]]
