---
title: "Skolemization"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 4.1 - Razonamiento en Logica de Primer Orden y Prolog"
unit: "First-Order Logic"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 9"
tags: [knowledge-based-systems, logic, first-order-logic, normal-forms]
---
## Definition
**Skolemization** removes the existential [[Quantifiers]] of a sentence by naming the objects that they assert to exist. Each existential variable $y$ in the scope of the universal variables $x_1,\dots,x_n$ is replaced by $F(x_1,\dots,x_n)$, where $F$ is a **new** function symbol (a **Skolem function**). With no universal variable around it, the replacement is a new **Skolem constant**.

It is the key step in converting a [[First-Order Logic]] sentence to clauses.

**Conversion to clausal form.**
1. Eliminate $\leftrightarrow$ and $\to$.
2. Move $\neg$ inwards, using $\neg\forall x\,\varphi\equiv\exists x\,\neg\varphi$ and $\neg\exists x\,\varphi\equiv\forall x\,\neg\varphi$.
3. Standardise variables apart: each quantifier gets its own variable name.
4. Skolemize.
5. Drop the universal quantifiers (every remaining variable is universal).
6. Distribute $\lor$ over $\land$ to reach [[Conjunctive Normal Form]], and rename variables so no two clauses share one.

## Properties
### It preserves satisfiability, not equivalence
Let $\varphi=\forall x\,\exists y\,R(x,y)$ and $\varphi_S=\forall x\,R(x,F(x))$.

1. $\varphi_S\models\varphi$: for each $x$, the object $F(x)$ is a witness.
2. If $\varphi$ is satisfiable, so is $\varphi_S$: take a model of $\varphi$, and for each $d\in D$ choose one $e$ with $R(d,e)$ (axiom of choice in general). Interpret $F$ as that choice. Since $F$ is new, nothing else in the model changes.
3. $\varphi\not\models\varphi_S$: with $D=\{0,1\}$ and $R$ meaning "equal", interpret $F(x)=1-x$. Then $\varphi$ is true and $\varphi_S$ is false.

So the two are **equisatisfiable**. $\square$

That is enough for [[Resolution Refutation]], which only asks whether $KB\cup\{\neg\alpha\}$ is satisfiable. It also explains why Skolemization is applied to the *negated* goal together with the knowledge base, never to a goal you intend to prove directly.

### Why the arguments are needed
Skolemizing "everyone has a mother", $\forall x\,\exists y\,\mathit{Mother}(y,x)$, with a constant gives $\mathit{Mother}(C,x)$: everyone has the *same* mother. The Skolem function $\mathit{Mother}(F(x),x)$ lets the witness vary with $x$.

### Why the symbol must be new
Reusing a name already in the knowledge base would assert something extra. From "someone stole the car" one may introduce a fresh name for the thief, but not call them $\mathit{Ana}$.

## Examples
**"Everyone who loves all animals is loved by someone."**
$$
\forall x\,\big[\forall y\,(\mathit{Animal}(y)\to\mathit{Loves}(x,y))\big]\to\big[\exists y\,\mathit{Loves}(y,x)\big]
$$
1. Eliminate implications: $\forall x\,\neg[\forall y\,(\neg\mathit{Animal}(y)\lor\mathit{Loves}(x,y))]\lor[\exists y\,\mathit{Loves}(y,x)]$.
2. Move $\neg$ inwards: $\forall x\,[\exists y\,(\mathit{Animal}(y)\land\neg\mathit{Loves}(x,y))]\lor[\exists y\,\mathit{Loves}(y,x)]$.
3. Standardise apart: rename the second $y$ to $z$.
4. Skolemize, both witnesses depending on $x$: $[\mathit{Animal}(F(x))\land\neg\mathit{Loves}(x,F(x))]\lor\mathit{Loves}(G(x),x)$.
5. Distribute:
$$
\big(\mathit{Animal}(F(x))\lor\mathit{Loves}(G(x),x)\big)\land\big(\neg\mathit{Loves}(x,F(x))\lor\mathit{Loves}(G(x),x)\big).
$$
$F(x)$ is an animal that $x$ may fail to love, and $G(x)$ is someone who may love $x$. The two clauses are hard to read, but a machine only needs their form.

## See also
[[Quantifiers]], [[Conjunctive Normal Form]], [[Resolution Refutation]], [[Unification]], [[First-Order Logic]]
