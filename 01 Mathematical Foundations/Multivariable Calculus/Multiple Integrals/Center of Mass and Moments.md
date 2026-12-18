---
title: "Center of Mass and Moments"
domain: "Mathematical Foundations"
course: "Multivariable Calculus"
course_code: "MA1029"
course_name: "Intermediate Mathematical Modeling"
unit: "Multiple Integrals"
level: BSc
status: drafted
confidence: 0
source: canonical
tags: [multivariable-calculus, multiple-integrals, applications]
---
## Definition
A **lamina** occupying a region $D$ with density $\rho(x,y)$ (mass per unit area) has
$$m=\iint_D\rho\,dA,\qquad M_x=\iint_Dy\,\rho\,dA,\qquad M_y=\iint_Dx\,\rho\,dA,$$
where $M_x$ and $M_y$ are the **moments** about the $x$- and $y$-axes. Its **center of mass** is
$$(\bar x,\bar y)=\left(\frac{M_y}{m},\frac{M_x}{m}\right).$$
If $\rho$ is constant, the center of mass is the **centroid** of $D$ and depends only on its shape.

**Moments of inertia** (second moments) are $I_x=\iint_Dy^2\rho\,dA$, $I_y=\iint_Dx^2\rho\,dA$ and $I_0=I_x+I_y$ about the origin. The **radius of gyration** about the $x$-axis is $\bar{\bar y}$ with $m\,\bar{\bar y}^2=I_x$. For a solid $E$ with density $\rho(x,y,z)$ use [[Triple Integral|triple integrals]]: $\bar x=\frac1m\iiint_Ex\rho\,dV$, and so on.

## Properties
### Why these formulas
For point masses $m_i$ at $(x_i,y_i)$, the balance point satisfies $\sum m_i(x_i-\bar x)=0$, so $\bar x=\sum m_ix_i/\sum m_i$. Chopping the lamina into pieces of mass $\rho(x^*,y^*)\Delta A$ and passing to the limit turns these sums into the double integrals above.

### Symmetry
If $D$ and $\rho$ are both symmetric about a line, the center of mass lies on that line: the moment contributions on the two sides cancel. For a uniform disk, square or ellipse, the centroid is the geometric centre.

### Probability analogue
If $\rho$ is a joint density ($\rho\ge0$, $m=1$), then $\bar x=E[X]$ and $\bar y=E[Y]$. The second moments about the mean are the variances (see [[Expected Value]], [[Joint distribution]]). The physical and probabilistic "moments" are the same integrals.

### Parallel axis theorem
For an axis parallel to one through the center of mass at distance $d$: $I=I_{\text{cm}}+md^2$. Expand $\iint(y-\bar y+d)^2\rho\,dA$; the cross term vanishes because $\iint(y-\bar y)\rho\,dA=0$.

## Examples
**Variable density.** Triangle with vertices $(0,0)$, $(1,0)$, $(0,2)$ (so $0\le y\le2-2x$) and $\rho=1+3x+y$:
$$m=\int_0^1\!\!\int_0^{2-2x}(1+3x+y)\,dy\,dx=\frac83,\qquad \bar x=\frac{M_y}{m}=\frac38,\qquad\bar y=\frac{M_x}{m}=\frac{11}{16}.$$

**Uniform half-disk.** $x^2+y^2\le a^2$, $y\ge0$, constant $\rho$. By symmetry $\bar x=0$. In polar coordinates $M_x=\rho\int_0^\pi\!\int_0^ar\sin\theta\,r\,dr\,d\theta=\tfrac23\rho a^3$ and $m=\tfrac12\pi a^2\rho$, so $\bar y=\dfrac{4a}{3\pi}\approx0.42a$.

## See also
[[Double Integral]], [[Triple Integral]], [[Double Integrals in Polar Coordinates]], [[Expected Value]], [[Joint distribution]]
