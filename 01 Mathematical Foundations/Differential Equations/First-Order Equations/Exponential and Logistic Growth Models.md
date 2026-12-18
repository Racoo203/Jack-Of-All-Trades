---
title: "Exponential and Logistic Growth Models"
domain: "Mathematical Foundations"
course: "Differential Equations"
course_code: "F1010"
course_name: "Modeling with Differential Equations"
course_unit: "1. Ecuaciones diferenciales ordinarias de primer orden"
unit: "First-Order Equations"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "F1010 S1_A22 Modelando crecimiento y decrecimiento, S1_A24 Contagio de virus, A1 Modelando la población; Zill & Cullen §3.1–3.2"
tags: [differential-equations, modeling, population-models]
---
## Definition
**Exponential (Malthus) model.** A quantity grows or decays at a rate proportional to its size:
$$\frac{dP}{dt}=kP\quad\Longrightarrow\quad P(t)=P_0e^{kt}.$$
$k>0$: growth (populations, continuously compounded interest); $k<0$: decay (radioactivity, light absorption in water).

**Logistic (Verhulst) model.** Growth slows as $P$ approaches a carrying capacity $N$:
$$\frac{dP}{dt}=rP\left(1-\frac{P}{N}\right)\quad\Longrightarrow\quad P(t)=\frac{N}{1+\left(\frac{N}{P_0}-1\right)e^{-rt}} .$$
The epidemic version writes the rate as proportional to infected times susceptible, $x'=kx(N-x)$, which is the same equation with $r=kN$.

## Properties
### Doubling time and half-life
$P(t)=P_0e^{kt}$ multiplies by $m$ in time $\frac{\ln m}{k}$, independently of $P_0$. So doubling time is $\frac{\ln2}{k}$ and half-life is $\frac{\ln2}{\lvert k\rvert}$.

### Solving the logistic equation
Separate and use partial fractions, $\frac{N}{P(N-P)}=\frac1P+\frac{1}{N-P}$:
$$\int\left(\frac1P+\frac{1}{N-P}\right)dP=\int r\,dt\;\Rightarrow\;\ln\frac{P}{N-P}=rt+C,$$
and solving for $P$ gives the formula above.

<!-- ADDED: canonical, not in course sources -->
### Qualitative picture
Equilibria $P=0$ (unstable) and $P=N$ (stable). $P'$ is largest at $P=N/2$, the inflection point of the S-curve. Every solution with $0<P_0<N$ increases to $N$; with $P_0>N$ it decreases to $N$.

## Examples
**Doubling.** A population that doubles in 5 years has $k=\frac{\ln2}{5}$; it triples at $t=\frac{5\ln3}{\ln2}\approx7.9$ years and quadruples at 10 years.

**Flu on a campus (F1010 Act. 6).** $N=1000$ students, one carrier at $t=0$, 50 infected on day 4. With $x'=kx(1000-x)$: $x(t)=\frac{1000}{1+999e^{-1000kt}}$, and $x(4)=50$ gives $1000k=\tfrac14\ln\frac{999}{19}\approx0.991$. Then $x(6)\approx276$ students.

## See also
[[Separable Differential Equation]], [[Newton's Law of Cooling]], [[Lotka-Volterra Predator-Prey Model]], [[Partial Fraction Decomposition]], [[Phase Plane]]
