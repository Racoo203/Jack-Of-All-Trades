---
title: "First-Order Logic"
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
source_ref: "Russell & Norvig, AIMA 4e, ch. 8-9"
tags: [knowledge-based-systems, logic, first-order-logic]
---
## Definition
**First-order logic** (predicate logic) describes a world of **objects**, **relations** among them and **functions** on them, and can quantify over the objects.

**Syntax.**
- **Constants** name objects ($\mathit{West}$, $\mathit{Nono}$); **variables** $x,y,z$ range over them; **function symbols** build new terms ($\mathit{Mother}(x)$).
- A **term** is a constant, a variable, or $f(t_1,\dots,t_n)$ with each $t_i$ a term. Terms denote objects.
- An **atomic sentence** is $P(t_1,\dots,t_n)$ for a predicate symbol $P$, or $t_1=t_2$. Atoms are true or false.
- **Formulas** combine atoms with the connectives of [[Propositional Logic]] and the [[Quantifiers]] $\forall x\,\varphi$ and $\exists x\,\varphi$.

A variable is **bound** if it lies in the scope of a quantifier for it and **free** otherwise. A **sentence** has no free variables.

**Semantics.** An **interpretation** consists of a non-empty domain $D$, an object of $D$ for each constant, a function $D^n\to D$ for each $n$-ary function symbol, and a relation on $D^n$ for each $n$-ary predicate. Given values for the variables, terms denote elements of $D$, and $P(t_1,\dots,t_n)$ is true when the tuple of denoted objects is in the relation of $P$. $\forall x\,\varphi$ is true if $\varphi$ is true for every value of $x$ in $D$; $\exists x\,\varphi$ if it is true for at least one.

[[Logical Entailment]], validity and satisfiability are defined as before, with "interpretation" in place of "valuation".

## Properties
### Terms versus sentences
$\mathit{Mother}(\mathit{Ana})$ is a term: it names a person and is neither true nor false. $\mathit{IsMother}(x,\mathit{Ana})$ is a formula. Nesting a predicate inside a predicate, as in $\mathit{Likes}(\mathit{Ana},\mathit{Tall}(\mathit{Luis}))$, is ill-formed. "First-order" means that quantifiers range over objects only, not over predicates or functions.

### More compact than propositional logic
"All students passed" is one sentence, $\forall x\,(\mathit{Student}(x)\to\mathit{Passed}(x))$, for any number of students. When the domain is finite and every object has a name, $\forall x\,P(x)$ is equivalent to $P(c_1)\land\dots\land P(c_n)$ and $\exists x\,P(x)$ to $P(c_1)\lor\dots\lor P(c_n)$.

### Reduction to propositional logic
Replacing universally quantified sentences by all their ground instances is called **propositionalisation**. With a function symbol there are infinitely many ground terms ($c, f(c), f(f(c)),\dots$). **Herbrand's theorem** rescues the idea: a set of clauses is unsatisfiable if and only if some *finite* set of its ground instances is. So one can try instances of depth 0, then depth 1, and so on, until a propositional contradiction appears.

### Entailment is semidecidable
- **Completeness (Gödel, 1930):** every entailed sentence has a finite proof, so a systematic search eventually finds it.
- **Undecidability (Church and Turing, 1936):** no algorithm answers correctly "not entailed" in all cases. The search above may run forever when the answer is no.

Propositional entailment, by contrast, is decidable by [[Truth Table]].

### What a knowledge base does not say
Classical semantics does not assume that different constants name different objects, nor that unlisted facts are false, nor that the named objects are the only ones. From $\mathit{Brother}(\mathit{Juan},\mathit{Ana})$ and $\mathit{Brother}(\mathit{Luis},\mathit{Ana})$ it does not follow that Ana has two brothers. Databases and [[Prolog]] do make these assumptions (unique names, closed world).

## Examples
A small kinship theory:
- $\forall x\,\forall y\ \big(\mathit{Parent}(x,y)\leftrightarrow\mathit{Child}(y,x)\big)$
- $\forall x\,\forall z\ \big(\mathit{Grandparent}(x,z)\leftrightarrow\exists y\,(\mathit{Parent}(x,y)\land\mathit{Parent}(y,z))\big)$

Add $\mathit{Parent}(\mathit{Ana},\mathit{Luis})$ and $\mathit{Child}(\mathit{Eva},\mathit{Luis})$. The first axiom with $x=\mathit{Luis},y=\mathit{Eva}$ gives $\mathit{Parent}(\mathit{Luis},\mathit{Eva})$. Then $y=\mathit{Luis}$ witnesses the existential, so $\mathit{Grandparent}(\mathit{Ana},\mathit{Eva})$.

## See also
[[Propositional Logic]], [[Quantifiers]], [[Skolemization]], [[Unification]], [[Logical Entailment]], [[Resolution Refutation]], [[Prolog]]
