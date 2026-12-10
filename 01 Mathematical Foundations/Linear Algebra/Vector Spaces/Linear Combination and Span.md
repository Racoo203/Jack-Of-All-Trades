---
title: "Linear Combination and Span"
domain: "Mathematical Foundations"
course: "Linear Algebra"
course_code: "MA1036"
course_name: "Linear Algebra"
unit: "Vector Spaces"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA1036 syllabus (2023), Tema 1.2"
tags: [linear-algebra, vector-spaces]
---
## Definition
Given vectors $v_1,\dots,v_k$ in a [[Vector Space]] $V$, a **linear combination** is any vector
$$c_1v_1+c_2v_2+\cdots+c_kv_k,\qquad c_i\in\mathbb{F}.$$
The **span** (Spanish: *espacio generado*) of $S=\{v_1,\dots,v_k\}$ is the set of all linear combinations:
$$\operatorname{span}(S)=\{c_1v_1+\cdots+c_kv_k: c_i\in\mathbb{F}\}.$$
$S$ **spans** $V$ (is a generating set) if $\operatorname{span}(S)=V$. By convention $\operatorname{span}(\varnothing)=\{\mathbf 0\}$.

## Properties
### The span is the smallest subspace containing $S$
(a) $\operatorname{span}(S)$ is a [[Subspace]]: it contains $\mathbf 0=0v_1+\dots+0v_k$, and
$$a\Big(\sum c_iv_i\Big)+b\Big(\sum d_iv_i\Big)=\sum(ac_i+bd_i)v_i\in\operatorname{span}(S).$$
(b) Any subspace $W\supseteq S$ is closed under linear combinations, so $W\supseteq\operatorname{span}(S)$.

### Membership is a linear system
For $S\subset\mathbb{R}^m$, put the $v_i$ as columns of $A=[v_1\cdots v_k]$. Then
$$b\in\operatorname{span}(S)\iff Ac=b\text{ is consistent},$$
and $S$ spans $\mathbb{R}^m$ iff $Ac=b$ is consistent for every $b$, iff $A$ has a pivot in every row ($\operatorname{rank}A=m$). In particular fewer than $m$ vectors can never span $\mathbb{R}^m$.

### Removing redundant vectors
If $v_k\in\operatorname{span}(v_1,\dots,v_{k-1})$ then $\operatorname{span}(v_1,\dots,v_k)=\operatorname{span}(v_1,\dots,v_{k-1})$: substitute the expression for $v_k$ into any combination. Repeatedly removing such vectors from a finite spanning set leaves a [[Basis and Dimension|basis]]; this is how [[Linear Independence]] enters.

### Linear combinations as an aggregation tool
A weighted index $y=w_1x_1+\cdots+w_px_p$ of several indicators is a linear combination of the indicator columns of a data matrix. The course's problem situation (ranking employees from three indicators) asks which weight vector $w$ gives the combination with maximum variance; the answer is the leading eigenvector of the covariance matrix, i.e. the first [[Principal Component Analysis|principal component]].

## Examples
Is $b=(1,4,7)$ in $\operatorname{span}\{(1,1,1),(0,1,2)\}$? Solve $c_1(1,1,1)+c_2(0,1,2)=(1,4,7)$: from the first coordinate $c_1=1$, second $1+c_2=4\Rightarrow c_2=3$, third $1+2\cdot3=7$ ✓. So $b=1\cdot(1,1,1)+3\cdot(0,1,2)$. The span is the plane through the origin with normal $(1,1,1)\times(0,1,2)=(1,-2,1)$, i.e. $x-2y+z=0$; check: $1-8+7=0$.

## See also
[[Linear Independence]], [[Basis and Dimension]], [[Subspace]], [[Kernel and Image]], [[Principal Component Analysis]]
