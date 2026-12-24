---
title: "Resolution Refutation"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 4.1 - Razonamiento en Logica de Primer Orden y Prolog"
unit: "Automated Inference"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2033 Actividad 4.1 (Colonel West); Russell & Norvig, AIMA 4e, ch. 7 and 9"
tags: [knowledge-based-systems, inference, resolution, first-order-logic]
---
## Definition
**Resolution** is a single inference rule on clauses. In propositional form, for an atom $p$:
$$
\frac{p\lor A\qquad \neg p\lor B}{A\lor B}
$$
where $A,B$ are the remaining literals (possibly none), and repeated literals in the result are merged. The conclusion is the **resolvent**.

In first-order form, two clauses with no variables in common are resolved on literals $\ell_1$ and $\neg\ell_2$ whose atoms have most general unifier $\theta$ (see [[Unification]]):
$$
\frac{\ell_1\lor A\qquad \neg\ell_2\lor B}{(A\lor B)\theta},\qquad \ell_1\theta=\ell_2\theta.
$$
Merging becomes **factoring**: two literals of one clause that unify may be collapsed into one.

**Resolution refutation** decides whether $KB\models\alpha$:
1. Negate the goal and add it: $KB\land\neg\alpha$.
2. Convert everything to [[Conjunctive Normal Form]] (using [[Skolemization]] for first-order sentences).
3. Resolve pairs of clauses and add the resolvents.
4. If the **empty clause** $\square$ appears, $KB\models\alpha$. If no new clause can be produced, $KB\not\models\alpha$.

This is *reductio ad absurdum* made mechanical.

## Properties
### Soundness
*Proof.* Let $m$ satisfy $p\lor A$ and $\neg p\lor B$. If $p$ is true in $m$, then $B$ is true; otherwise $A$ is. So $A\lor B$ is true. In the first-order case, both clauses are universally quantified, so their instances under $\theta$ hold and the same argument applies. If $\square$ is derived, then no model satisfies $KB\land\neg\alpha$, since $\square$ is never true. By the refutation property of [[Logical Entailment]], $KB\models\alpha$. $\square$

### Completeness for propositional logic (ground resolution theorem)
If a finite set $S$ of clauses is unsatisfiable, then $\square$ is in its **resolution closure** $RC(S)$, the set of all clauses derivable from $S$.

*Proof.* We show the contrapositive. Suppose $\square\notin RC(S)$. Let $p_1,\dots,p_k$ be the atoms and assign them in order: at step $i$, set $p_i$ to **false** if some clause in $RC(S)$ contains $\neg p_i$ and all its other literals are already false under the values of $p_1,\dots,p_{i-1}$; otherwise set $p_i$ to **true**.

Claim: this satisfies every clause of $RC(S)$, hence $S$. If not, take the first step $i$ at which some clause $C\in RC(S)$ becomes entirely false. Before step $i$ all literals of $C$ except those on $p_i$ were false, and $C$ is not a tautology, so $C$ is $p_i\lor(\text{false})$ or $\neg p_i\lor(\text{false})$.
- If $C=\neg p_i\lor(\text{false})$, the rule sets $p_i$ to false and $C$ is true: contradiction.
- If $C=p_i\lor(\text{false})$ is false, then $p_i$ was set to false, so $RC(S)$ also contains some $\neg p_i\lor(\text{false})$. The resolvent of the two is in $RC(S)$ and was already entirely false before step $i$. Either it is $\square$, or it contradicts the choice of $i$ as the first failure. $\square$

There are finitely many clauses over $k$ atoms, so the closure is finite and the procedure always terminates in the propositional case.

### Completeness for first-order logic
Resolution with factoring is **refutation-complete**: if $S$ is unsatisfiable, $\square$ is derivable. The argument has three parts: by Herbrand's theorem some finite set of ground instances of $S$ is unsatisfiable; by the theorem above, ground resolution refutes it; and by the **lifting lemma** each ground step is an instance of a first-order step. If $S$ is satisfiable, however, the search may never stop, as expected from semidecidability in [[First-Order Logic]].

"Refutation-complete" does not mean that every consequence is generated. From $p$ alone resolution never produces $p\lor q$, but it does refute $p\land\neg(p\lor q)$.

### Search strategies

| Strategy | Idea | Complete? |
|---|---|---|
| Unit preference | resolve with one-literal clauses first, so results get shorter | yes, as a preference |
| Set of support | always use a clause descended from the negated goal | yes, if the other clauses are satisfiable |
| Input resolution | one parent is always an original clause | for Horn clauses only |
| Subsumption | delete clauses that are more specific than another | yes |

Input resolution on [[Horn Clause|Horn clauses]] is what [[Backward Chaining]] and [[Prolog]] do.

## Examples
**Colonel West.** *It is a crime for an American to sell weapons to hostile nations. Nono, an enemy of America, has some missiles, and all of them were sold to it by Colonel West, who is American. Prove that West is a criminal.*

"Nono has some missiles" is $\exists x\,(\mathit{Owns}(\mathit{Nono},x)\land\mathit{Missile}(x))$. Skolemizing introduces the constant $M_1$. The clauses are:

1. $\neg\mathit{American}(x)\lor\neg\mathit{Weapon}(y)\lor\neg\mathit{Sells}(x,y,z)\lor\neg\mathit{Hostile}(z)\lor\mathit{Criminal}(x)$
2. $\neg\mathit{Missile}(x)\lor\neg\mathit{Owns}(\mathit{Nono},x)\lor\mathit{Sells}(\mathit{West},x,\mathit{Nono})$
3. $\neg\mathit{Enemy}(x,\mathit{America})\lor\mathit{Hostile}(x)$
4. $\neg\mathit{Missile}(x)\lor\mathit{Weapon}(x)$
5. $\mathit{Owns}(\mathit{Nono},M_1)$
6. $\mathit{Missile}(M_1)$
7. $\mathit{American}(\mathit{West})$
8. $\mathit{Enemy}(\mathit{Nono},\mathit{America})$
9. $\neg\mathit{Criminal}(\mathit{West})$ (negated goal)

Clauses 3 and 4 are background knowledge that the story leaves implicit.

| Step | Resolve | Substitution | Resolvent |
|---|---|---|---|
| 10 | 9, 1 | $\{x/\mathit{West}\}$ | $\neg\mathit{American}(\mathit{West})\lor\neg\mathit{Weapon}(y)\lor\neg\mathit{Sells}(\mathit{West},y,z)\lor\neg\mathit{Hostile}(z)$ |
| 11 | 10, 7 | none | $\neg\mathit{Weapon}(y)\lor\neg\mathit{Sells}(\mathit{West},y,z)\lor\neg\mathit{Hostile}(z)$ |
| 12 | 11, 4 | $\{x/y\}$ | $\neg\mathit{Missile}(y)\lor\neg\mathit{Sells}(\mathit{West},y,z)\lor\neg\mathit{Hostile}(z)$ |
| 13 | 12, 6 | $\{y/M_1\}$ | $\neg\mathit{Sells}(\mathit{West},M_1,z)\lor\neg\mathit{Hostile}(z)$ |
| 14 | 13, 2 | $\{x/M_1,z/\mathit{Nono}\}$ | $\neg\mathit{Missile}(M_1)\lor\neg\mathit{Owns}(\mathit{Nono},M_1)\lor\neg\mathit{Hostile}(\mathit{Nono})$ |
| 15 | 14, 6 | none | $\neg\mathit{Owns}(\mathit{Nono},M_1)\lor\neg\mathit{Hostile}(\mathit{Nono})$ |
| 16 | 15, 5 | none | $\neg\mathit{Hostile}(\mathit{Nono})$ |
| 17 | 16, 3 | $\{x/\mathit{Nono}\}$ | $\neg\mathit{Enemy}(\mathit{Nono},\mathit{America})$ |
| 18 | 17, 8 | none | $\square$ |

The empty clause appears, so West is a criminal. Every step resolves the latest clause against an original one: a single chain from the goal, exactly the search that the [[Prolog]] version performs.

## See also
[[Conjunctive Normal Form]], [[Skolemization]], [[Unification]], [[Logical Entailment]], [[Horn Clause]], [[Backward Chaining]], [[Prolog]]
