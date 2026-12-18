---
title: "Parametric Curve"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
course_unit: "Semana 1 - Ecuaciones paramétricas y coordenadas polares"
unit: "Parametric and Polar Curves"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1029 Semana 1, Actividad 3 (Ecuaciones paramétricas, Mathematica ParametricPlot)"
tags: [multivariable-calculus, curves]
---
## Definition
A **parametric curve** in the plane is a pair of functions $x=f(t)$, $y=g(t)$ defined on an interval $I$; as the **parameter** $t$ runs through $I$ the point $(f(t),g(t))$ traces the curve $C$, with a direction of travel. In vector form $\mathbf r(t)=\langle f(t),g(t)\rangle$, and a **space curve** adds a third component $z=h(t)$.

The same set of points can have many parametrizations: $\langle\cos t,\sin t\rangle$ and $\langle\cos 2t,\sin 2t\rangle$, $t\in[0,2\pi]$, both give the unit circle, the second one traversed twice. **Eliminating the parameter** (solving for $t$, or using an identity such as $\cos^2t+\sin^2t=1$) gives a Cartesian equation, but loses the direction and the speed.

## Properties
### Slope of the tangent line
If $f,g$ are differentiable and $f'(t)\neq0$, then near $t$ the curve is the graph of a function $y(x)$, and by the chain rule $\frac{dy}{dt}=\frac{dy}{dx}\frac{dx}{dt}$, so
$$\frac{dy}{dx}=\frac{dy/dt}{dx/dt}=\frac{g'(t)}{f'(t)}.$$
The tangent is **horizontal** where $g'(t)=0\neq f'(t)$ and **vertical** where $f'(t)=0\neq g'(t)$. If both vanish the formula says nothing (the curve may have a cusp).

### Second derivative
Applying the same rule to the function $t\mapsto\frac{dy}{dx}$:
$$\frac{d^2y}{dx^2}=\frac{\dfrac{d}{dt}\!\left(\dfrac{dy}{dx}\right)}{dx/dt}.$$
It is **not** $\frac{d^2y/dt^2}{d^2x/dt^2}$.

<!-- ADDED: canonical, not in course sources -->
### Area under a parametric curve
If $C$ is traced once as $t$ goes from $\alpha$ to $\beta$, with $y=g(t)\ge0$, substituting $x=f(t)$, $dx=f'(t)\,dt$ in $A=\int y\,dx$ gives
$$A=\int_\alpha^\beta g(t)\,f'(t)\,dt,$$
where the limits are ordered so that $x$ runs from left to right (otherwise the sign flips).

<!-- ADDED: canonical, not in course sources -->
### Arc length
If $f',g'$ are continuous on $[\alpha,\beta]$ and $C$ is traversed exactly once, then
$$L=\int_\alpha^\beta\sqrt{f'(t)^2+g'(t)^2}\,dt.$$
*Derivation.* Partition $[\alpha,\beta]$ and join the points $P_i=\mathbf r(t_i)$. By the [[Mean Value Theorem]], $f(t_i)-f(t_{i-1})=f'(t_i^*)\Delta t$ and $g(t_i)-g(t_{i-1})=g'(t_i^{**})\Delta t$, so the polygon has length $\sum\sqrt{f'(t_i^*)^2+g'(t_i^{**})^2}\,\Delta t$, a Riemann-type sum that converges to the integral as the mesh goes to 0 (uniform continuity of $f',g'$). For a space curve add $h'(t)^2$ under the root; in general $L=\int\lVert\mathbf r'(t)\rVert\,dt$, and $\lVert\mathbf r'(t)\rVert$ is the **speed**.

<!-- ADDED: canonical, not in course sources -->
### Velocity and tangent vector
For $\mathbf r(t)$ differentiable, $\mathbf r'(t)$ is the velocity, tangent to the curve where it is non-zero, and $\mathbf T=\mathbf r'/\lVert\mathbf r'\rVert$ is the unit tangent. The curve is **smooth** where $\mathbf r'$ is continuous and $\mathbf r'\neq\mathbf 0$. [[Line Integral|Line integrals]] are computed through such a parametrization.

## Examples
**Lissajous figure.** $x=\sin t$, $y=\sin 2t$, $t\in[0,2\pi]$ (one of the course's Mathematica plots). Since $\sin2t=2\sin t\cos t$, the Cartesian equation is $y^2=4x^2(1-x^2)$, a figure eight through the origin. At $t=\pi/4$: $dx/dt=\cos t=\tfrac{\sqrt2}{2}$, $dy/dt=2\cos2t=0$, so the tangent at $(\tfrac{\sqrt2}{2},1)$ is horizontal, the top of the right lobe. At $t=0$ the slope is $\frac{2\cos0}{\cos0}=2$, and at $t=\pi$ it is $\frac{2}{-1}=-2$: the curve crosses itself at the origin with two different tangents.

**Helix.** $\mathbf r(t)=\langle\sin t,\cos t,t\rangle$: $\mathbf r'(t)=\langle\cos t,-\sin t,1\rangle$, speed $\sqrt2$, so one turn ($0\le t\le2\pi$) has length $2\pi\sqrt2$. Because $x=\sin t$, $y=\cos t$, the projection runs clockwise seen from above; replacing $t$ by $t/10$ traces the same helix more slowly and stretched (pitch $20\pi$ per turn).

```mathematica
ParametricPlot[{Sin[t], Sin[2 t]}, {t, 0, 2 Pi}]
ParametricPlot3D[{Sin[t], Cos[t], t}, {t, 0, 2 Pi}]
```

## See also
[[Polar Curve]], [[Line Integral]], [[Mean Value Theorem]], [[Curvilinear Coordinates]], [[Function of Several Variables]]
