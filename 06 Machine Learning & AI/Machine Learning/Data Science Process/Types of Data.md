---
title: "Types of Data"
domain: "Machine Learning & AI"
course: "Machine Learning"
course_code: "TC2004B"
course_name: "Data Science Analysis"
course_unit: "Modulo 1 - Introduccion a la ciencia de datos"
unit: "Data Science Process"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2004B M1 slides (introduction, data types); Sharda, Delen and Turban, Business Intelligence, Analytics, and Data Science, ch. 1-2"
tags: [data-science-analysis, data-science-process]
---

## Definition
Data are recorded facts from observations, measurements or experiments: numbers, text, images, sound. Two classifications matter for analysis.

**By structure**
- **Structured**: fixed schema, rows and columns, as in relational databases and spreadsheets.
- **Semi-structured**: self-describing tags but no rigid schema, as in JSON, XML and logs.
- **Unstructured**: no predefined model, as in free text, images, audio and video.

**By measurement scale (for a single variable)**
- **Categorical nominal**: labels with no order (colour, country).
- **Categorical ordinal**: ordered labels with unequal or unknown gaps (low, medium, high; a Likert item).
- **Numerical discrete**: countable values (number of purchases).
- **Numerical continuous**: any value in an interval (temperature, income).

## Properties
### What each scale allows
| Scale | Meaningful operations | Typical summaries |
|---|---|---|
| Nominal | equality | mode, frequencies |
| Ordinal | order | median, percentiles |
| Discrete or continuous | differences, ratios (on a ratio scale) | mean, standard deviation |

The scale decides which preparation and models are valid. Nominal variables need [[Categorical Encoding]] before most models. Ordinal codes should keep their order. Numerical features usually need [[Data Scaling and Standardization]] for distance-based models such as [[k-Nearest Neighbors]].

### Types of analytics
What the data are used for (descriptive, predictive or prescriptive analytics) is covered in [[Descriptive, Predictive and Prescriptive Analytics]].

### Data sources in an organisation
- Transactional systems (TPS).
- ERP, which integrates departments over a common database.
- CRM for customers and SCM for suppliers.
- External sources: the web, social media, sensors (IoT) and APIs.
- Storage can be a [[Relational Database|relational database]] ([[SQL]]), a NoSQL store, or files (CSV, JSON).

### Python data types (M1 slides)
Within code, the slides review Python's own types: numbers, booleans, strings, lists and dictionaries. A pitfall they highlight: `"2" + "2"` concatenates to `"22"`, so numbers read as text must be converted before any arithmetic. A `pandas` column with dtype `object` usually signals this (see [[Pandas DataFrames]]).

## Examples
A customer table with columns `region` (nominal), `satisfaction` 1-5 (ordinal), `orders` (discrete), `annual_spend` (continuous) and `last_review` (unstructured text). A JSON export of the same table is semi-structured.

## See also
[[CRISP-DM]], [[Categorical Encoding]], [[Exploratory Data Analysis]], [[Pandas DataFrames]], [[Big Data]], [[Alternative Data]]
