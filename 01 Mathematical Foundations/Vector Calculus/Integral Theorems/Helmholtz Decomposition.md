---
title: "Helmholtz Decomposition"
domain: "Mathematical Foundations"
course: "Vector Calculus"
course_name: "Mathematical Methods for Physics"
unit: "Integral Theorems"
course_code: "F1009"
level: BSc
status: seeding
confidence: 0
source: canonical
source_ref: "F1009 course policies (syllabus lists the Helmholtz theorem)"
tags: [vector-calculus, potential-theory]
---
## Definition
**Helmholtz's theorem.** A sufficiently smooth vector field $F$ on $\mathbb{R}^3$ that decays fast enough at infinity (faster than $1/r$) can be written uniquely as
$$F=-\nabla\phi+\nabla\times A,$$
the sum of an irrotational (curl-free) part and a solenoidal (divergence-free) part, with
$$\phi(x)=\frac{1}{4\pi}\iiint\frac{\nabla'\cdot F(x')}{\lVert x-x'\rVert}\,dV',\qquad A(x)=\frac{1}{4\pi}\iiint\frac{\nabla'\times F(x')}{\lVert x-x'\rVert}\,dV'.$$
Equivalently: **a field is determined by its divergence and its curl** (plus boundary/decay conditions).
<!-- UNVERIFIED: syllabus names the theorem but no class material on its exact statement or hypotheses was in the download; check the decay condition and the form your course used -->

## Properties
### Why divergence and curl suffice (uniqueness)
If $F$ and $G$ have the same divergence and curl and both decay at infinity, then $H=F-G$ has $\nabla\cdot H=0$ and $\nabla\times H=0$. Curl-free on $\mathbb{R}^3$ gives $H=\nabla h$ ([[Curl]], Poincaré lemma). Divergence-free then gives $\nabla^2h=0$. A harmonic function whose gradient vanishes at infinity is constant (Liouville-type argument, via Green's identity from the [[Divergence Theorem]]), so $H=0$.

### Where the formulas come from
The Newtonian potential solves Poisson's equation: $\nabla^2\frac{1}{4\pi\lVert x-x'\rVert}=-\delta^3(x-x')$. Using $\nabla\times(\nabla\times A)=\nabla(\nabla\cdot A)-\nabla^2A$, one checks that $-\nabla\phi+\nabla\times A$ has divergence $\nabla\cdot F$ and curl $\nabla\times F$.

### Applications
- **Electromagnetism**: Maxwell's equations specify $\nabla\cdot E$, $\nabla\times E$, $\nabla\cdot B$, $\nabla\times B$, which fixes $E,B$; this is where the scalar and vector potentials come from.
- **Fluids**: velocity = potential flow part + vortical part.
- **Numerics / graphics**: projecting a velocity field onto its divergence-free part (pressure projection in incompressible flow solvers).

## Examples
$F=(x,y,z)+(-y,x,0)$. The first part is $\nabla\left(\tfrac12r^2\right)$ (curl-free, divergence 3). The second is the rigid rotation $\nabla\times\left(0,0,-\tfrac12(x^2+y^2)\right)$ (divergence-free, curl $(0,0,2)$). These fields do not decay, so the integral formulas don't apply, but the algebraic split is the Helmholtz idea.

## See also
[[Divergence]], [[Curl]], [[Gradient]], [[Divergence Theorem]], [[Stokes' Theorem]]
