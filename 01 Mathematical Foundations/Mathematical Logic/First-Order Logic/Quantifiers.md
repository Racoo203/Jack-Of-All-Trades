---
title: "Quantifiers"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 3.1 - Representacion en Logica de Primer Orden"
unit: "First-Order Logic"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 8-9; Rosen, Discrete Mathematics and Its Applications, ch. 1"
tags: [knowledge-based-systems, logic, first-order-logic]
---
## Definition
In [[First-Order Logic]], with domain $D$:
- the **universal quantifier** $\forall x\,\varphi(x)$ is true if $\varphi(d)$ is true for every $d\in D$;
- the **existential quantifier** $\exists x\,\varphi(x)$ is true if $\varphi(d)$ is true for at least one $d\in D$.

**Unique existence** is an abbreviation: $\exists!x\,\varphi(x)$ means $\exists x\,\big(\varphi(x)\land\forall y\,(\varphi(y)\to y=x)\big)$.

## Properties
### $\forall$ goes with $\to$, $\exists$ goes with $\land$

| Sentence | Formula |
|---|---|
| Every $A$ is $B$ | $\forall x\,(A(x)\to B(x))$ |
| Some $A$ is $B$ | $\exists x\,(A(x)\land B(x))$ |
| No $A$ is $B$ | $\forall x\,(A(x)\to\neg B(x))$ |
| Not every $A$ is $B$ | $\exists x\,(A(x)\land\neg B(x))$ |
| Only $A$s are $B$ | $\forall x\,(B(x)\to A(x))$ |

> [!warning] The two classic mistakes
> $\forall x\,(A(x)\land B(x))$ says that *everything* is both an $A$ and a $B$: too strong. $\exists x\,(A(x)\to B(x))$ is true as soon as one object is not an $A$: too weak to say anything useful.

### Negation (De Morgan for quantifiers)
$$
\neg\forall x\,\varphi(x)\equiv\exists x\,\neg\varphi(x),\qquad \neg\exists x\,\varphi(x)\equiv\forall x\,\neg\varphi(x).
$$
*Proof.* $\neg\forall x\,\varphi(x)$ is true iff not every $d$ satisfies $\varphi$, iff some $d$ fails it, iff $\exists x\,\neg\varphi(x)$ is true. Apply this to $\neg\varphi$ and negate both sides for the second. $\square$

For restricted statements, $\neg\forall x\,(A(x)\to B(x))\equiv\exists x\,(A(x)\land\neg B(x))$: the counterexample to "every $A$ is $B$" is an $A$ that is not $B$.

### Order matters when the quantifiers differ
$\forall x\forall y\equiv\forall y\forall x$ and $\exists x\exists y\equiv\exists y\exists x$, but
$$
\exists y\,\forall x\,R(x,y)\ \models\ \forall x\,\exists y\,R(x,y),\qquad\text{not conversely.}
$$
*Proof.* If a single $d$ works for every $x$, then each $x$ has a witness, namely $d$. For the converse take $D=\mathbb{Z}$ and $R(x,y)$ as $y>x$: every integer has a larger one, but no integer is larger than all. $\square$

In $\forall x\,\exists y$, the witness $y$ may depend on $x$. [[Skolemization]] makes that dependence explicit as a function.

### Distribution
- $\forall x\,(\varphi\land\psi)\equiv\forall x\,\varphi\land\forall x\,\psi$ and $\exists x\,(\varphi\lor\psi)\equiv\exists x\,\varphi\lor\exists x\,\psi$.
- $\forall x\,\varphi\lor\forall x\,\psi\models\forall x\,(\varphi\lor\psi)$ only. Every integer is even or odd, but it is false that all are even or all are odd.
- $\exists x\,(\varphi\land\psi)\models\exists x\,\varphi\land\exists x\,\psi$ only. Some integer is even and some is odd, but none is both.

### Instantiation rules
- **Universal instantiation:** from $\forall x\,\varphi(x)$ infer $\varphi(t)$ for any term $t$ whose variables do not get captured. It may be applied many times.
- **Existential instantiation:** from $\exists x\,\varphi(x)$ infer $\varphi(c)$ for a constant $c$ that appears **nowhere else**. It is applied once, and the result is not equivalent to the original, only satisfiable together with the rest whenever the original is.

## Examples
Let $L(x,y)$ mean "$x$ loves $y$", over people.

| Sentence | Formula |
|---|---|
| Everybody loves somebody | $\forall x\,\exists y\,L(x,y)$ |
| There is someone whom everybody loves | $\exists y\,\forall x\,L(x,y)$ |
| Nobody loves everybody | $\neg\exists x\,\forall y\,L(x,y)\equiv\forall x\,\exists y\,\neg L(x,y)$ |
| Ana loves exactly one person | $\exists y\,\big(L(\mathit{Ana},y)\land\forall z\,(L(\mathit{Ana},z)\to z=y)\big)$ |

"Every student passed some course" is $\forall x\,\big(\mathit{Student}(x)\to\exists y\,(\mathit{Course}(y)\land\mathit{Passed}(x,y))\big)$. Its negation, pushed inwards, is $\exists x\,\big(\mathit{Student}(x)\land\forall y\,(\mathit{Course}(y)\to\neg\mathit{Passed}(x,y))\big)$: some student passed no course.

## See also
[[First-Order Logic]], [[Skolemization]], [[Logical Equivalence]], [[Rules of Inference]], [[Unification]], [[Proof Methods]], [[Set]]
