---
title: "Polymorphism"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1030"
course_name: "Object-Oriented Programming"
course_unit: "Inheritance and polymorphism"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1030 slides, Polimorfismo; TC1033 material repository, slides 6 (polymorphism); Raúl's shipping and streaming projects; cppreference.com, virtual function specifier"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
**Polymorphism** means that the same call does different things according to the object that receives it. In C++ it needs three ingredients:
1. a class hierarchy ([[Inheritance]]);
2. a method marked `virtual` in the base class and redefined with the same signature in the derived ones;
3. a call through a *pointer* or a *reference* to the base class.
```cpp
Shape* shapes[] = {&circle, &rectangle};
for (Shape* s : shapes) total += s->area();     // each one uses its own area
```
The loop does not know the types, and does not change when a new shape is added.

## Properties
### Static and dynamic binding
| | Without `virtual` | With `virtual` |
|---|---|---|
| Who decides | the type of the *pointer* | the type of the *object* |
| When | compile time (static binding) | run time (dynamic binding) |

A call on the object itself, `circle.area()`, has only one possible type and needs no polymorphism.

### `override`
Written in the derived class, it asks the compiler to check that the method really redefines a virtual one:
```cpp
double area() const override { return 3.14159 * r * r; }
```
> [!warning] Without `override`, a small difference goes unnoticed
> If the base has `area() const` and the derived class writes `area()`, the signatures differ. It is a new method, and the pointer keeps calling the old one. With `override` it does not compile.

### How it works
<!-- ADDED: canonical, not in source notes -->
Each class with virtual methods has one table with the addresses of its versions, the **vtable**. Each object stores a hidden pointer to the table of its class. `s->area()` follows that pointer, reads the address and jumps. The standard does not require this method, but the usual compilers use it. The price is one pointer per object (8 bytes on a 64-bit system) and one indirect call, which also prevents inlining.

### Only what the base declares
Through a `Shape*` only the methods declared in `Shape` can be called. To reach something of the derived class there is `dynamic_cast<Circle*>(s)`, which returns `nullptr` if the object is not a circle. If it appears often, a virtual method is missing in the base.

### Virtual destructor
<!-- ADDED: canonical, not in source notes -->
`delete s;` with `s` a `Shape*` calls a destructor, and that call follows the same rule. If it is not virtual, the behaviour is undefined, and in practice the derived part is not destroyed. So **every base class that is deleted through a pointer needs** `virtual ~Shape() = default;`. `-Wall` warns when a polymorphic object is deleted without it.

### By value there is no polymorphism
`std::vector<Shape>` stores only the `Shape` part of each object (*slicing*, see [[Pass by Value and Pass by Reference]]). Use `std::vector<std::unique_ptr<Shape>>`, or pointers to objects that live elsewhere.

### The other kinds
<!-- ADDED: canonical, not in source notes -->
The one above is *subtype* polymorphism. Overloading ([[C++ Functions]]) and templates are also polymorphism, but they are resolved at compile time.

## Examples
The shipping company again, now with `virtual`. An envelope pays an extra charge if it exceeds 25 by 30 cm.
```cpp
#include <iostream>
#include <memory>
#include <vector>

class Shipment {
    double base;
public:
    explicit Shipment(double b) : base(b) {}
    virtual ~Shipment() = default;
    virtual double cost() const { return base; }
};

class Parcel : public Shipment {
    double kilos, price;
public:
    Parcel(double b, double k, double p) : Shipment(b), kilos(k), price(p) {}
    double cost() const override { return Shipment::cost() + kilos * price; }
};

class Envelope : public Shipment {
    int width, height;
    double extra;
public:
    Envelope(double b, int w, int h, double e) : Shipment(b), width(w), height(h), extra(e) {}
    double cost() const override {
        return Shipment::cost() + (width > 25 || height > 30 ? extra : 0);
    }
};

int main() {
    std::vector<std::unique_ptr<Shipment>> all;
    all.push_back(std::make_unique<Parcel>(20, 1.5, 10));
    all.push_back(std::make_unique<Envelope>(20, 20, 25, 5));
    all.push_back(std::make_unique<Envelope>(20, 35, 30, 5));
    double total = 0;
    for (const auto& s : all) { std::cout << s->cost() << " "; total += s->cost(); }
    std::cout << "total " << total << "\n";
}
```
Output:
```text
35 20 25 total 80
```

## See also
[[Inheritance]], [[Abstract Class]], [[Pointers]], [[Dynamic Memory in C++]], [[Operator Overloading]]
