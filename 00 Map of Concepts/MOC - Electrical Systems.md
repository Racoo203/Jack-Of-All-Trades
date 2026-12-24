---
subject: Electrical Systems
type: MOC
course_code: F1019B
course_name_es: "Sistemas eléctricos"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - physics
  - electrical-systems
---
> [!note] One-page overview
> A foundations course in electrostatics and circuits. The physics is summarised here and has no notes of its own. The links go to the mathematics that is already in the vault.

## Concept narrative

Charge creates a field, the field creates a potential, and a difference of potential moves charge. The first half of the course goes from charge to potential with vector calculus. The second half packs the geometry into two numbers, $C$ and $R$, and what is left is algebra (Kirchhoff) or a first-order differential equation (RC).

| Quantity | From a point charge | From a distribution | Kind |
|---|---|---|---|
| Field $\vec E$ | $\dfrac{1}{4\pi\epsilon_0}\dfrac{q}{r^2}\hat r$ | $\dfrac{1}{4\pi\epsilon_0}\displaystyle\int\frac{dQ}{r^2}\hat r$ | vector |
| Potential $V$ | $\dfrac{1}{4\pi\epsilon_0}\dfrac{q}{r}$ | $\dfrac{1}{4\pi\epsilon_0}\displaystyle\int\frac{dQ}{r}$ | scalar |

The potential is usually easier to compute, because scalars add without components. The field then comes from $\vec E=-\nabla V$.

## Concept map

### Module 1: Vector calculus
- [[Line Integral]]: parametrise the curve and integrate in $t$ ([[Parametric Curve]]). It gives work and potential difference
- **Potential function**: if $\vec F=\nabla\phi$ ([[Gradient]]), the integral depends only on the endpoints
- [[Green's Theorem]]: a closed line integral in the plane becomes a double integral
- [[Surface Integral]]: by projection on a coordinate plane. It gives the **electric flux** $\Phi_E=\iint\vec E\cdot d\vec A$
- [[Euler's Method]]: first-order equations step by step, such as the RC circuit

### Module 2: Electrostatics
- **Charge** is conserved and quantised, with $e=1.602\times10^{-19}$ C
- **Coulomb**: $F=\dfrac{1}{4\pi\epsilon_0}\dfrac{\lvert q_1q_2\rvert}{r^2}$, $\epsilon_0=8.854\times10^{-12}$ C²/(N·m²). Forces and fields add as vectors (superposition)
- **Field**: $\vec E=\vec F/q_0$. On the axis of a ring of radius $a$: $E_x=\dfrac{1}{4\pi\epsilon_0}\dfrac{Qx}{(x^2+a^2)^{3/2}}$
- **Gauss**: $\oiint\vec E\cdot d\vec A=Q_{\text{enc}}/\epsilon_0$ ([[Divergence Theorem]]). It is always true, but it gives $E$ only with enough symmetry. Infinite line: $E\cdot2\pi rl=\lambda l/\epsilon_0$, so $E=\dfrac{\lambda}{2\pi\epsilon_0r}$
- **Potential**: the electric force is conservative, so $W_{a\to b}=q_0(V_a-V_b)$ and $V_a-V_b=\int_a^b\vec E\cdot d\vec l$. Where there is no charge, $\nabla^2V=0$ ([[Laplace's Equation]])

### Module 3: Circuit elements
- **Capacitance** $C=Q/V$ depends only on geometry and material. Parallel plates: $C=\epsilon_0A/d$. Coaxial cylinders: $C=\dfrac{2\pi\epsilon_0L}{\ln(r_b/r_a)}$. A dielectric multiplies it by $\kappa$. Stored energy: $\frac12CV^2$
- **Current and resistance**: $I=dQ/dt$, $J=I/A=E/\rho$, so $R=\rho L/A$ and $V=IR$. In metals $\rho(T)=\rho_0[1+\alpha(T-T_0)]$
- **Combining**: resistors add in series and $1/R$ adds in parallel. Capacitors do the opposite
- **Kirchhoff**: currents at a node sum to zero (charge is conserved), and voltages around a loop sum to zero (the field is conservative)
- **RC circuit**: $R\dfrac{dq}{dt}+\dfrac qC=\mathcal E$ gives $q=C\mathcal E\,(1-e^{-t/RC})$ ([[First-Order Linear Differential Equation]]). With an inductor it becomes the [[RLC Circuit]]

### Module 4: Computation
- Plotting curves, surfaces and vector fields in Matlab
- **Bisection**: needs $f(a)f(b)<0$. The interval halves at each step, so the error after $n$ steps is at most $(b-a)/2^n$. Slow and safe
- **Newton-Raphson**: $x_{n+1}=x_n-f(x_n)/f'(x_n)$. Quadratic near a simple root, but it can diverge from a bad start. The same idea applied to $f'$ is [[Newton's Method (Optimization)]]

### Challenge: measuring how much liquid is in a tank
<!-- ADDED: canonical, not in source notes -->
- One way to do it with the physics of the course is a coaxial capacitor of height $L$ filled up to $h$ with a liquid of dielectric constant $\kappa$. The two parts are in parallel, so $C(h)=\dfrac{2\pi\epsilon_0}{\ln(r_b/r_a)}\left[L+(\kappa-1)h\right]$. It is linear in the level

## Key dependency chains

```text
Coulomb -> field -> flux -> Gauss -> E by symmetry -> potential -> capacitance
line integral -> work -> conservative field -> potential -> Kirchhoff's voltage law
current density -> resistance -> Ohm -> Kirchhoff -> RC circuit (first-order ODE) -> Euler's method
```

## Exam focus

- **Work of a field**: $\vec F=x^2\,\mathbf i-xy\,\mathbf j$ on the quarter of the unit circle from $(1,0)$ to $(0,1)$: $\int_0^{\pi/2}-2\cos^2t\sin t\,dt=-\frac23$.
- **Superposition on a line**: $1.0$ nC at 2 cm and $-3.0$ nC at 4 cm act on $5.0$ nC at the origin. The forces are $112\ \mu$N to the left and $84\ \mu$N to the right, so the net force is $28\ \mu$N to the left.
- **Superposition in the plane**: two charges of $2.0\ \mu$C at $(0,\pm0.30)$ m act on $4.0\ \mu$C at $(0.40,0)$ m. The $y$ components cancel, and the force is $0.46$ N in $+x$.
- **Flux**: disc of radius 0.10 m, $E=2000$ N/C, normal at 30° from the field: $54$ N·m²/C.
- **Parallel plates**: 1 F with 1 mm of separation needs $1.1\times10^8$ m² of plate. One farad is enormous.
- **Two bulbs of $2\ \Omega$ on 8 V**: in series, 2 A and 8 W each. In parallel, 4 A and 32 W each.
- **Copper wire**, $8.20\times10^{-7}$ m² with 1.67 A: $E=0.035$ V/m, and 50 m have $1.05\ \Omega$ and drop $1.75$ V.
- **Roots**: $x=\cos x$ gives $0.7391$, $xe^x=1$ gives $0.5671$, $x\log_{10}x=1.2$ gives $2.7406$, and $e^{0.3x}-x^2=-4$ gives $2.4693$ (positive root). For $xe^x=1$ from $x_0=0.5$, Newton is right to nine decimals after three steps.

## Open questions

- [ ] The material names the challenge (measuring the amount of a fluid that is traded) but not the method. Was it the capacitive level sensor described above?

## Glossary (ES → EN)

| Español | English |
|---|---|
| carga eléctrica | electric charge |
| campo eléctrico, potencial eléctrico | electric field, electric potential |
| flujo eléctrico | electric flux |
| fuerza electromotriz (fem) | electromotive force (emf) |
| capacitor, placas paralelas | capacitor, parallel plates |
| cascarón cilíndrico | cylindrical shell |
| nodo, malla o espira | node, loop |
| bisección, cálculo de raíces | bisection, root finding |
