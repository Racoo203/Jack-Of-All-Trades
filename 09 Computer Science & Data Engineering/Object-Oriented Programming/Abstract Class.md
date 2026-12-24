---
title: "Abstract Class"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Inheritance and polymorphism"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1030 slides, Clases abstractas; TC1033 material repository, slides 6 and the food example; C++ Core Guidelines, C.121"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
An **abstract class** has at least one **pure virtual** method, declared with `= 0` and left for the derived classes to write:
```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;      // how is the area of "a shape" computed?
};
```
It represents a concept that is too general to have objects of its own. A class without pending methods is **concrete**.

## Properties
### It cannot be instantiated
`Shape s;` does not compile, because the call `s.area()` would have no code. `Shape*` and `Shape&` are allowed, and are the way to use it (see [[Polymorphism]]).

### The obligation is inherited
If a derived class does not write *all* the pure methods, it is abstract too. The compiler does not complain in the class itself, but in the line that tries to create an object. This guarantees that nobody forgets the method.

### It may have everything else
Attributes, constructors and complete methods are allowed. A complete method may call the pure ones, so the base writes the common steps and each derived class fills in the part that varies (the *template method* pattern):
```cpp
std::string describe() const { return name() + " of area " + std::to_string(area()); }
```

> [!warning] Not in the constructor
> While the constructor of the base runs, the derived part does not exist yet, so a virtual call there uses the version of the base. Calling a pure virtual one in this way is undefined behaviour.

### Interfaces
An **interface** is a class with only pure methods and a virtual destructor. C++ has no special word for it. It says *what* can be done, without data or code. A class can implement several without the diamond problem of [[Inheritance]].

| | Normal class | Abstract class | Interface |
|---|---|---|---|
| Objects | yes | no | no |
| Attributes | yes | yes | no |
| Methods with code | all | some | none |

### Why it helps
<!-- ADDED: canonical, not in source notes -->
Code that receives a `const Shape&` depends only on the contract. New shapes work without modifying it: *open to extension, closed to modification*. In tests, the real class can be replaced by a simple one, for example a die that always gives 6.

## Examples
```cpp
#include <iostream>
#include <string>

class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;
    virtual std::string name() const = 0;
    void print() const { std::cout << name() << ": " << area() << "\n"; }
};

class Circle : public Shape {
    double r;
public:
    explicit Circle(double radius) : r(radius) {}
    double area() const override { return 3.14159265 * r * r; }
    std::string name() const override { return "circle"; }
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double a, double b) : w(a), h(b) {}
    double area() const override { return w * h; }
    std::string name() const override { return "rectangle"; }
};

int main() {
    Circle c(2);
    Rectangle r(3, 4);
    const Shape* shapes[] = {&c, &r};
    for (const Shape* s : shapes) s->print();
    // Shape s;   does not compile: 'area' and 'name' are pure
}
```
Output:
```text
circle: 12.5664
rectangle: 12
```

## See also
[[Polymorphism]], [[Inheritance]], [[Object-Oriented Programming]], [[UML Class Diagram]]
