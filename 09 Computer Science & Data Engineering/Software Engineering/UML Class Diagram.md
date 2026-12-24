---
title: "UML Class Diagram"
domain: "Computer Science & Data Engineering"
course: "Software Engineering"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Object-oriented problem solving"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 slides and activities (diagrams of Point, Employee and Date, bank account); TC1030 final project; OMG, UML 2.5.1, ch. 11"
tags: [software-engineering, uml, software-design]
---
## Definition
A **class diagram** draws the classes of a program and their relations before any code is written. It belongs to UML, the *Unified Modeling Language*. Each class is a box with three parts: name, attributes and methods.
```text
+---------------------------+
|        BankAccount        |
+---------------------------+
| - holder: string          |
| - balance: double         |
+---------------------------+
| + deposit(double): void   |
| + withdraw(double): bool  |
| + getBalance(): double    |
+---------------------------+
```
The sign gives the access: `+` public, `-` private, `#` protected (see [[Encapsulation]]). The type goes after the name. Abstract classes and methods are written in *italics*, and static members are underlined.

## Properties
### Relations
| Relation | Drawing | Reads as | In C++ |
|---|---|---|---|
| Generalisation | solid line, empty triangle at the *base* class | is a | [[Inheritance]] |
| Realisation | dashed line, empty triangle | implements | interface, see [[Abstract Class]] |
| Composition | solid line, filled diamond at the *whole* | is made of | attribute by value, see [[Object Composition]] |
| Aggregation | solid line, empty diamond at the whole | groups | pointer that does not own |
| Association | solid line | knows | pointer or reference |
| Dependency | dashed line, open arrow | uses | parameter or local variable |

The two symbols that are placed at the wrong end most often are the triangle, which touches the base class, and the diamond, which touches the whole.

### Multiplicity
At each end of a line goes how many objects take part: `1`, `0..1`, `*` (zero or more), `1..*`, `5`. A series with one or more episodes has `1` next to the series and `1..*` next to the episode. The same idea appears in an [[Entity-Relationship Diagram]].

### From the text to the diagram
1. Underline the *nouns*: candidates for classes or attributes. If it has data of its own it is a class; if it is one value, an attribute.
2. Underline the *verbs*: candidates for methods. Put each in the class that has the data it needs.
3. Test each pair with "is a" and "has a".
4. Move to a base class what is repeated in several.
5. Follow one use from beginning to end, and check that every message has a class that answers it.

### How much to draw
<!-- ADDED: canonical, not in source notes -->
A diagram is useful when it helps to decide or to explain. Trivial getters and setters are usually left out. A diagram with all the details becomes false after the first change in the code.

### Difference from an ER diagram
<!-- ADDED: canonical, not in source notes -->
An entity-relationship diagram describes *stored data*: it has keys, and no methods or inheritance. A class diagram describes *objects in a program*, whose identity needs no key.

## Examples
The streaming catalogue of the TC1030 project, written in Mermaid, which Obsidian draws:
```mermaid
classDiagram
    class Video {
        <<abstract>>
        -int id
        -string title
        -int rating
        +show()* void
        +setRating(int) void
    }
    class Movie {
        +show() void
    }
    class Episode {
        -int season
        +show() void
    }
    class Series {
        -string name
        +averageRating() double
    }
    Video <|-- Movie
    Video <|-- Episode
    Series "1" *-- "1..*" Episode
```
A film *is a* video and a series *has* episodes. A series is not a video: it cannot be played as a whole, and its rating is computed.

## See also
[[Object-Oriented Programming]], [[Class and Object]], [[Entity-Relationship Diagram]], [[Scrum]]
