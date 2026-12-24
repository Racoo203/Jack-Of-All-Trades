---
title: "Logical Entailment"
domain: "Mathematical Foundations"
course: "Mathematical Logic"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 2.1 - Inferencia Proposicional"
unit: "Propositional Logic"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Russell & Norvig, AIMA 4e, ch. 7"
tags: [knowledge-based-systems, logic, propositional-logic, inference]
---
## Definition
A set of sentences $KB$ (the premises, or knowledge base) **entails** a sentence $\alpha$, written $KB\models\alpha$, if $\alpha$ is true in every model where all of $KB$ is true:
$$
KB\models\alpha\iff M(KB)\subseteq M(\alpha),
$$
where $M(\cdot)$ is the set of models of a sentence. $\alpha$ is then a **logical consequence** of $KB$. In [[Propositional Logic]] a model is a valuation of the atoms. In [[First-Order Logic]] it is an interpretation.

An inference procedure $i$ **derives** $\alpha$ from $KB$, written $KB\vdash_i\alpha$, if it produces $\alpha$ by manipulating symbols. Entailment is about truth, derivation is about procedure.

## Properties
### Soundness and completeness
A procedure $i$ is
- **sound** if $KB\vdash_i\alpha$ implies $KB\models\alpha$: it never derives anything false;
- **complete** if $KB\models\alpha$ implies $KB\vdash_i\alpha$: it misses nothing.

Together they say that symbol manipulation tracks truth exactly. [[Truth Table]] enumeration has both. [[Resolution Refutation]] is sound and refutation-complete. [[Forward Chaining]] and [[Backward Chaining]] are restricted to Horn clauses.

### Deduction theorem (semantic form)
$$
KB\cup\{\alpha\}\models\beta\iff KB\models\alpha\to\beta.
$$
*Proof.* ($\Rightarrow$) Let $m$ be a model of $KB$. If $\alpha$ is false in $m$, then $\alpha\to\beta$ is true in $m$. If $\alpha$ is true in $m$, then $m$ is a model of $KB\cup\{\alpha\}$, so $\beta$ is true and again $\alpha\to\beta$ is true. ($\Leftarrow$) Let $m$ be a model of $KB\cup\{\alpha\}$. Then $\alpha\to\beta$ and $\alpha$ are true in $m$, so $\beta$ is. $\square$

Applying it repeatedly, $\varphi_1,\dots,\varphi_k\models\psi$ if and only if $(\varphi_1\land\dots\land\varphi_k)\to\psi$ is a tautology.

### Refutation (proof by contradiction)
$$
KB\models\alpha\iff KB\cup\{\neg\alpha\}\ \text{is unsatisfiable}.
$$
*Proof.* $KB\models\alpha$ fails iff some model of $KB$ makes $\alpha$ false, iff some model satisfies both $KB$ and $\neg\alpha$. $\square$

This turns every entailment question into a satisfiability question.

### Monotonicity
If $KB\models\alpha$ then $KB\cup\{\beta\}\models\alpha$ for any $\beta$, because $M(KB\cup\{\beta\})\subseteq M(KB)\subseteq M(\alpha)$. New information never retracts a conclusion. Everyday default reasoning ("birds fly, unless told otherwise") is non-monotonic, which is why [[Prolog]]'s negation as failure goes beyond classical logic.

### Explosion
An inconsistent $KB$ has $M(KB)=\varnothing$, which is a subset of everything, so it entails every sentence. A single contradiction makes a knowledge base useless.

### Not entailed is not the same as false
$KB\not\models\alpha$ only says that some model of $KB$ makes $\alpha$ false. It may happen that $KB\not\models\alpha$ and $KB\not\models\neg\alpha$: the knowledge base does not decide $\alpha$.

## Examples
$KB=\{p\to q,\ q\to r,\ p\}$. The only model is $p=q=r=$ T, so $KB\models r$ and $KB\models q\land r$.

Drop $p$. The models of $\{p\to q,q\to r\}$ are TTT, FTT, FFT and FFF (in the order $p,q,r$). Now $r$ is not entailed (FFF), $\neg r$ is not entailed (TTT), but $p\to r$ still is, as the deduction theorem predicts.

## See also
[[Propositional Logic]], [[Truth Table]], [[Logical Equivalence]], [[Rules of Inference]], [[Resolution Refutation]], [[First-Order Logic]], [[Knowledge-Based Agent]]
