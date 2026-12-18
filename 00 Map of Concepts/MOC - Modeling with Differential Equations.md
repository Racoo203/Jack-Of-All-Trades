---
subject: Modeling with Differential Equations
type: MOC
course_code: F1010
course_name_es: "Modelación con ecuaciones diferenciales"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - differential-equations
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: F1010` in its frontmatter (plus `course_name` and `course_unit`), so this page is the course index. Concept folder holding its notes:

- `01 Mathematical Foundations/Differential Equations/` (25: 7 in `First-Order Equations/`, 7 in `Higher-Order Linear Equations/`, 5 in `Series Solutions and Special Functions/`, 5 in `Partial Differential Equations/`, 1 in `Autonomous Systems and Stability/`)

Notes it extended that belong to other courses (so they do not appear in the table below): [[Orthogonal Polynomials]] (MA1036; same Legendre/Hermite/Laguerre projects) and [[Curvilinear Coordinates]] (F1009; scale factors, polar velocity and acceleration). The sequel course MA1002B is indexed in [[MOC - Modeling Systems with Differential Equations]].

```base
views:
  - type: table
    name: "F1010 notes"
    filters:
      and:
        - 'note.course_code == "F1010"'
    groupBy:
      property: note.unit
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative

F1010 (Tecnológico de Monterrey, 2023, taught in Spanish, textbook Zill & Cullen with Boas for the physics parts, organised around a *situación problema* on autonomous cars) is the first differential-equations course. It starts by modelling: an [[Ordinary Differential Equation]] relates a rate of change to the state, and the classic first-order models ([[Exponential and Logistic Growth Models]], [[Newton's Law of Cooling]], [[Mixing Problems]], RL circuits) are solved as [[Separable Differential Equation|separable]] or [[First-Order Linear Differential Equation|linear]] equations. The [[Existence and Uniqueness Theorem (ODE)]] says when an IVP is well posed.

Second-order equations come next. The [[Linear Ordinary Differential Equation]] theory (superposition, Wronskian, $y=y_h+y_p$) organises everything: [[Homogeneous Linear ODE with Constant Coefficients|characteristic roots]] give $y_h$; the [[Method of Undetermined Coefficients]] or [[Variation of Parameters]] give $y_p$; [[Reduction of Order]] and the [[Cauchy-Euler Equation]] handle the first variable-coefficient cases. The [[Mass-Spring System]] (damping, resonance, Tacoma bridge) is the running application.

The second half deals with variable coefficients through series: [[Power Series Solutions of ODEs]] at [[Ordinary and Singular Points|ordinary points]], the [[Frobenius Method]] at regular singular points, and the special functions they produce ([[Bessel Functions]] with the [[Gamma Function]]; Legendre, Hermite and Laguerre in [[Orthogonal Polynomials]]). It ends with PDEs: scale factors in [[Curvilinear Coordinates]], then [[Separation of Variables (PDE)]] for the [[Wave Equation]], [[Heat Equation]] and [[Laplace's Equation]], where each spatial ODE becomes a [[Boundary Value Problem]] whose eigenfunctions build a [[Fourier Series]].

## Concept map

### 1. Ecuaciones diferenciales ordinarias de primer orden
- [[Ordinary Differential Equation]]: order, linearity, general vs particular solution, IVP; $n$-th order ⇒ first-order system.
- [[Existence and Uniqueness Theorem (ODE)]]: $f$, $f_y$ continuous ⇒ unique local solution; linear ⇒ global.
- [[Separable Differential Equation]]: $\int dy/h(y)=\int g(x)dx$; don't lose $h(y^*)=0$.
- [[First-Order Linear Differential Equation]]: $\mu=e^{\int P}$, $y=e^{-\int P}\left[\int Qe^{\int P}+C\right]$.
- Models: [[Exponential and Logistic Growth Models]] ($P'=kP$; $P'=rP(1-P/N)$), [[Newton's Law of Cooling]] ($T=T_a+(T_0-T_a)e^{-kt}$), [[Mixing Problems]] ($A'=r_{in}c_{in}-r_{out}A/V$), [[Lotka-Volterra Predator-Prey Model]] (solved with Euler; centre at $(c/d,a/b)$).

### 2. Ecuaciones diferenciales ordinarias de segundo orden
- [[Linear Ordinary Differential Equation]]: superposition, Wronskian, fundamental set, $y=y_h+y_p$.
- [[Reduction of Order]]: $z=y'$ when $y$ or $x$ is missing; $y_2=y_1\int e^{-\int P}/y_1^2$.
- [[Homogeneous Linear ODE with Constant Coefficients]]: $m^2+am+b=0$; three cases.
- [[Method of Undetermined Coefficients]]: trial table; multiply by $x^r$ on overlap.
- [[Variation of Parameters]]: $u_1'=-y_2R/W$, $u_2'=y_1R/W$.
- [[Cauchy-Euler Equation]]: $x=e^t$; $m^2+(a-1)m+b=0$; $x^m$, $x^m\ln x$, $x^p\cos(q\ln x)$.
- [[Mass-Spring System]]: $mx''+cx'+kx=G$; over/critical/under-damping; resonance $\frac{F_0}{2m\omega_0}t\sin\omega_0t$.

### 3. Método de series de potencias
- [[Ordinary and Singular Points]]: $(x-x_0)P$, $(x-x_0)^2Q$ analytic ⇒ regular; $x=1/z$ for infinity.
- [[Power Series Solutions of ODEs]]: shift indices, recurrence; radius ≥ distance to nearest singularity.
- [[Frobenius Method]]: $y=x^r\sum c_nx^n$; indicial $r(r-1)+p_0r+q_0=0$; three cases for $r_1-r_2$.

### 4. Funciones especiales
- [[Bessel Functions]]: $J_\nu=\sum\frac{(-1)^n}{n!\Gamma(1+\nu+n)}(x/2)^{2n+\nu}$; $Y_\nu$ for integer order.
- [[Gamma Function]]: $\Gamma(x+1)=x\Gamma(x)$, $\Gamma(n)=(n-1)!$, $\Gamma(\tfrac12)=\sqrt\pi$.
- [[Orthogonal Polynomials]] (existing, MA1036): Legendre, Hermite, Laguerre from Rodrigues' formulas; their ODEs.

### 5. Factores de escala
- [[Curvilinear Coordinates]] (existing, F1009, extended): $h_i=\lVert\partial_{q_i}\mathbf r\rVert$; $\nabla$, $\nabla\cdot$, $\nabla^2$, $\nabla\times$ in orthogonal coordinates; polar velocity and acceleration.

### 6. Ecuaciones diferenciales parciales
- [[Separation of Variables (PDE)]]: $u=XT$; common constant; Helmholtz in cylindrical coordinates ⇒ Bessel.
- [[Boundary Value Problem]]: $X''+\lambda X=0$, $X(0)=X(L)=0$ ⇒ $\lambda_n=(n\pi/L)^2$, $\sin\frac{n\pi x}{L}$.
- [[Wave Equation]]: $u_{tt}=a^2u_{xx}$; $u=\sum(A_n\cos+B_n\sin)\frac{n\pi at}{L}\sin\frac{n\pi x}{L}$.
- [[Heat Equation]]: $u_t=ku_{xx}$; $u=\sum A_ne^{-k(n\pi/L)^2t}\sin\frac{n\pi x}{L}$.
- [[Laplace's Equation]]: $\nabla^2u=0$; rectangle ($\sinh$), disc ($r^n$).

## Key dependency chains

```
ODE ─► Separable ─► growth / cooling / logistic          ODE ─► first-order system ─► Euler's Method
   └─► First-order linear ─► mixing, RL circuit
Linear ODE theory (Wronskian, y_h + y_p)
   ├─► constant coefficients ─► undetermined coefficients ─► mass–spring, resonance
   ├─► variation of parameters
   └─► reduction of order ─► repeated roots (x e^{mx}), Cauchy–Euler (x^m ln x)
Cauchy–Euler ─► regular singular points ─► Frobenius ─► Bessel (+ Gamma)
Ordinary points ─► power series ─► Hermite / Legendre (truncating series) ─► Orthogonal Polynomials
Curvilinear coordinates (scale factors) ─► Laplacian ─► separation of variables
   ─► boundary value problem (eigenvalues) ─► Fourier series ─► wave / heat / Laplace equations
```

## Exam focus

- Classify an ODE (order, linear, separable) and pick the method; solve IVPs to the end.
- Modelling word problems: cooling (two measurements give $k$), growth/doubling, logistic epidemic, mixing tanks, RL circuits.
- Second order: characteristic roots in all three cases; undetermined coefficients with the overlap rule; variation of parameters with $\tan x$, $\sec x$, $e^x/x$-type forcing; Cauchy–Euler with initial conditions.
- Series: classify singular points (including $x=\infty$), find the recurrence, write the first six terms, radius of convergence; Frobenius with the indicial equation; Bessel's equation and its general solution.
- PDE: separate variables, solve the BVP for the eigenvalues, build the series and match the initial condition with sine coefficients.

## Glossary (ES → EN)

| Español | Note |
|---|---|
| Ecuación diferencial ordinaria (EDO) | [[Ordinary Differential Equation]] |
| Separación de variables (VS) | [[Separable Differential Equation]] / [[Separation of Variables (PDE)]] |
| Ecuación diferencial lineal (EDL), factor integrante | [[First-Order Linear Differential Equation]] |
| Ley de enfriamiento de Newton | [[Newton's Law of Cooling]] |
| Crecimiento y decrecimiento, modelo logístico | [[Exponential and Logistic Growth Models]] |
| Mezclas, salmuera | [[Mixing Problems]] |
| Sistema fundamental de soluciones, Wronskiano | [[Linear Ordinary Differential Equation]] |
| Reducción de orden | [[Reduction of Order]] |
| Polinomio auxiliar, coeficientes constantes (EDCC) | [[Homogeneous Linear ODE with Constant Coefficients]] |
| Coeficientes indeterminados | [[Method of Undetermined Coefficients]] |
| Variación de parámetros | [[Variation of Parameters]] |
| Ecuación de Cauchy-Euler | [[Cauchy-Euler Equation]] |
| Sistema masa-resorte, amortiguamiento, resonancia | [[Mass-Spring System]] |
| Serie de potencias, punto ordinario | [[Power Series Solutions of ODEs]] |
| Punto singular regular / irregular (esencial) | [[Ordinary and Singular Points]] |
| Serie de potencias generalizada, ecuación indicial | [[Frobenius Method]] |
| Funciones de Bessel, función Gamma | [[Bessel Functions]], [[Gamma Function]] |
| Polinomios ortogonales (Legendre, Hermite, Laguerre) | [[Orthogonal Polynomials]] |
| Factores de escala, coordenadas curvilíneas | [[Curvilinear Coordinates]] |
| Ecuación de onda / de calor / de Laplace | [[Wave Equation]], [[Heat Equation]], [[Laplace's Equation]] |
| Condiciones de frontera | [[Boundary Value Problem]] |
| Modelo presa-depredador | [[Lotka-Volterra Predator-Prey Model]] |

## Open questions

- [ ] Not ingested: the Canva and Drive links in `_Links/`, the population spreadsheet `A1_Modelando_la_Poblacion_bis2.xlsx`, the *AutoPilot Software* and skyscraper (*Rascacielos*) problem briefs, and the 9.5 MB scanned `f1010_FuncionBesselLegendre-3.pdf` and `SeriesdePotenciasPtsSingulares.pdf` (no text layer; only the smaller handwritten Bessel and series notes were OCR'd).
- [ ] Two statements in the series notes were corrected (regular singular point needs both products finite; "no faster than $1/z$, $1/z^2$" at infinity means regular singular, not ordinary); see [[Ordinary and Singular Points]].
- [ ] The undetermined-coefficients table checked the pure sine/cosine row against $p\pm qi$; corrected to $\pm qi$ in [[Method of Undetermined Coefficients]].
- [ ] Hermite conventions differ: the F1010 homework uses $y''-2xy'+2\alpha y=0$ (physicists'), the Rodrigues project uses the probabilists' $e^{-x^2/2}$ version. Both are noted in [[Orthogonal Polynomials]].
- [ ] Euler's method for the predator–prey worksheet is indexed under MA1002B ([[Euler's Method]]), where the numerical module lives.
