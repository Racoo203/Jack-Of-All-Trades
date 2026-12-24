---
title: "Inheritance"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Inheritance and polymorphism"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1030 slides, Herencia; TC1033 material repository, slides 5 (inheritance); TC1030 package hierarchy activity; Liskov and Wing (1994)"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
**Inheritance** defines a class from another. The **derived** class (child, subclass) receives the attributes and methods of the **base** class (parent, superclass), and adds or changes what makes it special. It expresses the relation *is a*: a student is a person.
```cpp
class Person {
protected:
    std::string name;
    int age;
public:
    Person(const std::string& n, int a) : name(n), age(a) {}
    std::string str() const { return name + ", " + std::to_string(age); }
};

class Student : public Person {
    std::string major;
public:
    Student(const std::string& n, int a, const std::string& m)
        : Person(n, a), major(m) {}                    // calls the base constructor
    std::string str() const { return Person::str() + ", " + major; }
};
```

## Properties
### What the derived class can use
| Member of the base | Exists in the derived object | Usable in the derived class |
|---|---|---|
| `public`, `protected` | yes | yes |
| `private` | yes | no, only through methods of the base |

Private attributes *are* inherited: they occupy memory in the object. They are only out of reach. Prefer private attributes and methods to use them; `protected` data let every descendant break the invariant of the base (see [[Encapsulation]]).

### Kinds of inheritance
With `public`, the access levels stay as they are. With `protected` or `private` inheritance they are reduced, and the relation is no longer *is a* for the rest of the program. In a `class`, writing `: Person` without a modifier means *private* inheritance, which is almost never wanted.

### Constructors
The derived constructor first calls one of the base, chosen in the initialiser list. If none is named, the default constructor is called, and if the base has none, it does not compile. The destructors run in the reverse order. Constructors are not inherited, unless one writes `using Person::Person;`.

### Overloading, overriding, hiding
| | Where | Signature | Chosen |
|---|---|---|---|
| Overloading | same class | different | at compile time |
| Overriding | derived class, `virtual` method | the same | at run time, by the object |
| Hiding | derived class, method not `virtual` | any | at compile time, by the type of the variable |

In the example above `str` is *hidden*, not overridden, because it is not `virtual`. The difference appears with a pointer to the base class: see [[Polymorphism]]. `Person::str()` calls the version of the base.

### Multiple inheritance
C++ allows several base classes: `class Amphibious : public Car, public Boat`. If both derive from `Vehicle`, the object contains *two* vehicles, and `a.speed` is ambiguous (the **diamond problem**). `virtual` inheritance leaves only one. In practice, inherit from at most one class with data, and from as many interfaces as needed ([[Abstract Class]]).

### Substitution principle
<!-- ADDED: canonical, not in source notes -->
*Is a* must be true about behaviour, not only about words. **Liskov's principle**: code that works with the base class must keep working with any derived object. So a derived method may not demand more than the base method, nor promise less.

A square is a rectangle in geometry. As a class with `setWidth` and `setHeight` it is not: whoever sets width 5 and height 4 expects area 20, and a square gives 16. Without setters the problem disappears.

## Examples
The costs of a shipping company. The class `Shipment` has the common data, and each kind adds its own rule.
```cpp
#include <iostream>

class Shipment {
    double base;
public:
    explicit Shipment(double b) : base(b) {}
    double cost() const { return base; }
};

class Parcel : public Shipment {
    double kilos, pricePerKilo;
public:
    Parcel(double b, double k, double p) : Shipment(b), kilos(k), pricePerKilo(p) {}
    double cost() const { return Shipment::cost() + kilos * pricePerKilo; }
};

int main() {
    Parcel p(20, 1.5, 10);
    Shipment* s = &p;
    std::cout << p.cost() << " " << s->cost() << "\n";
}
```
Output:
```text
35 20
```
The second number is wrong for the business: through the base pointer the extra charge is lost. One word, `virtual`, corrects it.

## See also
[[Polymorphism]], [[Abstract Class]], [[Object Composition]], [[Constructor and Destructor]], [[UML Class Diagram]]
