---
subject: Databases & SQL
type: MOC
course_code: MA3001B
course_name_es: "Desarrollo de proyectos de ingeniería matemática - Módulo Bases de Datos y SQL"
domain: Computer Science & Data Engineering
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - databases-sql
  - final-semester
---
## Where the notes live
The notes are filed by concept under `09 Computer Science & Data Engineering/Databases & SQL/`, and [[Scrum]] is in `Software Engineering/`. This page is the index of the module. The class as a whole is indexed in [[MOC - Final Semester Data Science Modules]].

```base
views:
  - type: table
    name: "Databases & SQL notes"
    filters:
      and:
        - 'note.course == "Databases & SQL"'
    groupBy:
      property: note.unit
      direction: ASC
    order:
      - file.name
      - note.status
      - note.course_unit
```

## Concept narrative
A relational database stores each fact once, in tables linked by keys. SQL puts the facts back together: a query joins tables, filters rows, groups them and computes new columns. Everything else in the module makes that easier to write (subqueries, CTEs), more expressive (window functions, `CASE`), reusable (views, procedures, functions) or visible to others (Tableau).

One idea returns in almost every note: **know what one row means**. Employees, contracts and assignments are different counts, and most wrong answers in the exercises come from mixing them.

The slides are in Spanish and use MySQL with the public `employees` sample database. The figures quoted in the notes were computed on that database with MySQL 8.0, except where the course's own files are named.

## Concept map
### Relational model
- [[Relational Database]]: tables, schema, DBMS, relational and NoSQL.
- [[Primary Key]]: superkey, candidate key, unique key; surrogate keys.
- [[Foreign Key]]: referential integrity; `ON DELETE CASCADE` goes from parent to child.
- [[Entity-Relationship Diagram]]: cardinality; from diagram to tables; the course schema.
- [[Database Normalization]]: $X\to Y$; 1NF to BCNF; lossless decomposition.
- [[SQL Data Types]]: `CHAR`, `VARCHAR`, `ENUM`; `DECIMAL` and not `FLOAT` for money.
- [[SQL Constraints]]: `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT`.
- [[Relational Algebra]] (not taught): $\sigma,\pi,\times,\bowtie$, division.
- [[Database Index]] (not taught): B+ tree, leftmost prefix, covering index.

### SQL queries
- [[SQL]]: sublanguages, CRUD.
- [[SELECT Statement]]: written and logical order; `NULL` and three-valued logic.
- [[SQL Aggregate Functions]]: `GROUP BY`; `WHERE` and `HAVING`.
- [[SQL Joins]]: $\sum_k a_kb_k$ rows; anti-join; matching periods.
- [[SQL Subquery]]: `IN`, `EXISTS`; the `NOT IN` trap.
- [[SQL CASE Expression]]: conditional columns and counts.
- [[SQL Window Functions]]: `ROW_NUMBER`, `RANK`, `DENSE_RANK`; running totals.
- [[Common Table Expression]]: `WITH`; recursion.

### Database programming
- [[SQL View]]: a stored query; when it can be updated.
- [[Stored Procedure]]: `IN` and `OUT` parameters, `DELIMITER`, `CALL`.
- [[SQL User-Defined Function]]: one value, usable in a `SELECT`.
- [[Database Transaction]] (not taught): ACID, isolation, lost update.

### Project and reporting
- [[Tableau]]: from the query to the dashboard; the four tasks.
- [[Scrum]]: roles, artefacts, events.

## Key dependency chains
```
Relational Database -> Primary Key -> Foreign Key -> Entity-Relationship Diagram
        |                   |                |
        |                   |                +-> SQL Joins
        |                   +-> Database Normalization
        +-> SQL Data Types -> SQL Constraints

SELECT Statement -> SQL Aggregate Functions -> SQL Window Functions
        |                                             ^
        +-> SQL Subquery -> Common Table Expression --+
                  |
                  +-> SQL View -> Stored Procedure / SQL User-Defined Function

SQL query -> CSV -> Tableau
```

## Exam focus
No exam was found. The module was assessed with a project on the employees database, where each section needs commented SQL and a short written analysis. The exercises in the slides ask to:
- find the unique and foreign keys of a schema and draw its diagram;
- join two, three or more tables and choose the shared column;
- select managers hired in a period with a subquery;
- classify raises with `CASE`;
- rank contracts inside each department with a window function;
- compare each contract with the overall average using a CTE;
- create a view, a procedure with an `OUT` parameter and a function;
- turn four business questions into a dashboard, and report the work as Scrum sprints.

For interviews, the frequent questions are the top row per group, `WHERE` against `HAVING`, `RANK` against `DENSE_RANK`, rows without a match, `NOT IN` with `NULL`, and why a query does not use an index.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Base de datos relacional, esquema | [[Relational Database]] |
| Llave primaria, llave única | [[Primary Key]] |
| Llave foránea, integridad referencial | [[Foreign Key]] |
| Diagrama entidad-relación, esquema relacional | [[Entity-Relationship Diagram]] |
| Tipos de datos: precisión, escala | [[SQL Data Types]] |
| Restricciones | [[SQL Constraints]] |
| Consulta, sentencia, cláusula | [[SELECT Statement]] |
| Funciones de agregación | [[SQL Aggregate Functions]] |
| Uniones de tablas | [[SQL Joins]] |
| Subconsulta anidada | [[SQL Subquery]] |
| Funciones de ventana, partición | [[SQL Window Functions]] |
| Expresión de tabla común | [[Common Table Expression]] |
| Vista, tabla virtual, tablas base | [[SQL View]] |
| Rutina almacenada, procedimiento almacenado | [[Stored Procedure]] |
| Función definida por el usuario | [[SQL User-Defined Function]] |
| Tablero | [[Tableau]] |

## Open questions
- [ ] Normalization is named in the module's purpose but has no slides. Was it taught? The note is general knowledge.
- [ ] The Scrum assignment links a report template in Notion, which was not read.
- [ ] The class copy of the `employees` database (Dropbox) and `employees_mod` were not loaded. Results in the notes come from the public MySQL version, and the slides show a smaller count in the CTE example.
- [ ] Task 3 of the course script joins salaries to departments without matching the dates. Was the dashboard delivered with those averages? See [[SQL Joins]].
