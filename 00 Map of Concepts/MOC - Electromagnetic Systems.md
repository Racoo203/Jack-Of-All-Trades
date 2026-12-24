---
subject: Electromagnetic Systems
type: MOC
course_code: F1020B
course_name_es: "Sistemas electromagnéticos"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - physics
  - electromagnetic-systems
---
> [!note] One-page overview
> A foundations course in magnetism and induction, the sequel of [[MOC - Electrical Systems]]. The physics is summarised here and has no notes of its own. The links go to the mathematics that is already in the vault.

## Concept narrative

Currents create magnetic fields, and magnetic fields that change create electric ones. With both statements in place, the four Maxwell equations describe every electric and magnetic field, and circuits with inductors become second-order differential equations.

| Maxwell equation | Integral form | Differential form |
|---|---|---|
| Gauss | $\oiint\vec E\cdot d\vec A=Q_{\text{enc}}/\epsilon_0$ | $\nabla\cdot\vec E=\rho/\epsilon_0$ |
| Gauss for magnetism | $\oiint\vec B\cdot d\vec A=0$ | $\nabla\cdot\vec B=0$ |
| Faraday | $\oint\vec E\cdot d\vec l=-\dfrac{d\Phi_B}{dt}$ | $\nabla\times\vec E=-\dfrac{\partial\vec B}{\partial t}$ |
| Ampère-Maxwell | $\oint\vec B\cdot d\vec l=\mu_0I_{\text{enc}}+\mu_0\epsilon_0\dfrac{d\Phi_E}{dt}$ | $\nabla\times\vec B=\mu_0\vec J+\mu_0\epsilon_0\dfrac{\partial\vec E}{\partial t}$ |

The [[Divergence Theorem]] turns the first two integral forms into the differential ones, and [[Stokes' Theorem]] the last two.

## Concept map

### Module 1: Second-order differential equations
- [[Homogeneous Linear ODE with Constant Coefficients]]: the roots of the characteristic equation decide the form (real and distinct, repeated, complex)
- [[Method of Undetermined Coefficients]]: propose $y_p$ with the shape of $g(x)$, times $x$ if it repeats part of $y_c$. Then $y=y_c+y_p$
- [[RLC Circuit]]: $Lq''+Rq'+q/C=\mathcal E(t)$, the same equation as the [[Mass-Spring System]]. RL and RC circuits are of first order

### Module 2: Magnetism
- **Force**: $\vec F=q\vec v\times\vec B$ ([[Cross Product]]). It is perpendicular to $\vec v$, so it does no work and only turns the charge, in a circle of radius $r=\dfrac{mv}{\lvert q\rvert B}$. On a wire, $\vec F=I\vec L\times\vec B$
- **Biot-Savart**: $d\vec B=\dfrac{\mu_0}{4\pi}\dfrac{I\,d\vec l\times\hat r}{r^2}$, $\mu_0=4\pi\times10^{-7}$ T·m/A. At the centre of an arc of angle $\theta$: $B=\dfrac{\mu_0I\theta}{4\pi R}$. A straight piece that points at the centre adds nothing
- **Ampère**: $\oint\vec B\cdot d\vec l=\mu_0I_{\text{enc}}$ for steady currents. Like Gauss, it gives $B$ only with symmetry. Long wire: $B=\dfrac{\mu_0I}{2\pi r}$. If the density varies, $I_{\text{enc}}=\int_0^rj(s)\,2\pi s\,ds$
- **Faraday**: $\mathcal E=-\dfrac{d\Phi_B}{dt}$. **Lenz** is the minus sign: the induced current opposes the *change* of flux, not the field. If the flux falls, the induced field points the same way as the original
- **Inductance**: $L=N\Phi_B/I$, $\mathcal E=-L\dfrac{dI}{dt}$, energy $\frac12LI^2$

### Module 3: Maxwell's equations
- [[Divergence]] measures sources and [[Curl]] measures circulation. $\nabla\cdot\vec B=0$ says that there are no magnetic charges
- In vacuum, taking the curl of Faraday's equation gives $\nabla^2\vec E=\mu_0\epsilon_0\,\partial_t^2\vec E$: a [[Wave Equation]] with speed $c=1/\sqrt{\mu_0\epsilon_0}\approx3\times10^8$ m/s

### Module 4: Computation
- [[Euler's Method]] and [[Runge-Kutta Methods]] (Heun, midpoint, Ralston, third and fourth order)
- Curve fitting: [[Simple Linear Regression and Least Squares]], polynomials as [[Multiple Linear Regression]] in $1,x,x^2,\dots$, with $r^2$ and standard error. A fit does not have to pass through the points, and [[Polynomial Interpolation]] does

### Challenge: wireless phone charger
- Two coils: an alternating current in the first makes a flux that changes, and Faraday gives an emf in the second, $\mathcal E_2=-M\dfrac{dI_1}{dt}$, with $M$ the mutual inductance. A direct current would transfer nothing

## Key dependency chains

```text
current -> Biot-Savart -> Ampere (symmetry) -> magnetic flux -> Faraday and Lenz -> inductance
inductance -> RLC circuit -> second-order ODE -> undetermined coefficients or Runge-Kutta
Gauss + no magnetic charges + Faraday + Ampere-Maxwell -> wave equation -> light
```

## Exam focus

- **Wire and return shell** (radii 0.6 and 1.2 cm, 5 A in opposite directions): at 1 cm only the wire counts, $B=100\ \mu$T. At 2.4 cm the enclosed current is zero, and so is $B$. This is why coaxial cables shield.
- **Shell that cancels the field outside**: current $I$ in the inner wire, and $j=j_0r/R$ between $2R$ and $3R$. The shell carries $\frac{38}{3}\pi j_0R^2$, so $j_0=\dfrac{3I}{38\pi R^2}$, in the opposite direction.
- **Find the density from the field**: wire of $R=20$ cm with $j=j_0r$, shell with 2 A outwards, and $B=2\ \mu$T at $3R$. The enclosed current is 6 A, so the wire carries 4 A $=\frac23\pi j_0R^3$, and $j_0=239$ A/m³.
- **Straight wire with a circular loop** ($R=20$ cm, 1.5 A): the loop gives $4.71\ \mu$T at the centre and the wire $1.50\ \mu$T. They add or subtract depending on the way the loop is bent. Decide it with the right-hand rule before adding.
- **Initial value problem**: $y''-y'-6y=0$, $y(0)=0$, $y'(0)=1$ gives $y=\frac15\left(e^{3x}-e^{-2x}\right)$.
- **Numerical method**: $y'=yx^2-1.1y$, $y(0)=1$, up to $x=2$ with $h=0.25$. The exact value is $1.5947$, Runge-Kutta of fourth order gives $1.5937$ and Heun $1.5631$.

## Open questions

- [ ] The Module 3 page only has links and videos, so its section here is the standard content and not the one of the class.

## Glossary (ES → EN)

| Español | English |
|---|---|
| campo magnético, flujo magnético | magnetic field, magnetic flux |
| espira, bobina | loop, coil |
| alambre semi-infinito | semi-infinite wire |
| densidad de corriente | current density |
| fem inducida | induced emf |
| inductancia mutua | mutual inductance |
| coeficientes indeterminados | undetermined coefficients |
| ajuste de curvas, mínimos cuadrados | curve fitting, least squares |
