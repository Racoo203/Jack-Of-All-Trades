---
title: "Tableau"
domain: "Computer Science & Data Engineering"
course: "Databases & SQL"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Databases & SQL, SQL & Tableau"
unit: "Reporting"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B deck 08, SQL & Tableau; course files tableau_tasks.sql and task1.csv"
tags: [databases-sql, data-visualization, tableau]
---
## Definition
**Tableau** is a tool for building charts and dashboards by dragging fields instead of writing code. **Tableau Public** is the free version. Its workbooks are saved to a public website, so it is not for confidential data.

The course uses it as the last step of a workflow:
1. receive a business question;
2. write the [[SQL]] query that answers it;
3. export the result as a CSV file;
4. build the visualisation.

## Properties
### Vocabulary
| Term | Meaning |
|---|---|
| dimension | a field that splits the data: year, gender, department |
| measure | a number to aggregate: count, salary |
| shelf (Columns, Rows) | the axes |
| Marks | colour, size, label, detail, tooltip |
| filter | which rows enter; it can be shown to the reader |
| worksheet, dashboard | one chart; several on one page |

Tableau writes a `GROUP BY` for the user: dimensions are the grouping columns, and measures are inside an aggregate, `SUM` by default (see [[SQL Aggregate Functions]]).

### Choose the chart before the query
Sketch the chart first. Its axes and colours are the columns the query must return.

| Question | Chart |
|---|---|
| parts of a total over years | stacked bars |
| two groups over time | lines, or areas for the size |
| one value per category | bars |

### The default SUM is often wrong
In the course's third task Tableau adds the average salaries of all departments, and the measure has to be changed to average. That average of averages gives every department the same weight, whatever its size. To get the real mean, export `SUM(salary)` and `COUNT(*)` and divide them in a calculated field.

### Table calculations
**Running total** and **percent of total** are computed on the chart, not in the data. The direction matters. For the share of each gender *within a year*, the percentage must be computed down each bar, and not across the whole table. In SQL these are [[SQL Window Functions]].

### Joiners are not employees
The first task asks for the number of employees **working** each year. Its query counts the rows of `dept_emp` by the year of `from_date`, which is the number of assignments that **start** that year. The deck notes this and fixes it with a running total. <!-- ADDED: canonical, not in source notes -->

> [!warning]
> A running total of starts never subtracts the people who leave, and it counts twice anyone who changes department. It is an upper bound and not the headcount.

On the public employees database, at the end of 2002 the running total gives 331,603, while 240,124 people had an assignment in force. That is 38% too many. The headcount needs both dates:
```sql
SELECT COUNT(DISTINCT emp_no) AS active
FROM dept_emp
WHERE from_date <= '2002-12-31' AND to_date > '2002-12-31';
```

### Reading the chart
- A bar chart must start at zero, since length carries the value.
- A gap between two averages is not an explanation. If men and women have different jobs or seniority, the difference may shrink or reverse inside each group.
- Give the title the conclusion, and say what is counted: people, contracts or assignments.

## Examples
**The four tasks of the module**

| Task | Query | Chart |
|---|---|---|
| 1. Gender breakdown by year since 1990 | count by year and gender | stacked bars, running total |
| 2. Active managers by gender, department and year | `CROSS JOIN` of years and managers with a flag ([[SQL CASE Expression]]) | areas, with a department filter |
| 3. Average salary by gender until 2002 | `AVG` by department, gender and year ([[SQL Joins]]) | lines, with a filter |
| 4. Average salary by gender and department within a range | [[Stored Procedure]] with two limits | bars |

The four charts go on one dashboard, where a filter can act on several at once.

**Check of task 1.** The course file has 8,134 men and 5,470 women starting in 1990. Adding all the years to 2002 gives 90,076 men and 59,579 women, 149,655 in total, with 39.8% women. This is the "nearly 150K" of the deck's final chart. The deck calls the growth constant, but the yearly starts fall from 15,275 in 1999 to 3,183 in 2000.

## See also
[[Exploratory Data Analysis]], [[SQL Aggregate Functions]], [[SQL CASE Expression]], [[Stored Procedure]], [[Descriptive, Predictive and Prescriptive Analytics]]
