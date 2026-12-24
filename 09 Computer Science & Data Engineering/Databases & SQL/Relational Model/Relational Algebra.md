---
title: "Relational Algebra"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
unit: "Relational Model"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Codd, A Relational Model of Data for Large Shared Data Banks, CACM 13(6), 1970; Silberschatz, Korth & Sudarshan, Database System Concepts, ch. 2 and 16"
tags: [databases-sql, relational-model, query-optimization]
---
## Definition
**Relational algebra** is a set of operations that take relations and return relations. Since the result is again a relation, operations can be nested, and any nesting is a query. [[SQL]] queries are translated into it before they are run.

For relations $R$ and $S$ with attribute sets $A$ and $B$:

| Operation | Notation | SQL |
|---|---|---|
| selection | $\sigma_\theta(R)=\{t\in R:\theta(t)\}$ | `WHERE` |
| projection | $\pi_X(R)=\{t[X]:t\in R\}$ | `SELECT DISTINCT` columns |
| product | $R\times S$ | `CROSS JOIN` |
| union, difference | $R\cup S,\ R\setminus S$ | `UNION`, `EXCEPT` |
| renaming | $\rho_{T}(R)$ | `AS` |

These are enough to build the rest.

## Properties
### Derived operations
- **Theta join:** $R\bowtie_\theta S=\sigma_\theta(R\times S)$.
- **Natural join:** equality on the common attributes, which are kept once.
- **Intersection:** $R\cap S=R\setminus(R\setminus S)$.
- **Semijoin:** $R\ltimes S=\pi_A(R\bowtie S)$, the rows of $R$ with a match. SQL writes it with `EXISTS` or `IN`.
- **Antijoin:** $R\setminus(R\ltimes S)$, the rows of $R$ without a match.
- **Division:** the $x$ related to *every* element of $S$,
$$
R\div S=\pi_X(R)\setminus\pi_X\big((\pi_X(R)\times S)\setminus R\big).
$$

The division formula reads inside out: build all pairs that should exist, remove those that do, and what remains marks the $x$ that miss something.

### Equivalences used by the optimiser
1. $\sigma_{\theta\wedge\phi}(R)=\sigma_\theta(\sigma_\phi(R))$, and the order can be swapped.
2. $R\bowtie S=S\bowtie R$ and $(R\bowtie S)\bowtie T=R\bowtie(S\bowtie T)$, up to column order.
3. **Pushing selections:** if $\theta$ uses only attributes of $R$, then $\sigma_\theta(R\bowtie S)=\sigma_\theta(R)\bowtie S$.

*Proof of 3.* A row $t$ is in the left side iff $t[A]\in R$, $t[B]\in S$ and $\theta(t)$. Since $\theta$ reads only $A$, $\theta(t)=\theta(t[A])$. The condition is then $t[A]\in\sigma_\theta(R)$ and $t[B]\in S$, which is membership in the right side. $\blacksquare$

Filtering before joining makes the intermediate tables smaller. The optimiser applies this automatically, which is why the written order of a query says little about how it runs.

> [!warning]
> Rule 3 fails for the optional side of an outer join. Filtering the right table before a left join keeps the unmatched left rows, while filtering after it removes them (see [[SQL Joins]]).

### Relational algebra and logic
Selection conditions are formulas of [[Propositional Logic]] over the columns. Codd's theorem states that relational algebra has the same power as the safe formulas of [[First-Order Logic]] over relations: whatever one can ask, the other can too.

### What it cannot express
- **Aggregates** such as sums and counts need the extended operator $\gamma$.
- **Transitive closure**, such as "all managers above this person at any depth", needs recursion (see [[Common Table Expression]]).
- SQL works with multisets and `NULL`, so some set identities fail there. For example, $\pi_X$ in SQL keeps duplicates unless `DISTINCT` is written.

## Examples
Let enrolled(student, course) be

| student | course |
|---|---|
| Ana | SQL |
| Ana | ML |
| Luis | SQL |
| Eva | ML |
| Eva | SQL |

and required(course) be {SQL, ML}. Who has every required course?
1. $\pi_{student}\times$ required has $3\cdot2=6$ pairs.
2. Removing those in enrolled leaves (Luis, ML).
3. Students in that remainder: {Luis}. The division is {Ana, Eva}.

```sql
SELECT DISTINCT e.student
FROM enrolled e
WHERE NOT EXISTS (
    SELECT 1 FROM required r
    WHERE NOT EXISTS (
        SELECT 1 FROM enrolled x
        WHERE x.student = e.student AND x.course = r.course));
```
The double negation is the logical identity $\forall r\,P(r)\equiv\neg\exists r\,\neg P(r)$ from [[Quantifiers]].

## See also
[[Relational Database]], [[SQL]], [[SQL Joins]], [[Database Normalization]], [[Quantifiers]], [[Power Set and Cartesian Product]], [[Set Operations]]
