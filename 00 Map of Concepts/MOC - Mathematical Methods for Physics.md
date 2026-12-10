---
subject: Mathematical Methods for Physics
type: MOC
course_code: F1009
course_name_es: "Análisis de métodos matemáticos para la física"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - vector-calculus
  - complex-analysis
  - integral-transforms
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: F1009` in its frontmatter (plus `course_name`, and `course_unit` where the course had chapters), so this page is the course index. Concept folders holding its notes:

- `01 Mathematical Foundations/Complex Analysis/` (9)
- `01 Mathematical Foundations/Integral Transforms/` (3)
- `01 Mathematical Foundations/Linear Algebra/` (1)
- `01 Mathematical Foundations/Vector Calculus/` (11)

```base
views:
  - type: table
    name: "F1009 notes"
    filters:
      and:
        - 'note.course_code == "F1009"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

F1009 (Tecnológico de Monterrey, Aug–Dec 2023) collects the mathematical tools of classical mechanics, fluids, electromagnetism and quantum mechanics in three blocks. Like every course in this vault, its notes are filed by concept under `01 Mathematical Foundations/Vector Calculus`, `Complex Analysis` and `Integral Transforms`, and this page is the course's index into them (every note carries `course_code: F1009`).

**Block 1: vector analysis.** Fields are scalar or vector functions of position. The [[Cross Product]] (with the Levi-Civita symbol) and the three differential operators ([[Gradient]], [[Divergence]], [[Curl]]) describe them locally. A [[Line Integral]] measures work or circulation along a curve, and a [[Surface Integral]] measures flux through a surface. The three integral theorems all say "integral of a derivative over a region = integral over its boundary": [[Green's Theorem]] (plane), [[Stokes' Theorem]] (surfaces) and the [[Divergence Theorem]] (solids). The [[Helmholtz Decomposition]] says that a field's divergence and curl, together with its boundary behaviour, determine the field. Homework 2 rebuilt the operators in [[Curvilinear Coordinates]] (cylindrical, spherical) from the Jacobian and scale factors.

**Block 2: complex variable.** [[Complex Numbers]] in polar form make powers and roots easy, and the [[Complex Exponential and Logarithm]] extend $e^x$ and $\ln x$ to $\mathbb{C}$ at the price of multivaluedness (branches). A [[Holomorphic Function]] (Cauchy–Riemann equations) is extremely rigid: [[Cauchy's Integral Theorem]] makes closed-contour integrals vanish, and [[Cauchy's Integral Formula]] recovers values and all derivatives from boundary data. Near singularities a function has a [[Laurent Series]], whose $1/(z-z_0)$ coefficient is the residue, and the [[Residue Theorem]] turns contour integrals into sums of residues. The [[Argument Principle]] counts zeros minus poles, which underlies the Nyquist criterion. [[Conformal Mapping]] (angle-preserving holomorphic maps) was the problem situation: replicating least-squares conformal brain mapping.

**Block 3: integral transforms.** In the space of square-integrable functions (a [[Normed Vector Space]] with an inner product), [[Fourier Series]] are orthogonal projections onto trigonometric polynomials. Letting the period grow gives the [[Fourier Transform]], and sampling gives the [[Discrete Fourier Transform]]. The [[Laplace Transform]] (taught in MA2008B, now filed under `Integral Transforms/Laplace Transform`) turns linear ODE initial-value problems into algebra, and the [[Unit Step and Dirac Delta Functions|Dirac delta]] models impulses.

## Concept map

### Vector Calculus (Bloque 1: Análisis vectorial)
- [[Cross Product]] — $u\times v=\varepsilon_{ijk}u_jv_k\,e_i$; $\lVert u\times v\rVert=\lVert u\rVert\lVert v\rVert\sin\theta$; triple product; Jacobi identity
- [[Gradient]] — $\nabla f$; directional derivative $D_uf=\nabla f\cdot u$; $f$ decreases along flow lines of $-\nabla f$
- [[Divergence]] — $\nabla\cdot F$, outflow per unit volume
- [[Curl]] — $\nabla\times F$, circulation per unit area; $\nabla\times\nabla f=0$, $\nabla\cdot(\nabla\times F)=0$
- [[Line Integral]] — $\int_cF\cdot ds=\int_a^bF(c(t))\cdot c'(t)\,dt$; path independence for gradient fields
- [[Surface Integral]] — $\iint_SF\cdot dS=\iint_DF(\Phi)\cdot(T_u\times T_v)\,du\,dv$
- [[Green's Theorem]] — $\oint_{\partial D}P\,dx+Q\,dy=\iint_D(Q_x-P_y)\,dA$
- [[Stokes' Theorem]] — $\iint_S(\nabla\times F)\cdot dS=\oint_{\partial S}F\cdot ds$
- [[Divergence Theorem]] — $\iint_{\partial W}F\cdot dS=\iiint_W\nabla\cdot F\,dV$
- [[Helmholtz Decomposition]] — $F=-\nabla\phi+\nabla\times A$
- [[Curvilinear Coordinates]] — Jacobian, scale factors $h_i$, grad/div/curl/Laplacian in cylindrical and spherical coordinates

### Complex Analysis (Bloque 2: Variable compleja)
- [[Complex Numbers]] — $z=re^{i\theta}$; De Moivre; $n$-th roots $r^{1/n}e^{i(\theta+2\pi k)/n}$
- [[Complex Exponential and Logarithm]] — $e^{x+iy}=e^x(\cos y+i\sin y)$; $\log z=\ln r+i(\theta+2\pi n)$; $z^w=e^{w\log z}$
- [[Holomorphic Function]] — complex differentiable; Cauchy–Riemann $u_x=v_y$, $u_y=-v_x$
- [[Cauchy's Integral Theorem]] — $\oint_Cf\,dz=0$ for $f$ holomorphic inside $C$
- [[Cauchy's Integral Formula]] — $f^{(n)}(z_0)=\frac{n!}{2\pi i}\oint\frac{f(z)}{(z-z_0)^{n+1}}dz$
- [[Laurent Series]] — $\sum_{n=-\infty}^{\infty}a_n(z-z_0)^n$; removable, pole, essential singularities
- [[Residue Theorem]] — $\oint_Cf\,dz=2\pi i\sum\operatorname{Res}$; real integrals by contours
- [[Argument Principle]] — $\frac{1}{2\pi i}\oint f'/f\,dz=Z-P$
- [[Conformal Mapping]] — holomorphic with $f'\neq0$ preserves angles; Möbius maps

### Integral Transforms (Bloque 3: Transformadas integrales)
- [[Normed Vector Space]] — norms, $\ell^2$, $L^2$ (homework T4)
- [[Fourier Series]] — best $L^2$ approximation by trigonometric polynomials; Parseval; Dirichlet convergence
- [[Fourier Transform]] — $\hat f(\alpha)=\int f(t)e^{-2\pi i\alpha t}dt$; convolution theorem; Plancherel
- [[Discrete Fourier Transform]] — $X_k=\sum x_n\omega_N^{-kn}$; Fourier matrix; FFT
- [[Laplace Transform]] — filed in 04; F1009 added the derivative-of-the-transform rule
- [[Unit Step and Dirac Delta Functions]] — filed in 04

## Key dependency chains

```
Gradient ─┬─► Line Integral ─► (path independence, potential)
Divergence│        │
Curl ─────┤        ▼
          └─► Green ──► Stokes ──► Divergence Theorem ──► Helmholtz Decomposition
Jacobian ─► Curvilinear Coordinates (grad/div/curl in r,θ,φ)

Complex Numbers ─► Exp & Log (branches) ─► Holomorphic (Cauchy-Riemann)
     Green's Theorem ──────────────────────────┘ │
                                                 ▼
             Cauchy's Integral Theorem ─► Cauchy's Integral Formula ─► Taylor/Laurent Series
                                                                           │
                         Argument Principle ◄── Residue Theorem ◄──────────┘
Holomorphic + f' ≠ 0 ─► Conformal Mapping

Inner product (Linear Algebra) ─► Normed Vector Space (L²) ─► Fourier Series ─► Fourier Transform ─► DFT/FFT
                                                                    └─► Laplace Transform (one-sided, damped)
```

## Exam focus

From the formula sheets, homeworks and the integrating exam:
- Parametrizing curves/surfaces and computing line and flux integrals; checking a field is conservative.
- Choosing which integral theorem converts a hard integral into an easy one.
- Deriving div/grad in cylindrical and spherical coordinates from the Jacobian (homework 2).
- Complex arithmetic: $n$-th roots, solving $e^z=w$, complex powers like $(-1)^{2i}$, $\sin i$.
- Proving holomorphy of a composite of a branch (e.g. a branch of $\sqrt z$) and computing its derivative.
- Contour integrals by Cauchy's theorem (holomorphic in the region), Cauchy's formula (one pole), residues (several poles, higher order).
- Fourier coefficients of piecewise functions; Fourier transforms of a box, $e^{-\lvert t\rvert}$, a Gaussian; Laplace transforms by linearity/shift/derivative rules; IVPs by Laplace.

## Glossary (ES → EN)

| Español (en clase) | Note |
|---|---|
| Producto vectorial / cruz | [[Cross Product]] |
| Gradiente, derivada direccional | [[Gradient]] |
| Divergencia | [[Divergence]] |
| Rotacional | [[Curl]] |
| Integral de línea | [[Line Integral]] |
| Integral de superficie, flujo | [[Surface Integral]] |
| Teorema de Gauss / de la divergencia | [[Divergence Theorem]] |
| Coordenadas curvilíneas, factores de escala | [[Curvilinear Coordinates]] |
| Variable compleja, números complejos | [[Complex Numbers]] |
| Función holomorfa / analítica | [[Holomorphic Function]] |
| Serie de Laurent, singularidad | [[Laurent Series]] |
| Residuos | [[Residue Theorem]] |
| Transformación conforme | [[Conformal Mapping]] |
| Espacio vectorial normado | [[Normed Vector Space]] |
| Series de Fourier | [[Fourier Series]] |
| Transformada de Fourier (discreta) | [[Fourier Transform]], [[Discrete Fourier Transform]] |
| Transformada de Laplace | [[Laplace Transform]] |

## Open questions

- [ ] Sources: no lecture notes for blocks 1–2 in the download (the course pointed to Marsden & Tromba, *Vector Calculus* 3e, and MIT OCW 18.04 for complex variables). Theory is canonical in the course's notation; check against your own notes if you kept them.
- [ ] The situation-problem paper (least-squares conformal brain mapping) is only a link; [[Conformal Mapping]] covers the idea, not the paper's algorithm.
- [ ] Not ingested in detail: the Marsden exercise list (T3), the DFT sample data in T5.
- [x] Layout: these notes were the first filed in concept folders. Raúl kept the layout vault-wide (2026-12-10); every other course was migrated the same day.
- [ ] [[Distribution (Generalized Function)]] (red link from the delta note) not created; the delta is treated informally here.
