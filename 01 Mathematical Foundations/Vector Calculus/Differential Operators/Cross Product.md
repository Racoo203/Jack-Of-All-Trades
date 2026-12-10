---
title: "Cross Product"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Differential Operators"
course_code: "F1009"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1009 Tarea 1 (vectores y productos); F1009 course policies (Levi-Civita symbol)"
tags: [vector-calculus, vector-algebra]
---
## Definition
For $u,v\in\mathbb{R}^3$ the **cross product** is
$$u\times v=\det\begin{pmatrix}e_1&e_2&e_3\\u_1&u_2&u_3\\v_1&v_2&v_3\end{pmatrix}=(u_2v_3-u_3v_2,\ u_3v_1-u_1v_3,\ u_1v_2-u_2v_1).$$
In index notation with the **Levi-Civita symbol** $\varepsilon_{ijk}$ ($+1$ for even permutations of $(1,2,3)$, $-1$ for odd ones, $0$ if an index repeats) and summation over repeated indices:
$$(u\times v)_i=\varepsilon_{ijk}u_jv_k .$$

## Properties
### Algebraic rules
Bilinear; anticommutative $u\times v=-v\times u$ (so $u\times u=0$); not associative. $e_1\times e_2=e_3$, $e_2\times e_3=e_1$, $e_3\times e_1=e_2$.

### Geometry: $\lVert u\times v\rVert=\lVert u\rVert\lVert v\rVert\sin\theta$
$u\times v$ is orthogonal to both $u$ and $v$ ($u\cdot(u\times v)$ is a determinant with two equal rows), oriented by the right-hand rule, and its length is the area of the parallelogram spanned by $u,v$.
*Proof of the length (Lagrange identity).* Expanding both sides componentwise gives $\lVert u\times v\rVert^2=\lVert u\rVert^2\lVert v\rVert^2-(u\cdot v)^2$. With $u\cdot v=\lVert u\rVert\lVert v\rVert\cos\theta$ this is $\lVert u\rVert^2\lVert v\rVert^2(1-\cos^2\theta)$, and $\sin\theta\ge0$ for $\theta\in[0,\pi]$.

### Scalar triple product
$u\cdot(v\times w)=\det[u\ v\ w]=\varepsilon_{ijk}u_iv_jw_k$: the signed volume of the parallelepiped. It is invariant under cyclic permutations. If $u,v,w$ are **coplanar**, the volume is $0$: one is a combination of the other two, so the determinant vanishes (or: $v\times w$ is normal to the plane, hence orthogonal to $u$).

### The $\varepsilon$–$\delta$ identity and BAC–CAB
$\varepsilon_{ijk}\varepsilon_{imn}=\delta_{jm}\delta_{kn}-\delta_{jn}\delta_{km}$. From it,
$$u\times(v\times w)=v\,(u\cdot w)-w\,(u\cdot v).$$
*Proof.* $[u\times(v\times w)]_i=\varepsilon_{ijk}u_j\varepsilon_{kmn}v_mw_n=\varepsilon_{kij}\varepsilon_{kmn}u_jv_mw_n=(\delta_{im}\delta_{jn}-\delta_{in}\delta_{jm})u_jv_mw_n=v_i(u\cdot w)-w_i(u\cdot v)$.

### Jacobi identity
$u\times(v\times w)+v\times(w\times u)+w\times(u\times v)=0$.
*Proof.* By BAC–CAB the sum is $[v(u\cdot w)-w(u\cdot v)]+[w(v\cdot u)-u(v\cdot w)]+[u(w\cdot v)-v(w\cdot u)]=0$; every term cancels with another.

### Product rule along curves
For differentiable curves $c_1,c_2$: $\frac{d}{dt}(c_1\cdot c_2)=c_1'\cdot c_2+c_1\cdot c_2'$ and $\frac{d}{dt}(c_1\times c_2)=c_1'\times c_2+c_1\times c_2'$ (order matters), by differentiating componentwise.

## Examples
Laws of optics in vector form (homework 1): unit incident ray $u_1$, reflected $u_3$, refracted $u_2$, unit surface normal $u$. For unit vectors $\lVert a\times u\rVert=\sin\theta_a$, and $a\times u$ is normal to the plane of $a$ and $u$, so both laws (including "all rays lie in one plane with the normal") become cross-product equations:
$$\text{reflection: } u_3\times u=u_1\times u,\qquad\text{refraction (Snell): }\eta_1\,(u_1\times u)=\eta_2\,(u_2\times u).$$
Check for reflection: the mirror image of $u_1$ is $u_3=u_1-2(u_1\cdot u)\,u$, and $u\times u=0$ gives $u_3\times u=u_1\times u$.

## See also
[[Curl]], [[Surface Integral]], [[Determinant]], [[Inner Product Space]]
