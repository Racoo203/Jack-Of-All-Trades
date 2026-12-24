---
title: "Object-Oriented Programming"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Object-oriented problem solving"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 slides, ABC del paradigma de la programación orientada a objetos; TC1033 slides on inheritance (is-a and has-a)"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
**Object-oriented programming** (OOP) organises a program around *objects*, which join data with the operations on them, instead of around functions that receive the data from outside. The first step of a design is to identify the objects of the problem and how they are related.

Four principles:

| Principle | Idea | Note |
|---|---|---|
| Abstraction | show what an object does and leave out how | [[Abstract Class]] |
| Encapsulation | keep the state private, and change it only through methods | [[Encapsulation]] |
| Inheritance | define a class as a special case of another | [[Inheritance]] |
| Polymorphism | the same call does what corresponds to each object | [[Polymorphism]] |

## Properties
### Abstraction and encapsulation
They are easy to confuse, because both hide something. **Abstraction** is a decision of *design*: which features of a real car matter for this program. **Encapsulation** is a mechanism of the *language*: `private` stops the rest of the program from touching the details that were left inside.

### Message passing
Calling a method is described as *sending a message*: `account.deposit(100)` asks the object to do something, and the object decides how. The caller does not modify the balance.

### Relations between classes
| Relation | Test sentence | In code |
|---|---|---|
| Inheritance | "a student *is a* person" | `class Student : public Person` |
| Composition | "a circle *has a* centre" | an attribute of the other class, see [[Object Composition]] |
| Use | "a report *uses* a printer" | a parameter or a local variable |

### Structured or object-oriented
<!-- ADDED: canonical, not in source notes -->
Consider a table with one row per type (circle, rectangle) and one column per operation (area, draw). Both styles fill the same cells, grouped differently.
- *Structured*: one function per column, with a `switch` over the types. A new operation is one new function. A new type means changing every function.
- *Object-oriented*: one class per row. A new type is one new class. A new operation means changing every class.

So objects pay off when the *types* grow and the operations are stable. Neither style is better for everything. This trade-off is known as the *expression problem*.

### Costs
<!-- ADDED: canonical, not in source notes -->
More files and more indirection for a small program. Deep hierarchies are hard to change. And objects spread over the heap use the cache worse than an array of plain data. A script that transforms a table is usually clearer with functions.

## Examples
A bank account, from the problem to the design:
- *Object*: the account. *State*: holder, balance.
- *Behaviour*: deposit, withdraw, check the balance.
- *Rule that must always hold*: the balance is never negative. The class guarantees it, because nobody else can change the balance. The code is in [[Encapsulation]].

## See also
[[Class and Object]], [[UML Class Diagram]], [[Object Composition]], [[Inheritance]], [[C++ Functions]]
