---
title: "Unification"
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
tags: [knowledge-based-systems, logic, first-order-logic, inference]
---
## Definition
A **substitution** $\theta=\{x_1/t_1,\dots,x_n/t_n\}$ replaces each variable $x_i$ by the term $t_i$, all at once. $\alpha\theta$ denotes the result.

A **unifier** of two expressions $\alpha,\beta$ is a substitution with $\alpha\theta=\beta\theta$. It is a **most general unifier (MGU)** if every other unifier is a further specialisation of it: for each unifier $\sigma$ there is $\lambda$ with $\sigma=\theta\lambda$ (first $\theta$, then $\lambda$). **Unification** is finding an MGU or reporting that none exists.

**Algorithm.** Keep a list of equations, starting with $\alpha=\beta$, and an empty $\theta$. While equations remain, take one:
1. **Identical terms:** discard it.
2. **Variable $x$ and term $t$:** if $x$ occurs in $t$, fail (**occurs check**). Otherwise replace $x$ by $t$ everywhere, in the equations and in $\theta$, and add $x/t$ to $\theta$.
3. **$f(s_1,\dots,s_n)$ and $f(t_1,\dots,t_n)$:** replace by $s_1=t_1,\dots,s_n=t_n$.
4. **Different symbols or different number of arguments:** fail.

Predicates are treated like function symbols in step 3, and constants like functions with no arguments.

## Properties
### Why it matters
[[First-Order Logic]] rules must be matched against facts. Without unification one would have to try every instance of every rule. With it, **generalised modus ponens** does the matching directly: from $p_1',\dots,p_n'$ and $(p_1\land\dots\land p_n)\to q$, with $p_i'\theta=p_i\theta$ for all $i$, infer $q\theta$. [[Resolution Refutation]], [[Forward Chaining]], [[Backward Chaining]] and [[Prolog]] are all built on it.

### It terminates
Step 2 removes one variable from the remaining equations permanently, so it happens finitely often. Between two uses of step 2, steps 1 and 3 reduce the total number of symbols in the equations. $\square$

### The result is most general
*Sketch.* Each step preserves the set of unifiers of the system. This is clear for steps 1, 3 and 4. For step 2, any unifier $\sigma$ satisfies $x\sigma=t\sigma$, so replacing $x$ by $t$ changes nothing under $\sigma$. At the end the system reads $x_i=t_i$ with no $x_i$ inside any $t_j$, so $\theta=\{x_i/t_i\}$ is a unifier, and any unifier $\sigma$ satisfies $\sigma=\theta\sigma$. Hence $\theta$ is an MGU. It is unique up to renaming variables. $\square$

### The occurs check
$x$ and $f(x)$ have no unifier, since $t=f(t)$ has no finite solution. Skipping the check is unsound: it would let $\forall x\,R(x,F(x))$ prove $\exists y\,R(y,y)$. Most [[Prolog]] systems skip it by default for speed and offer `unify_with_occurs_check/2` when it is needed.

### Standardising apart
Variables in different clauses are unrelated even if they share a name. Rename them before unifying, or valid matches will fail (second example below).

### Cost
The simple algorithm can take exponential time because terms may double in size at each substitution. Representations that share subterms bring it down to linear time.

## Examples
| $\alpha$ | $\beta$ | MGU |
|---|---|---|
| $\mathit{Knows}(\mathit{John},x)$ | $\mathit{Knows}(\mathit{John},\mathit{Jane})$ | $\{x/\mathit{Jane}\}$ |
| $\mathit{Knows}(\mathit{John},x)$ | $\mathit{Knows}(x,\mathit{Bill})$ | fails: $x$ cannot be both |
| $\mathit{Knows}(\mathit{John},x)$ | $\mathit{Knows}(y,\mathit{Mother}(y))$ | $\{y/\mathit{John},\,x/\mathit{Mother}(\mathit{John})\}$ |
| $P(x,f(x))$ | $P(y,y)$ | fails: occurs check |

After renaming the second row to $\mathit{Knows}(z,\mathit{Bill})$, the MGU is $\{z/\mathit{John},x/\mathit{Bill}\}$.

**MGU versus a specific unifier.** For $\mathit{Knows}(\mathit{John},x)$ and $\mathit{Knows}(y,z)$ the MGU is $\{y/\mathit{John},x/z\}$. The substitution $\{y/\mathit{John},x/\mathit{John},z/\mathit{John}\}$ also unifies them but commits to more than necessary.

## See also
[[First-Order Logic]], [[Resolution Refutation]], [[Backward Chaining]], [[Prolog]], [[Skolemization]]
