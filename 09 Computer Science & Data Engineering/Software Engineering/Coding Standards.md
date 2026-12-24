---
title: "Coding Standards"
domain: "Computer Science & Data Engineering"
course: "Software Engineering"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Structured programming in compiled languages"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "Tec de Monterrey, Estándar de codificación (Dec 2018), used in TC1033"
tags: [software-engineering, code-quality]
---
## Definition
A **coding standard** is a set of agreements about how code is written: names, layout and comments. It does not change what the program does. It lets a person read code written by somebody else without learning a new style each time, and leaves in the version history only the changes that matter.

## Properties
### The standard of the course
| Element | Rule | Example |
|---|---|---|
| Variables and functions | `camelCase`, descriptive | `averageRating` |
| Constants | capitals with underscores | `MAX_EPISODES` |
| Classes | `PascalCase`, singular | `BankAccount` |
| Characters | no accents and no ñ | `anio` |
| Layout | one statement per line; a space between the parts | `x = a + b;` |
| Braces | open on the same line as the header, close aligned with it | |
| Decimals | a digit on each side of the point | `0.5`, not `.5` |
| Variables | always with an initial value, and none unused | `int sum = 0;` |
| Functions | one task, done completely | |
| Loops | no `break` or `continue` | |

### Comments
Each file begins with a short description, author and date. Before each function goes its purpose, its parameters and its result. Inside, a comment explains *why*, because the code already says *what*. Unused code is deleted, not commented out; [[Git and GitHub Workflow|Git]] remembers it.

### What is convention and what is not
<!-- ADDED: canonical, not in source notes -->
Other languages and companies have other rules: Python uses `snake_case` for functions (PEP 8). Some rules are debated. Many guides accept an early `break` when it is clearer than an extra flag, and prefer omitting the author and date, which version control already records. Within a project, consistency matters more than which style is chosen.

Rules such as "always with an initial value" are different: they prevent real errors, see [[C++ Types and Expressions]].

### Let a tool do it
<!-- ADDED: canonical, not in source notes -->
A *formatter* (`clang-format`, `black`) applies the layout and ends the discussion. A *linter* (`clang-tidy`, `ruff`) looks for suspicious patterns. Both can run before each commit.

## Examples
The same function before and after:
```cpp
double f(double a[],int n){double s;for(int i=0;i<=n;i++)s=s+a[i];return s/n;}
```
```cpp
// Returns the mean of the first n values. Requires n > 0.
double mean(const double values[], int n) {
    double sum = 0.0;

    for (int i = 0; i < n; i++) {
        sum += values[i];
    }

    return sum / n;
}
```
The first version hides two errors, `s` without an initial value and `<=` in the loop. In the second they would be easy to see.

## See also
[[C++ Functions]], [[Test Case Design]], [[Git and GitHub Workflow]], [[Python Project Structure]]
