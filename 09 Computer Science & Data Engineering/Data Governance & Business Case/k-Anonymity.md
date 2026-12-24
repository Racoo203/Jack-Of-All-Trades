---
title: "k-Anonymity"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "Sweeney, k-Anonymity: A Model for Protecting Privacy (2002); Machanavajjhala et al., l-Diversity (2007)"
tags: [data-governance, privacy, anonymization]
---
## Definition
Let $Q$ be the **quasi-identifiers** of a table: columns that do not identify alone and that someone could know from another source (age, sex, postcode). The table is **$k$-anonymous** if each combination of values of $Q$ that appears in it appears in at least $k$ rows.

The rows with the same combination form an **equivalence class**. Each person is hidden among at least $k-1$ others.

## Properties
### What it guarantees
If someone knows the quasi-identifiers of a person and that they are in the table, and has no more information, the probability of picking their row is at most $1/k$.

### How it is achieved
- **Generalise**: age 34 → 30-39; postcode 64849 → 648xx.
- **Suppress** the rows that remain alone.

Both lose detail. Finding the table that loses the least is NP-hard in general ([[NP-Hardness]]), so heuristics are used.

### More columns, fewer coincidences
If the quasi-identifiers can take $M$ combinations and there are $n$ rows spread uniformly, each class has $n/M$ rows on average. $M$ is a product: 80 ages × 2 sexes × 1000 postcodes = 160,000. With 100,000 people most are nearly alone. That is why tables with many columns can hardly be anonymised without destroying them.

### What it does not guarantee
- **Homogeneity.** If the 5 people of a class have the same diagnosis, it is not necessary to know which row is whose. **$l$-diversity** requires at least $l$ distinct sensitive values in each class.
- **Previous knowledge.** Knowing that someone does not have one of the two diagnoses of their class reveals the other.
- **Several publications.** Two tables, each $k$-anonymous, can be crossed and leave one candidate.

No version solves the last one, because the guarantee is a property of *one table*. [[Differential Privacy]] puts it on the *process*, and it does resist combination.

## Examples
Published table with $Q=\{\text{age},\text{postcode}\}$:

| Age | Postcode | Injury |
|---|---|---|
| 20-29 | 648xx | knee |
| 20-29 | 648xx | back |
| 20-29 | 648xx | knee |
| 30-39 | 641xx | shoulder |
| 30-39 | 641xx | shoulder |

The classes have 3 and 2 rows, so it is 2-anonymous. In the second, both have a shoulder injury: whoever knows that a neighbour aged 35 with postcode 64100 is in the table knows their injury. It is 1-diverse, that is, not diverse.

```python
def k_anonymity(df, quasi):
    return df.groupby(quasi, dropna=False).size().min()

def l_diversity(df, quasi, sensitive):
    return df.groupby(quasi, dropna=False)[sensitive].nunique().min()
```
They give 2 and 1.

## See also
[[Differential Privacy]], [[Sensitive Data Classification]], [[Data Protection Techniques]], [[Data Ethics and Privacy]], [[NP-Hardness]], [[Internet Anonymity]]
