---
title: "Propositional Logic"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 1.1 - Representacion Proposicional"
unit: "Propositional Logic"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 7; Rosen, Discrete Mathematics and Its Applications, ch. 1"
tags: [knowledge-based-systems, logic, propositional-logic]
---
## Definition
**Propositional logic** represents facts as **propositions**, statements that are either true or false, and combines them with connectives.

**Syntax.** Fix a set of atomic symbols $P,Q,R,\dots$. The well-formed formulas are defined recursively:
1. every atom is a formula, and so are the constants $\top$ (true) and $\bot$ (false);
2. if $\varphi$ and $\psi$ are formulas, so are $\neg\varphi$, $(\varphi\land\psi)$, $(\varphi\lor\psi)$, $(\varphi\to\psi)$ and $(\varphi\leftrightarrow\psi)$;
3. nothing else is a formula.

A **literal** is an atom or a negated atom. Precedence, strongest first: $\neg,\land,\lor,\to,\leftrightarrow$.

**Semantics.** A **valuation** (or **model**) $v$ assigns a truth value to every atom. It extends to all formulas by:

| Formula | True exactly when |
|---|---|
| $\neg\varphi$ | $\varphi$ is false |
| $\varphi\land\psi$ | both are true |
| $\varphi\lor\psi$ | at least one is true (inclusive or) |
| $\varphi\to\psi$ | $\varphi$ is false or $\psi$ is true |
| $\varphi\leftrightarrow\psi$ | both have the same value |

Listing every valuation gives the [[Truth Table]] of the formula.

## Properties
### A valuation extends uniquely
Given values for the atoms, every formula has exactly one truth value.

*Proof.* By induction on the structure of the formula. Atoms and constants have a value by definition. If $\varphi$ and $\psi$ have unique values, the table above determines the value of each compound built from them. Full parenthesisation (or the precedence rules) guarantees that a formula decomposes in only one way, so no formula gets two values. $\square$

### The conditional is about truth, not cause
$\varphi\to\psi$ is false in one case only: $\varphi$ true and $\psi$ false. When $\varphi$ is false the conditional is **vacuously true**. It makes no claim that $\varphi$ causes $\psi$. This is the reading that makes "if $n$ is divisible by 4 then $n$ is even" true for every $n$, including those not divisible by 4.

### Translating sentences
Assign one atom per independent fact, then translate the connecting words.

| Phrase | Formula |
|---|---|
| $p$ but $q$; $p$ although $q$ | $p\land q$ |
| if $p$ then $q$; $q$ if $p$; $p$ is sufficient for $q$ | $p\to q$ |
| $p$ only if $q$; $q$ is necessary for $p$ | $p\to q$ |
| $q$ unless $p$ | $\neg p\to q$ |
| $p$ if and only if $q$ | $p\leftrightarrow q$ |
| neither $p$ nor $q$ | $\neg p\land\neg q$ |
| not both $p$ and $q$ | $\neg(p\land q)$ |
| either $p$ or $q$, but not both | $(p\lor q)\land\neg(p\land q)$ |

> [!warning] "Only if" reverses the intuition
> "You graduate **only if** you pass" is $\text{graduate}\to\text{pass}$. Passing is necessary, not sufficient.

### Expressive limits
Atoms have no internal structure. "Every student passed" and "Ana is a student" are two unrelated atoms, so propositional logic cannot conclude "Ana passed". Stating a rule for $n$ objects takes $n$ separate formulas. [[First-Order Logic]] removes this limit by adding objects, relations and [[Quantifiers]].

## Examples
Let $r$ = "it rains", $u$ = "I carry an umbrella", $w$ = "I get wet".

- "If it rains and I don't carry an umbrella, I get wet": $(r\land\neg u)\to w$.
- "I carry an umbrella only if it rains": $u\to r$.
- "I get wet unless I carry an umbrella": $\neg u\to w$.
- "It rains, but I don't get wet": $r\land\neg w$.

The first sentence is false in exactly one of the eight valuations: $r$ true, $u$ false, $w$ false. If the first and last sentences are both true, then $u$ must be true: otherwise $r\land\neg u$ holds and forces $w$.

## See also
[[Truth Table]], [[Logical Equivalence]], [[Logical Entailment]], [[Rules of Inference]], [[Conjunctive Normal Form]], [[First-Order Logic]], [[Knowledge-Based Agent]], [[Boolean Algebra]], [[Proof Methods]]
