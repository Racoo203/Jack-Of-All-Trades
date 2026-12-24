---
subject: Engineering and Science Modeling
type: MOC
course_code: F1001B
course_name_es: "Modelación de la ingeniería y ciencias"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - physics
  - statics
---
> [!note] One-page overview, one module of five
> The introductory course to the engineering programmes, with five modules. Only the material of the last one (static equilibrium) was downloaded, so this page covers only that one. The links go to mathematics that is already in the vault.

## Concept narrative

A body is in equilibrium when nothing changes its motion, neither in a line nor in a turn. That gives two separate conditions, and both are needed: two equal and opposite forces that are not on the same line add to zero and still make the body spin.

$$
\sum\vec F=\vec 0\qquad\text{and}\qquad\sum\vec\tau=\vec 0
$$

The method is always the same: isolate the body, draw all the forces on it, choose a point for the torques, and solve a linear system.

## Concept map

### The course
- Five modules: introduction to the MET21 model, applied sciences (ICI), computing (ICT), bioengineering and chemical processes (IBQ), and innovation and transformation (IIT). Each one also had a written reflection

### Module IIT: Static equilibrium
- **Vectors** ([[Vector Space]]): components $F_x=F\cos\theta$, $F_y=F\sin\theta$. Add by components, or with the laws of sines and cosines
- **Newton's laws**: without net force the velocity is constant; $\sum\vec F=m\vec a$; action and reaction act on *different* bodies, so they never cancel each other
- **Types of force**: contact (normal, tension) and at a distance (weight, $W=mg$)
- **Torque**: $\vec\tau=\vec r\times\vec F$ ([[Cross Product]]), of magnitude $rF\sin\phi=Fd$, with $d$ the perpendicular distance from the point to the line of action (lever arm). Counterclockwise is positive. A force that passes through the point has no torque
- **Centre of mass** ([[Center of Mass and Moments]]): for torques, the weight acts as if it were all there
- **Choice of the point**: in equilibrium the torques add to zero about *every* point. Take the one where an unknown force acts, and that unknown leaves the equation

### Challenge: consultancy on a car lift
- A platform hangs from tensions, with a car on it. By symmetry the tensions are equal only if the total centre of mass is in the middle. For a width $L$ and a load $W$ at a distance $x$ from support $A$:
$$
T_B=W\frac xL,\qquad T_A=W\left(1-\frac xL\right)
$$
- The design has to use the largest tension, that of the support that is closest to the load

## Key dependency chains

```text
vectors -> components -> sum of forces -> first condition of equilibrium
cross product -> torque -> lever arm -> second condition of equilibrium
free-body diagram -> both conditions -> linear system -> tensions
```

## Exam focus

- **Resultant along an axis**: 200 lb at $30°$ over the $+x$ axis, and $F$ on the other side at $45°$ from the vertical, with the resultant along $+y$. The horizontal components cancel: $F\sin45°=200\cos30°$, so $F=245$ lb, and the resultant is $200\sin30°+245\cos45°=273$ lb.
- **Unknown force**: $F_1=(125,300)$ N and $F_2=(424.3,-424.3)$ N, with resultant 750 N along $+x$. $F=(200.7,124.3)$ N, that is $236$ N at $31.8°$.
- **Hanging block**: 60 N in a cable with slope $3/4$ and the other cable at $45°$. Horizontal: $T_{AC}\cos45°=48$. Vertical: $W=36+48=84$ N, so $m=8.56$ kg.
- **Extended wrench**: 900 N downwards at 0.80 m, with the handle $19°$ from the horizontal: $900\cdot0.80\cos19°=681$ N·m.
- **Couple on a gear**: two opposite forces of 600 N at $30°$, with 0.2 m between them horizontally and vertically: $600\cos30°\cdot0.2-600\sin30°\cdot0.2=103.9-60=43.9$ N·m, counterclockwise.
- **Bar on two supports** 2 m apart with 10 N at 0.5 m from $A$: $T_A=7.5$ N, $T_B=2.5$ N.

## Open questions

- [ ] The other four modules (133 files) were not downloaded, by decision. Their content is not here.
- [ ] The instructions for the final presentation ask for a diagram with the Earth, the Sun and an asteroid, but the challenge of this module is the car lift. They seem to be copied from another module.
- [ ] The measurements of the lift are not in the material, so the final tensions are not here.

## Glossary (ES → EN)

| Español | English |
|---|---|
| fuerza neta, resultante | net force, resultant |
| torca, momento de torsión, momento de fuerza | torque, moment of a force |
| brazo de palanca | lever arm |
| par de fuerzas | couple |
| diagrama de cuerpo libre | free-body diagram |
| centro de masa | centre of mass |
