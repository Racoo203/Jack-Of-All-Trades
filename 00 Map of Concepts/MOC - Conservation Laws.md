---
subject: Conservation Laws
type: MOC
course_code: F1009B
course_name_es: "Aplicación de las leyes de conservación en ciencias"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - physics
  - conservation-laws
---
> [!note] One-page overview
> A foundations course in mechanics. The physics is summarised here and has no notes of its own. The links go to the mathematics that is already in the vault.

## Concept narrative

A conservation law replaces following the forces moment by moment with comparing a *before* and an *after*. For each law the work is to check its **condition**. If it holds, one equation solves what would otherwise be a differential equation.

| Conserved | Condition | Statement |
|---|---|---|
| Mechanical energy | only conservative forces do work | $K_i+U_i=K_f+U_f$ |
| Linear momentum $\vec p=m\vec v$ | net external force is zero | $\sum\vec p_i=\sum\vec p_f$ |
| Angular momentum $\vec L=\vec r\times\vec p$ | net external torque is zero | $I_i\omega_i=I_f\omega_f$ |
| Mass, in a flow | steady, incompressible | $A_1v_1=A_2v_2$ |

They are independent: a collision without external forces always conserves momentum, and kinetic energy only if it is elastic. Momentum can also be conserved along one axis and not along the others.

## Concept map

### Module 1: Functions, derivatives and integrals
- Velocity and acceleration are rates of change, and the integral undoes them (fundamental theorem of calculus)
- [[Center of Mass and Moments]]: $\vec R=\frac1M\sum m_i\vec r_i$; moments of inertia $I=\int r^2\,dm$: rod $\frac1{12}ML^2$, cylinder $\frac12MR^2$, solid sphere $\frac25MR^2$

### Module 2: Energy
- **Work**: $W=\int\vec F\cdot d\vec r$ ([[Line Integral]], [[Dot Product]]). A force perpendicular to the motion does none
- **Work-energy theorem**: $W_{\text{net}}=\Delta K$, with $K=\frac12mv^2$. *Proof in one dimension:* $\int F\,dx=\int m\frac{dv}{dt}\,dx=\int mv\,dv$
- **Conservative force**: zero work on every closed path. Then $W=-\Delta U$ and $\vec F=-\nabla U$ ([[Gradient]]); gravity has $U=mgh$. Friction is not conservative, and $\Delta(K+U)=W_{\text{nc}}$
- **Fluids**: $P=P_0+\rho gh$. Buoyancy equals the weight of the displaced fluid (Archimedes), so a floating body has a fraction $\rho_{\text{body}}/\rho_{\text{fluid}}$ under water
- **Bernoulli**: $P+\frac12\rho v^2+\rho gy=\text{constant}$ along a streamline. It is conservation of energy per unit of volume, without viscosity

### Module 3: Momentum and rotation
- **Impulse**: $\vec J=\int\vec F\,dt=\Delta\vec p$. For the same $\Delta p$, a longer impact means a smaller force. It is the principle of the airbag
- The centre of mass moves as if all the mass and all the external forces were in it
- **Collisions**, with coefficient of restitution $e=\dfrac{v_2'-v_1'}{v_1-v_2}$: elastic $e=1$, perfectly inelastic $e=0$. With $v_{cm}$ the velocity of the centre of mass,
$$
v_1'=v_{cm}-e\frac{m_2}{m_1+m_2}(v_1-v_2),\qquad v_2'=v_{cm}+e\frac{m_1}{m_1+m_2}(v_1-v_2)
$$
- **Rotation**: torque $\vec\tau=\vec r\times\vec F=\frac{d\vec L}{dt}$ ([[Cross Product]]), $\tau=I\alpha$, $K=\frac12I\omega^2$

### Module 4: Computation
- [[Numerical Integration]]: rectangles, trapezoids, Simpson, Romberg, in Matlab

### Challenge: protecting a falling rover
- A ball dropped from $H_1$ bounces to $H_2$. Since $v=\sqrt{2gH}$, $e=\sqrt{H_2/H_1}$, and the fraction of energy lost is $1-e^2=1-H_2/H_1$
- "Absorb at least 40%" means $H_2\le0.6H_1$, that is $e\le0.775$

## Key dependency chains

```text
force -> work -> kinetic energy -> conservative forces -> energy conservation -> Bernoulli
force -> impulse -> momentum -> collisions (e) -> energy lost in the impact
cross product -> torque -> angular momentum -> rotation with changing I
```

## Exam focus

- **Variable force**: $F=5x^3-3x^2+5x+1$ moves 4 kg from $x=4$ to $7$ m. $W=2487.75$ J. With $v=2$ m/s at the start, the final speed is $35.3$ m/s.
- **Two skaters** (70 kg at $4$ m/s, 50 kg at $-2$ m/s): if they embrace, $1.5$ m/s. If they bounce elastically, $-1$ and $5$ m/s. If they push off and she leaves at $6$ m/s, he has $-1.71$ m/s.
- **Merry-go-round** (disc of 100 kg, 1.6 m, 20 rpm, children of 22, 28 and 33 kg on the edge): the one of 28 kg walks to the centre, and it speeds up to $20\cdot\frac{340.5}{268.8}=25.3$ rpm.
- **Pipe** with $5$ m³/s of water that narrows from 2 m to 1 m in diameter: from $1.59$ to $6.37$ m/s, and the pressure falls $19.0$ kPa. Faster means lower pressure.

## Open questions

- [ ] Homework 2, problem 9 calls "elastic" a collision (2 kg at 10 m/s against 4 kg at rest) after which the first block leaves at 5 m/s and 30°. Momentum gives the second one $3.10$ m/s at $-23.8°$, but the kinetic energy goes from 100 J to 44 J. The data are not those of an elastic collision.
- [ ] Two numerical integration files (rectangles and trapezoids, Simpson) are scans that were not read. Their topic is in [[Numerical Integration]].

## Glossary (ES → EN)

| Español | English |
|---|---|
| trabajo, potencia | work, power |
| cantidad de movimiento, momento lineal | linear momentum |
| choque, colisión | collision |
| torca, torque | torque |
| momento de inercia | moment of inertia |
| fuerza boyante | buoyant force |
| gasto, flujo volumétrico | volumetric flow rate |
