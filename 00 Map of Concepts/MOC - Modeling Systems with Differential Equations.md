---
subject: Modeling Systems with Differential Equations
type: MOC
course_code: MA1002B
course_name_es: "Modelación de sistemas con ecuaciones diferenciales"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - differential-equations
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA1002B` in its frontmatter (plus `course_name` and `course_unit`), so this page is the course index. Concept folders holding its notes:

- `01 Mathematical Foundations/Differential Equations/` (10: 3 in `Systems of Linear Equations/`, 4 in `Autonomous Systems and Stability/`, 2 in `Numerical Methods/`, 1 in `Higher-Order Linear Equations/`)
- `01 Mathematical Foundations/Integral Transforms/Laplace Transform/` (1)
- `04 Optimization & Control/Optimal Control/` (2, from the seminar)

Notes it extended or relies on that belong to other courses (so they do not appear in the table below): [[Laplace Transform]] (MA2008B, extended with systems), [[Unit Step and Dirac Delta Functions]], [[Convolution Theorem (Laplace)]], [[Initial and Final Value Theorems]], [[Transfer Function]], [[Frequency Response]] (MA2008B). The first course of the sequence, F1010, is indexed in [[MOC - Modeling with Differential Equations]].

```base
views:
  - type: table
    name: "MA1002B notes"
    filters:
      and:
        - 'note.course_code == "MA1002B"'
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

MA1002B (Tecnológico de Monterrey, 2023, taught in Spanish, textbook Zill & Cullen, with a *reto* on RLC circuits as frequency filters) moves from single equations to systems. Module 1 writes models as [[Linear Systems of ODEs]] $\mathbf x'=A\mathbf x+\mathbf f$, proves the superposition/Wronskian structure, and solves constant-coefficient systems with the [[Eigenvalue Method for Linear Systems]] (diagonalizable, deficient and complex cases); the [[Matrix Exponential]] packages the fundamental matrix, and [[Variation of Parameters]] gives particular solutions. Module 2 solves IVPs and systems with the [[Laplace Transform]], using [[Partial Fraction Decomposition]], the translation theorems and [[Unit Step and Dirac Delta Functions]] for switched inputs.

Module 3 turns qualitative: autonomous systems live in the [[Phase Plane]]; [[Stability of Critical Points]] is defined with $\varepsilon$–$\delta$ style radii; linear systems are classified by the [[Trace-Determinant Plane]], and nonlinear ones locally by [[Linearization]]. Module 4 is numerical ([[Euler's Method]], modified Euler, [[Runge-Kutta Methods]], with a note on boundary value problems). The seminar introduced the [[Calculus of Variations]] and the [[Euler-Lagrange Equation]], and the reto connects the [[RLC Circuit]] to transfer functions and band-pass filtering.

## Concept map

### Módulo 1. Sistemas de ecuaciones diferenciales lineales
- [[Linear Systems of ODEs]]: $\mathbf x'=A(t)\mathbf x+\mathbf f$; superposition; $W=\det[\mathbf x_1\cdots\mathbf x_n]\ne0$; $\mathbf x=\Phi\mathbf c+\mathbf x_p$.
- [[Eigenvalue Method for Linear Systems]]: $\mathbf ke^{\lambda t}$; $(A-\lambda I)\mathbf p=\mathbf k$ for deficient $\lambda$; $(\mathbf b_1\cos\beta t-\mathbf b_2\sin\beta t)e^{\alpha t}$.
- [[Matrix Exponential]]: $e^{At}=Pe^{Dt}P^{-1}$; $\mathbf x=e^{At}\mathbf x_0+\int e^{A(t-s)}\mathbf f\,ds$.
- [[Variation of Parameters]] (F1010 note, systems section): $\mathbf x_p=\Phi\int\Phi^{-1}\mathbf f$; [[Method of Undetermined Coefficients]] for vectors.

### Módulo 2. Transformadas de Laplace
- [[Laplace Transform]] (existing, extended): procedure for IVPs; systems become algebraic in $s$.
- [[Partial Fraction Decomposition]]: cover-up $A=N(a)/D'(a)$; quadratic factors as $B(s-\alpha)+C\beta$.
- [[Unit Step and Dirac Delta Functions]] (existing): second translation theorem $\mathcal L\{f(t-a)\mathcal U(t-a)\}=e^{-as}F(s)$.
- [[Convolution Theorem (Laplace)]], [[Initial and Final Value Theorems]] (existing).

### Módulo 3. Sistemas autónomos y estabilidad
- [[Phase Plane]]: critical points, trajectories, three solution types; polar coordinates.
- [[Stability of Critical Points]]: stable, asymptotically stable, unstable; all $\operatorname{Re}\lambda<0$ ⇔ $\mathbf x\to\mathbf 0$.
- [[Trace-Determinant Plane]]: $\lambda^2-\tau\lambda+\Delta$; saddle $\Delta<0$; stable iff $\Delta>0,\tau<0$.
- [[Linearization]]: Jacobian at the critical point; inconclusive iff some $\operatorname{Re}\lambda=0$.
- [[Lotka-Volterra Predator-Prey Model]] (F1010 note): saddle at the origin, centre inside.

### Módulo 4. Solución numérica de ecuaciones diferenciales
- [[Euler's Method]]: $y_{n+1}=y_n+hf$; modified Euler (Heun); orders 1 and 2.
- [[Runge-Kutta Methods]]: RK4, global error $O(h^4)$.
- [[Boundary Value Problem]] (F1010 note): shooting and finite differences.

### Seminario
- [[Calculus of Variations]]: functionals on $C[a,b]$, $C^1[a,b]$; weak vs strong extrema; first variation.
- [[Euler-Lagrange Equation]]: $F_y-\frac{d}{dx}F_{y'}=0$; Beltrami identity.
- The second seminar talk (topological data analysis) is already covered by the TDA notes ([[MOC - Geometry and Topology for Data Science]]).

### Reto: circuito RLC como filtro
- [[RLC Circuit]]: $Lq''+Rq'+q/C=E$; low/high/band-pass transfer functions; $\omega_0=1/\sqrt{LC}$, bandwidth $R/L$, $Q$.
- [[Transfer Function]], [[Frequency Response]], [[Bode Diagram]] (existing, MA2008B).

## Key dependency chains

```
Eigenvalues & eigenvectors ─► eigenvalue method ─► matrix exponential ─► variation of parameters (systems)
          │                          │
          │                          └► long-run behaviour ─► stability of critical points ─► trace–determinant plane
          │                                                                     └► linearization (Jacobian) ─► predator–prey
Laplace transform ─► partial fractions ─► IVPs and systems in s ─► transfer function ─► RLC filters (frequency response)
ODE as first-order system ─► Euler ─► Heun ─► RK4 ─► shooting for BVPs
Normed spaces ─► functionals ─► first variation ─► Euler–Lagrange ─► (optimal control, Pontryagin)
```

## Exam focus

- Write a model (tanks, circuits, masses) as $\mathbf x'=A\mathbf x+\mathbf f$; check independence with the Wronskian.
- Solve $2\times2$ and $3\times3$ systems in all three eigenvalue cases; find generalized eigenvectors.
- Laplace: transform, solve for $Y(s)$, partial fractions, invert; piecewise forcing with unit steps; systems by Laplace.
- Classify critical points of linear systems from $(\tau,\Delta)$; linearize a nonlinear system at each critical point and decide stability or say it is inconclusive.
- Implement explicit Euler, modified Euler and RK4; estimate the order from errors at several $h$.

## Glossary (ES → EN)

| Español | Note |
|---|---|
| Sistema de ecuaciones diferenciales lineales (SEDL), forma matricial | [[Linear Systems of ODEs]] |
| Vector solución, conjunto fundamental, Wronskiano | [[Linear Systems of ODEs]] |
| Valor propio completo / deficiente | [[Eigenvalue Method for Linear Systems]] |
| Matriz fundamental, matriz de transición | [[Matrix Exponential]] |
| Fracciones parciales | [[Partial Fraction Decomposition]] |
| Función escalón unitario, segundo teorema de traslación | [[Unit Step and Dirac Delta Functions]] |
| Sistema autónomo, plano fase, punto crítico, campo de direcciones | [[Phase Plane]] |
| Punto crítico estable / asintóticamente estable / inestable | [[Stability of Critical Points]] |
| Nodo, espiral, centro, punto silla | [[Trace-Determinant Plane]] |
| Linealización, matriz jacobiana | [[Linearization]] |
| Euler explícito, Euler modificado, Runge-Kutta clásico | [[Euler's Method]], [[Runge-Kutta Methods]] |
| Cálculo variacional, funcional | [[Calculus of Variations]], [[Euler-Lagrange Equation]] |
| Circuito RLC, filtro pasa bajas / altas / banda, frecuencia de corte, ancho de banda | [[RLC Circuit]] |

## Open questions

- [ ] Slide errors handled: "periodic iff eigenvalues have zero real part" holds for $n=2$ only (corrected in [[Stability of Critical Points]]); "no conclusion when $\tau^2=4\Delta$" concerns the node/spiral type, not stability (corrected in [[Linearization]]). The slides also call $A$ the "matriz de transición"; in the notes that name is reserved for $e^{At}$.
- [ ] Not ingested: Mathematica notebook `ma1002b-11-18.nb`, the scanned *Problemas resueltos Sistemas 2do orden Laplace* (no text layer), the WebAssign homeworks, the Multisim lab and the reto rubrics. The calculus-of-variations seminar was read from OCR of handwritten notes; only its definitions and set-up are reflected, the rest is canonical.
- [ ] The second part of the numerics activity quotes $y(20)=0.01167$ for the same ODE as part 1, which does not match the exact solution ($y(20)\approx13.44$); probably a different equation lost in the PDF. Not used.
- [ ] Euler's method is shared with F1010 (predator–prey worksheet) but coded MA1002B.
