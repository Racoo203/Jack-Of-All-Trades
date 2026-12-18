---
subject: Intermediate Mathematical Modeling
type: MOC
course_code: MA1029
course_name_es: "Modelación matemática intermedia"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - multivariable-calculus
---
## Where the notes live

The vault is filed by concept, not by course. Every note from this course carries `course_code: MA1029` in its frontmatter (plus `course_name`, and `course_unit` where the Canvas week is known), so this page is the course index. Concept folders holding its notes:

- `01 Mathematical Foundations/Multivariable Calculus/` (17: 2 in `Parametric and Polar Curves/`, 2 in `Geometry of Space/`, 2 in `Functions of Several Variables/`, 6 in `Partial Derivatives/`, 5 in `Multiple Integrals/`)
- `01 Mathematical Foundations/Vector Calculus/Differential Operators/` (1: [[Dot Product]])

Prerequisites written in the same batch, without a course code because no course of the degree taught them as such, in `01 Mathematical Foundations/Real Analysis/`: [[Extreme Value Theorem]] (`Continuity/`), [[Rolle's Theorem]], [[Mean Value Theorem]], [[Taylor's Theorem]] (`Differentiation/`), [[Improper Integral]] (`Integration/`).

Notes from other courses that this one relies on: [[Cross Product]], [[Gradient]], [[Curvilinear Coordinates]], [[Line Integral]] (F1009); [[Optimality Conditions (Unconstrained)]] (MA2008B, extended with the two-variable test), [[Lagrange Multipliers]], [[Definiteness of Quadratic Forms]] (MA2008B); [[Spectral Theorem]] (MA1036). The differential-equations half of the course description is covered by [[MOC - Modeling with Differential Equations]].

```base
views:
  - type: table
    name: "MA1029 notes"
    filters:
      and:
        - 'note.course_code == "MA1029"'
    groupBy:
      property: note.unit
      direction: ASC
    order:
      - file.name
      - note.course
      - note.status
      - note.course_unit
```

## Concept narrative

MA1029 (Tecnológico de Monterrey, a five-week block taught in Spanish with WebAssign homework and Wolfram Mathematica activities) presents calculus as a modeling tool and moves it from one variable to several. Week 1 describes curves without a function of $x$: [[Parametric Curve|parametric curves]] and [[Polar Curve|polar curves]], with their slopes, areas and lengths, and the vector toolkit for space: [[Dot Product]], [[Cross Product]], [[Lines and Planes in Space]], and the polar, cylindrical and spherical systems of [[Curvilinear Coordinates]].

Week 2 introduces the [[Function of Several Variables]], read through its graph and level curves. The [[Quadric Surface|quadric surfaces]] are the catalogue of graphs and level surfaces of quadratic functions, and [[Limit and Continuity (Multivariable)|limits and continuity]] show the new difficulty of approaching a point from infinitely many directions.

The remaining weeks (sources not downloaded; coverage confirmed by Raúl) build differential calculus: the [[Partial Derivative]], [[Schwarz's Theorem]] on mixed partials, differentiability via the [[Tangent Plane and Linear Approximation]], the [[Chain Rule (Multivariable)]], the [[Directional Derivative]] and [[Gradient]]. They then optimize with the [[Hessian Matrix]], the [[Extreme Value Theorem]] and [[Lagrange Multipliers]]. Integral calculus follows: the [[Double Integral]] via [[Fubini's Theorem]], [[Double Integrals in Polar Coordinates]], the [[Triple Integral]] in cylindrical and spherical form, and [[Center of Mass and Moments]] as the physical application.

## Concept map

### Semana 1. Ecuaciones paramétricas y coordenadas polares
- [[Parametric Curve]]: $\frac{dy}{dx}=\frac{g'(t)}{f'(t)}$; $L=\int\lVert\mathbf r'(t)\rVert\,dt$.
- [[Polar Curve]]: $x=r\cos\theta$, $y=r\sin\theta$; $A=\tfrac12\int f(\theta)^2d\theta$; $L=\int\sqrt{f^2+f'^2}\,d\theta$; symmetry tests are sufficient only.
- [[Curvilinear Coordinates]] (F1009): cylindrical and spherical conversions, Jacobians.
- [[Dot Product]]: $\mathbf u\cdot\mathbf v=\lVert\mathbf u\rVert\lVert\mathbf v\rVert\cos\theta$; $\operatorname{proj}_{\mathbf v}\mathbf u=\frac{\mathbf u\cdot\mathbf v}{\lVert\mathbf v\rVert^2}\mathbf v$.
- [[Cross Product]] (F1009): $\lVert\mathbf u\times\mathbf v\rVert=\lVert\mathbf u\rVert\lVert\mathbf v\rVert\sin\theta$, normal to both.
- [[Lines and Planes in Space]]: $\mathbf r_0+t\mathbf v$; $\mathbf n\cdot(\mathbf r-\mathbf r_0)=0$; $D=\frac{\lvert ax_1+by_1+cz_1-d\rvert}{\lVert\mathbf n\rVert}$.

### Semana 2. Funciones de varias variables
- [[Function of Several Variables]]: domain, graph, level curves and surfaces.
- [[Quadric Surface]]: six standard forms, traces; reduction by completing squares or by the [[Spectral Theorem]].
- [[Limit and Continuity (Multivariable)]]: two-path test, squeeze, the polar-substitution trap ($\frac{x^2y}{x^4+y^2}$).

### Cálculo diferencial multivariable
- [[Partial Derivative]]: slope of a trace; partials can exist without continuity.
- [[Schwarz's Theorem]]: $f_{xy}=f_{yx}$ when continuous; fails for $\frac{xy(x^2-y^2)}{x^2+y^2}$.
- [[Tangent Plane and Linear Approximation]]: $z-z_0=f_x\Delta x+f_y\Delta y$; $dz$ for error propagation; continuous partials ⇒ differentiable.
- [[Chain Rule (Multivariable)]]: $\frac{dz}{dt}=\nabla f\cdot\mathbf r'$; implicit $\frac{dy}{dx}=-F_x/F_y$.
- [[Directional Derivative]]: $D_{\mathbf u}f=\nabla f\cdot\mathbf u$, maximal along $\nabla f$.
- [[Gradient]] (F1009): normal to level sets.
- [[Hessian Matrix]] and [[Optimality Conditions (Unconstrained)]]: $D=f_{xx}f_{yy}-f_{xy}^2$ test.
- [[Extreme Value Theorem]]: closed bounded region ⇒ absolute extrema; compare interior critical points with the boundary.
- [[Lagrange Multipliers]] (MA2008B): $\nabla f=\lambda\nabla g$.

### Cálculo integral multivariable
- [[Double Integral]]: Riemann sums; type I/II regions; reversing the order.
- [[Fubini's Theorem]]: iterated integrals agree for continuous $f$; fails for $\frac{x^2-y^2}{(x^2+y^2)^2}$.
- [[Double Integrals in Polar Coordinates]]: $dA=r\,dr\,d\theta$; Gaussian integral $\sqrt\pi$.
- [[Triple Integral]]: $dV=r\,dz\,dr\,d\theta=\rho^2\sin\phi\,d\rho\,d\theta\,d\phi$.
- [[Center of Mass and Moments]]: $\bar x=M_y/m$, $\bar y=M_x/m$; $I_x$, $I_y$.

### Prerequisites (Real Analysis, no course code)
- [[Rolle's Theorem]], [[Mean Value Theorem]], [[Taylor's Theorem]], [[Extreme Value Theorem]], [[Improper Integral]].

## Key dependency chains

```
Dot Product ──> Lines and Planes ──> Tangent Plane
Cross Product ─┘
Parametric Curve ──> Polar Curve ──> Double Integrals in Polar Coordinates
Function of Several Variables ──> Limit and Continuity ──> Partial Derivative
Partial Derivative ──> Schwarz's Theorem ──> Hessian Matrix (symmetric)
Partial Derivative + continuity ──> Tangent Plane / Differentiability ──> Chain Rule
Chain Rule ──> Directional Derivative = ∇f·u ──> Gradient (steepest ascent, normal to level sets)
Mean Value Theorem ──> Taylor's Theorem ──> Hessian test ──> Optimality Conditions
Extreme Value Theorem ──> absolute extrema on closed bounded regions ──> Lagrange Multipliers on the boundary
Double Integral ──> Fubini ──> iterated integrals ──> Polar / Triple (cylindrical, spherical) ──> Center of Mass
Curvilinear Coordinates (Jacobian) ──> dA = r dr dθ, dV = ρ² sin φ dρ dθ dφ
```

## Exam focus

The two argumentative exams (E1 and E2) were graded on explaining how a system works and on evaluating the variables of a problem. So the questions are modeling questions: set up a function, its domain and level curves, interpret partial derivatives and differentials as rates and errors, and set up an integral for an area, a volume or a mass. Typical computations:
- convert between rectangular, polar, cylindrical and spherical coordinates, and sketch polar curves using the symmetry tests;
- find a tangent line to a parametric or polar curve, and the area and length of a polar region;
- build the equation of a plane or a line, and compute distances;
- identify a quadric from its equation and its traces;
- show that a limit does not exist with two paths;
- classify critical points with the $D$ test, and find absolute extrema on a closed region;
- reverse the order of integration, and switch to polar, cylindrical or spherical coordinates.

## Glossary (ES → EN)

| Español | Note |
|---|---|
| Ecuaciones paramétricas, parámetro, eliminar el parámetro | [[Parametric Curve]] |
| Coordenadas polares, polo, eje polar, simetría, rosa, cardioide | [[Polar Curve]] |
| Coordenadas cilíndricas y esféricas | [[Curvilinear Coordinates]], [[Triple Integral]] |
| Producto punto (escalar), proyección | [[Dot Product]] |
| Producto cruz (vectorial) | [[Cross Product]] |
| Ecuación de la recta, ecuación del plano, vector normal | [[Lines and Planes in Space]] |
| Cuádricas, trazas, elipsoide, cono, paraboloide, hiperboloide de una / dos hojas | [[Quadric Surface]] |
| Funciones de varias variables, dominio, curvas de nivel | [[Function of Several Variables]] |
| Límites y continuidad, trayectorias | [[Limit and Continuity (Multivariable)]] |
| Derivada parcial, derivadas cruzadas | [[Partial Derivative]], [[Schwarz's Theorem]] |
| Plano tangente, aproximación lineal, diferencial total | [[Tangent Plane and Linear Approximation]] |
| Regla de la cadena, derivación implícita | [[Chain Rule (Multivariable)]] |
| Derivada direccional, gradiente | [[Directional Derivative]], [[Gradient]] |
| Matriz hessiana, punto silla, criterio de la segunda derivada | [[Hessian Matrix]], [[Optimality Conditions (Unconstrained)]] |
| Máximos y mínimos absolutos, región cerrada y acotada | [[Extreme Value Theorem]] |
| Integral doble, integrales iteradas, cambiar el orden | [[Double Integral]], [[Fubini's Theorem]] |
| Integral doble en coordenadas polares | [[Double Integrals in Polar Coordinates]] |
| Integral triple | [[Triple Integral]] |
| Centro de masa, momentos, momento de inercia | [[Center of Mass and Moments]] |

## Open questions

- [x] **Sources cover weeks 1–2 only.** The Canvas download has modules 03 (Semana 1) and 04 (Semana 2), the evaluation week and the welcome page; the module numbers skip 05 and 07, so weeks 3–4 were missing or empty when downloaded. The differential and integral calculus units here are inferred from the course description ("Ecuaciones Diferenciales y Cálculo Multivariado") and are canonical; check them against your own memory or notes of the course. Their notes have no `course_unit`, and are canonical. Raúl confirmed on 2026-12-18 that MA1029 taught both units, so the coverage markers were removed and the notes are `drafted`.
- [ ] The welcome page lists differential equations as course content. No MA1029 material on them survived, so no DE notes are coded MA1029; the F1010 notes cover the topic.
- [ ] Correction: the quadric table said the two-sheet hyperboloid has elliptical horizontal traces for "z > c ó z < c"; it is $z>c$ or $z<-c$ (fixed in [[Quadric Surface]]).
- [ ] Not ingested: WebAssign homework (Tareas 1–3 and the diagnostic exam live on WebAssign, not Canvas), the Mathematica access activity (licensing only), and the rubric-only exam pages. Actividad 2 (Mathematica) and Actividad 2 (Cuádricas) pages were empty apart from the quadric table image.
- [ ] Lagrange multipliers are assumed to be in the course; the existing MA2008B note serves it, so no MA1029 note was written.
