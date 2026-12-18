---
title: "Persistence Diagram"
domain: "Mathematical Foundations"
course: "Topological Data Analysis"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Models and TDA, Sesion 3 - Diagramas de persistencia"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B TDA Review: Sesion 3 slides, scanned notes and Tarea 3; Sesion 6 slides and notebook"
tags: [tda, models-tda, persistent-homology]
---

## Definition
For a [[Simplicial Filtration]] and a dimension $k$, the **persistence diagram** $\operatorname{Dgm}_k$ is the multiset of points
$$
(b_i,d_i)\in\mathbb R\times(\mathbb R\cup\{\infty\}),\qquad b_i<d_i,
$$
one for each interval $[b_i,d_i)$ of the [[Persistent Homology|persistent homology]] in dimension $k$. Every point lies above the diagonal $\Delta=\{(x,x)\}$. For computing distances, the diagonal is added with infinite multiplicity.

The **barcode** shows the same intervals as horizontal bars stacked over the $t$ axis, one bar per feature. It carries exactly the same information as the diagram.

## Properties
### Reading a diagram
- **Persistence** $d-b$ is the vertical distance to the diagonal. Points far from $\Delta$ are robust features, and points hugging $\Delta$ are usually noise.
- The $L^\infty$ distance from $(b,d)$ to the diagonal is $(d-b)/2$, the cost used by the [[Bottleneck Distance]].
- In a Rips or Čech filtration, every $H_0$ point has $b=0$, and exactly one $H_0$ point per connected component of the final complex has $d=\infty$ (an essential class).
- $H_1$ points are loops and $H_2$ points are cavities, matching the meaning of $\beta_1$ and $\beta_2$ in [[Betti Numbers]].

### Counting from the diagram
<!-- ADDED: canonical, not in course sources -->
The persistent Betti number $\beta_k^{s,t}$ (features alive at $s$ and still alive at $t$) is the number of points in the quadrant $b\le s,\ d>t$. Setting $s=t$ gives the Betti curve $\beta_k(t)=\#\{b\le t<d\}$, one of the vectorizations in [[Persistence Diagram Vectorization]].

### Software used in the course
- `ripser` computes the diagrams of a Rips filtration (edge-length convention).
- `persim` plots diagrams and barcodes, and computes the distances between diagrams.
- `tadasets` samples standard point clouds (circle, torus, sphere, Swiss roll) for experiments.

Tarea 3 asked for diagrams and barcodes of four `tadasets` configurations and a comparison through distances between diagrams.

## Examples
**Square of side $3$** (see [[Persistent Homology]]): $\operatorname{Dgm}_0=\{(0,1.5)^{\times3},(0,\infty)\}$ and $\operatorname{Dgm}_1=\{(1.5,2.121)\}$. As a barcode:

```
H0  |=========|                       (0, 1.5)  x3
    |=====================================>   (0, inf)
H1            |====|                  (1.5, 2.121)
    0        1.5  2.12                 r
```

**Shapes in Sesion 6.** A noisy circle gives one $H_1$ point far from the diagonal. A figure eight gives two, less persistent in the course's Delaunay filtration. An open arc and a filled disk give only near-diagonal $H_1$ points. These differences are what the classifier in [[Topological Features for Neural Networks]] uses.

## See also
[[Persistent Homology]], [[Bottleneck Distance]], [[Persistence Diagram Vectorization]], [[Simplicial Filtration]], [[Betti Numbers]]
