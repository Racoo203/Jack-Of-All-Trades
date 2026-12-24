---
title: "Truth Table"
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
The **truth table** of a formula of [[Propositional Logic]] lists its truth value under every valuation of its atoms. For the basic connectives:

| $p$ | $q$ | $\neg p$ | $p\land q$ | $p\lor q$ | $p\to q$ | $p\leftrightarrow q$ |
|---|---|---|---|---|---|---|
| T | T | F | T | T | T | T |
| T | F | F | F | T | F | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |

**Building one.**
1. List the $n$ distinct atoms and write the $2^n$ rows, counting down in binary so none is missed.
2. Add one column per subformula, innermost first.
3. Fill each column from the ones before it. The last column is the formula.

## Properties
### Classification
A formula is a
- **tautology** (valid) if its column is all T, written $\models\varphi$;
- **contradiction** (unsatisfiable) if its column is all F;
- **contingency** if both values appear.

It is **satisfiable** if at least one row is T. Since negation flips every entry, $\varphi$ is a tautology if and only if $\neg\varphi$ is unsatisfiable.

### Number of rows and of truth functions
With $n$ atoms there are $2^n$ rows: each atom has two values, chosen independently. A column is a choice of T or F in each row, so there are $2^{2^n}$ different truth functions of $n$ atoms. For $n=2$ that is 16, of which the usual connectives name only a few.

### What a table decides
- **Equivalence:** $\varphi\equiv\psi$ if their columns agree in every row ([[Logical Equivalence]]).
- **Entailment:** $\varphi_1,\dots,\varphi_k\models\psi$ if $\psi$ is T in every row where all the premises are T ([[Logical Entailment]]). Rows with a false premise do not matter.

The method is **sound** and **complete**, because it checks the definition directly, and it always terminates.

### Cost
Time is $O(2^n\cdot|\varphi|)$, although rows can be generated one at a time in linear space. Deciding satisfiability is [[NP-Hardness|NP-complete]] and deciding validity is coNP-complete, so no method known avoids exponential time in the worst case. [[Rules of Inference]] and [[Resolution Refutation]] can be far shorter in practice because they ignore irrelevant atoms.

## Examples
**Modus tollens is a tautology:** $\big((p\to q)\land\neg q\big)\to\neg p$.

| $p$ | $q$ | $p\to q$ | $\neg q$ | $(p\to q)\land\neg q$ | $\neg p$ | whole |
|---|---|---|---|---|---|---|
| T | T | T | F | F | F | T |
| T | F | F | T | F | F | T |
| F | T | T | F | F | T | T |
| F | F | T | T | T | T | T |

**A failed argument.** From $p\to q$ and $q$, does $p$ follow? In the row $p=$ F, $q=$ T both premises are T and $p$ is F. One such row is enough to refute the argument.

## See also
[[Propositional Logic]], [[Logical Equivalence]], [[Logical Entailment]], [[Rules of Inference]], [[Conjunctive Normal Form]], [[Karnaugh Map]], [[Logic Gates]]
