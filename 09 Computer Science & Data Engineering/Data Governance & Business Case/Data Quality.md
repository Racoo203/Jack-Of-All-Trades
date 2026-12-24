---
title: "Data Quality"
domain: "Computer Science & Data Engineering"
course: "Data Governance & Business Case"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Data Governance, Calidad de Datos"
level: BSc
status: drafted
confidence: 0
source: canonical
source_ref: "DAMA International, DAMA-DMBOK (2nd ed.)"
tags: [data-governance, data-quality]
---
## Definition
**Data quality** is the degree to which data serve the use they will have. It is not a property of the data alone: an address with the wrong postcode is good enough to count customers by city, and not to send a parcel.

| Dimension | Question | Example of rule |
|---|---|---|
| Completeness | is anything missing? | `email` present in at least 95% |
| Validity | does it respect the format and range? | $14\le$ `age` $\le110$ |
| Uniqueness | is each thing there once? | no two members with the same official id |
| Consistency | do two places say the same? | total = sum of the lines |
| Integrity | do the references exist? | every payment has a member ([[Foreign Key]]) |
| Timeliness | is it recent enough? | loaded before 6:00 |
| Accuracy | is it *true*? | the address is where the person lives |

## Properties
### Valid is not accurate
All the dimensions except accuracy can be checked by looking only at the data. Accuracy needs a comparison with reality: calling, visiting, or consulting a trusted source. An age of 35 passes every rule and may be false.

### Anatomy of a rule
A useful rule has: the data and the condition; a **threshold**; what happens if it fails (**stop** the load, **set apart** the bad rows, or only **warn**); and who receives the notice. Rules come from two places: what the business knows, and what [[Data Profiling]] reveals.

Stop only for what makes the result wrong. If everything stops the process, someone ends up disabling the rules.

### Errors add up across fields
If a record has $m$ fields and each one is right with probability $p$, independently, the whole record is right with probability $p^m$. With $p=0.99$ and $m=10$, that is 0.904: one record in ten has some error.

### Estimating accuracy with a sample
Check $n$ random records by hand. With $x$ errors, $\hat p=x/n$ and a [[Confidence Interval]] follows. If there are **no** errors, the interval is not zero: the largest $p$ compatible at 95% satisfies $(1-p)^n=0.05$, so
$$
p=1-0.05^{1/n}\approx\frac{-\ln 0.05}{n}\approx\frac{3}{n}.
$$
This is the **rule of three**. Zero errors in 100 records allows an error rate up to 3%.

### Correct as early as possible
A validation on the form costs one line of code. The same error found in a report has already passed through tables, models and decisions, and has to be corrected in all of them.

### In machine learning
- Errors in the *target* put a ceiling on the measured performance. If 5% of the labels are wrong at random, a perfect binary classifier shows 95% accuracy.
- Errors that differ between groups produce bias ([[Algorithmic Bias]]).
- The same rules must run in production, because quality also decays ([[Data Drift and Model Monitoring]]).

## Examples
Rules in SQL. Each query returns the rows that *break* the rule, so an empty result means success:
```sql
-- integrity: payments without a member
SELECT p.payment_id
FROM payments p LEFT JOIN members m ON m.member_id = p.member_id
WHERE m.member_id IS NULL;

-- uniqueness
SELECT official_id, COUNT(*) AS times
FROM members
WHERE official_id IS NOT NULL
GROUP BY official_id
HAVING COUNT(*) > 1;

-- consistency between dates
SELECT member_id FROM members WHERE cancel_date < join_date;
```

## See also
[[Data Profiling]], [[Data Wrangling]], [[Data Governance]], [[SQL Constraints]], [[Missing Data Handling]], [[Data Ingestion for Machine Learning]], [[Confidence Interval]]
