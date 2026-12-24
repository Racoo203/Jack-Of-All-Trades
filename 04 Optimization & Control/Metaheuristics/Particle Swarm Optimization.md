---
title: "Particle Swarm Optimization"
domain: "Optimization & Control"
course: "Metaheuristics"
course_code: "MA2015"
course_name: "Bioinspired Algorithms"
course_unit: "3. Inteligencia de enjambre"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA2015 deck Particle Swarm Optimization; Actividad 7 (Optimización de enjambre de partículas); Kennedy & Eberhart, Particle Swarm Optimization (1995); Clerc & Kennedy, The Particle Swarm (2002)"
tags: [bioinspired-algorithms, metaheuristics, swarm-intelligence]
---
## Definition
In **particle swarm optimization** (PSO), candidate solutions are particles that fly through $\mathbb R^D$. Particle $i$ has a position $x_i$, a velocity $v_i$, and remembers its best position so far $p_i$ (**pbest**). It also knows the best position found by its neighbours, $g_i$ (**gbest** if the neighbourhood is the whole swarm). In each dimension $d$, with new $r_1,r_2\sim U(0,1)$:
$$
v_{id}\leftarrow C_0v_{id}+C_1r_1(p_{id}-x_{id})+C_2r_2(g_{id}-x_{id}),\qquad x_{id}\leftarrow x_{id}+v_{id}.
$$
The three terms are inertia, the particle's own memory, and the influence of the group.

## Properties
### Parameters
| Parameter | Role | Course values |
|---|---|---|
| swarm size | coverage against cost | 10 to 50 |
| $C_0$ | inertia; large values explore | 1 in the original method |
| $C_1,C_2$ | weight of own and group memory | $C_1+C_2=4$ |
| $V_{max}$ | limit on $\lvert v_{id}\rvert$ | too low is slow, too high is unstable |

### Neighbourhoods
- **Global:** every particle sees the best of the whole swarm. It converges fast, with more risk of a local optimum.
- **Circular (ring):** the indices form a circle and each particle sees its nearest ones. With size 3, particle $i$ sees $i-1$, $i$ and $i+1$. Good news travels slowly, so the swarm explores more.
- **Geographical or social:** neighbours by current distance, or by a fixed list.

<!-- ADDED: canonical, not in course sources -->
### Why the original method needs $V_{max}$
Take one dimension, fix the attractors at $p=g=0$ and replace the random coefficients by a constant $\varphi=C_1r_1+C_2r_2$. Since $v_t=x_t-x_{t-1}$,
$$x_{t+1}=(1+C_0-\varphi)\,x_t-C_0\,x_{t-1},$$
with characteristic polynomial $\lambda^2-(1+C_0-\varphi)\lambda+C_0$. Both roots lie inside the unit circle exactly when
$$\lvert C_0\rvert<1\quad\text{and}\quad0<\varphi<2(1+C_0).$$
*Proof.* A polynomial $\lambda^2+a\lambda+b$ has both roots inside the unit circle if and only if $\lvert b\rvert<1$ and $\lvert a\rvert<1+b$ (Jury conditions). Here $b=C_0$ and $a=\varphi-1-C_0$, so the second condition is $-(1+C_0)<\varphi-1-C_0<1+C_0$. $\square$

With $C_0=1$ the product of the roots is 1, so the oscillation **never damps**, and a random $\varphi$ makes it grow. Limiting the velocity hides the problem. Common fixes are:
- $C_0<1$, often decreasing from $0.9$ to $0.4$;
- the constriction values $C_0=0.7298$, $C_1=C_2=1.496$.

### Bounds
A particle that leaves the domain can be placed on the border, reflected with its velocity reversed, or left outside without evaluation.

### Test functions
All have minimum value 0. Sphere, Rastrigin and Griewank reach it at the origin, Rosenbrock at $(1,\dots,1)$.

| Function | Formula | Difficulty |
|---|---|---|
| Sphere | $\sum x_d^2$ | none |
| Rastrigin | $10D+\sum\left(x_d^2-10\cos2\pi x_d\right)$ | many regular local minima |
| Griewank | $1+\frac{1}{4000}\sum x_d^2-\prod\cos\frac{x_d}{\sqrt d}$ | many small local minima |
| Rosenbrock | $\sum\left[100(x_{d+1}-x_d^2)^2+(1-x_d)^2\right]$ | a narrow curved valley |

### Limits
The update uses differences and sums, so it is natural for continuous variables. For permutations it needs an adaptation, and [[Ant Colony Optimization]] or a [[Genetic Algorithm]] is usually preferred. There is no guarantee of reaching even a local optimum.

## Examples
**Two iterations by hand** (function and settings of Actividad 7). Minimise $f(x)=\frac{x\sin x}{2}+10$ on $[0,15]$, with 5 particles, a ring of size 3, $V_{max}=2$, $C_0=1$, $C_1=C_2=2$, and zero initial velocity. The minimum is $f(11.085)=4.48$.

In the first iteration $p_i=x_i$, so only the group term acts:

| $i$ | $x_i$ | $f(x_i)$ | Best neighbour | $r_2$ | $v_i=2r_2(g_i-x_i)$ | New $x_i$ |
|---|---|---|---|---|---|---|
| 1 | 1 | 10.42 | 4 | 0.6 | 3.6, limited to 2 | 3 |
| 2 | 4 | 8.49 | 4 | 0.4 | 0 | 4 |
| 3 | 7 | 12.30 | 10 | 0.5 | 3.0, limited to 2 | 9 |
| 4 | 10 | 7.28 | 10 | 0.3 | 0 | 10 |
| 5 | 13 | 12.73 | 10 | 0.8 | $-4.8$, limited to $-2$ | 11 |

Now $f(11)=4.50$, so particle 5 has a new best. Its ring neighbours are 4 and 1. In the second iteration, with $r_2=0.4$, particle 4 gets $v_4=2(0.4)(11-10)=0.8$ and moves to $10.8$, where $f=4.70$. Particle 5 is already at its own and its group's best, but inertia carries it on to $9$.

**Effect of the parameters.** Median of the best value over 15 runs, in 10 dimensions, with 30 particles and 200 iterations:

| Setting | Sphere | Rastrigin |
|---|---|---|
| $C_0=1$, $C_1=C_2=2$, no limit | 21 | 107 |
| $C_0=1$, $C_1=C_2=2$, $V_{max}=1$ | 0.30 | 33 |
| $C_0=0.7298$, $C_1=C_2=1.496$ | $9\times10^{-10}$ | 7.0 |

## See also
[[Swarm Intelligence]], [[Bees Algorithm]], [[Ant Colony Optimization]], [[Steepest Descent]], [[Metaheuristic]], [[Eigenvalues and Eigenvectors]]
