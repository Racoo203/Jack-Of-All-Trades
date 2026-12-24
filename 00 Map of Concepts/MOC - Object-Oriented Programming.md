---
subject: Object-Oriented Programming
type: MOC
course_code: TC1030
course_name_es: "Programación orientada a objetos"
domain: Computer Science & Data Engineering
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - object-oriented-programming
---
## Where the notes live
In `09 Computer Science & Data Engineering/`, in the folders `Object-Oriented Programming` and `C++ Programming`. Classes, encapsulation, constructors and composition come from the previous course: [[MOC - Object-Oriented Computational Thinking]] (TC1033).

```base
views:
  - type: table
    name: "TC1030 notes"
    filters:
      and:
        - 'note.course_code == "TC1030"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.status
      - note.course_unit
```

## Concept narrative
The course asks one question in several ways: how can a program grow without rewriting what already works? Inheritance avoids repeating what several classes share. Polymorphism lets old code use classes that did not exist when it was written. Abstract classes say which methods those future classes must have.

Operators make a new type as comfortable as an `int`, and exceptions let it refuse invalid data. Pointers appear because polymorphism in C++ needs them, and with them the question of who frees the memory.

The activities build this up on Snakes and Ladders, in four versions: classes, then polymorphic tiles, then operators, then exceptions. The final project does the same with a streaming catalogue.

## Concept map
### 1. Inheritance and polymorphism
- [[Inheritance]]: is-a; what is inherited; overloading, overriding and hiding; substitution principle.
- [[Polymorphism]]: `virtual`; the object decides, not the pointer; vtable; virtual destructor.
- [[Abstract Class]]: `= 0`; obligation for the derived classes; interfaces.
- [[Pointers]]: `&`, `*`, `->`; $p+k$ moves $k$ elements; pointer to the base class.
- [[Dynamic Memory in C++]]: `new` and `delete`; RAII; smart pointers.

### 2. Operator overloading
- [[Operator Overloading]]: member, free or `friend`; `<<` returns the stream by reference; the fraction class.

### 3. Exceptions
- [[Exception Handling in C++]]: `throw`, `try`, `catch`; order of the clauses; your own exceptions.

### Background from TC1033
- [[Class and Object]], [[Encapsulation]], [[Constructor and Destructor]], [[Object Composition]], [[UML Class Diagram]], [[Pass by Value and Pass by Reference]].

## Key dependency chains
```text
Class and Object -> Encapsulation -> Inheritance -> Polymorphism -> Abstract Class
                                         ^              ^
                                         |              |
                                    Constructors     Pointers -> Dynamic Memory
C++ Functions (overloading) -> Operator Overloading
Inheritance -> Exception hierarchy -> Exception Handling
```

## Exam focus
- Given a base class and a `Base*`, say which method runs, with and without `virtual`.
- Turn a diagram into code: base class, derived classes, constructors that call the base.
- Decide between inheritance and composition, and justify it.
- Write `operator+`, `operator==` and `operator<<` for a small class.
- Define an exception, throw it in the constructor or setter, and catch it in `main`.
- Explain where each concept appears in the project: abstraction, encapsulation, inheritance, polymorphism, overloading.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Herencia, clase base, clase derivada | [[Inheritance]] |
| Sobrescritura (a veces "sobrecarga" en las láminas) | [[Inheritance]] |
| Polimorfismo, función virtual | [[Polymorphism]] |
| Clase abstracta, función virtual pura, interfaz | [[Abstract Class]] |
| Apuntador, desreferencia | [[Pointers]] |
| Sobrecarga de operadores, función amiga | [[Operator Overloading]] |
| Excepción, lanzar, atrapar | [[Exception Handling in C++]] |

## Open questions
- [ ] Were `new`, `delete` and smart pointers taught, or only used in the project? [[Dynamic Memory in C++]] is based on the project and general knowledge.
- [ ] The slides say that private members "are not inherited". The notes use the exact version: they are inherited, but not accessible.
