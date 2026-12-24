---
title: "Constructor and Destructor"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Construction of object-oriented software"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 material repository, slides 2 (constructors and destructor); cppreference.com, Constructors and The rule of three/five/zero"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
A **constructor** is a special method that gives the attributes their first values. It has the name of the class, no return type, and runs automatically when the object is created. A **destructor**, `~Name()`, runs automatically when the object is destroyed. It has no parameters, and there is only one.
```cpp
class Rectangle {
    double width, height;
public:
    Rectangle() : width(1), height(1) {}                          // default
    Rectangle(double w, double h) : width(w), height(h) {}        // with parameters
    ~Rectangle() {}
};
Rectangle a;            // default constructor
Rectangle b{10, 20};    // constructor with two parameters
```

## Properties
### Kinds of constructor
| Kind | Form | When it runs |
|---|---|---|
| Default | `T()` | `T a;`, and each element of an array |
| With parameters | `T(x, y)` | `T a{x, y};` |
| Copy | `T(const T&)` | `T b = a;`, passing by value |
| Converting | `T(x)` with one parameter | also as an implicit conversion, unless it is `explicit` |

A class may have several, if their signatures differ (see [[C++ Functions]]).

### The free default constructor disappears
If the class declares no constructor, the compiler supplies a default one. As soon as the class declares *any* constructor, it does not. Then `T a;` and `T v[10];` stop compiling. The compiler's version also leaves an `int` without a value, unless it has one in the class: `int hour = 0;`.

> [!warning] `Rectangle r();` declares a function
> With empty parentheses, C++ reads a function `r` that returns a `Rectangle`. Write `Rectangle r;` or `Rectangle r{};`.

### Initialiser list
In `T(int x) : a(x) {}` the attribute is *created* with its value. In `T(int x) { a = x; }` it is created first and then assigned. The list is required for `const` attributes, references, and attributes or base classes without a default constructor. The attributes are initialised in the order in which the class *declares* them, whatever the order of the list.

### Validate also here
The invariant must hold from the first moment, so the constructor has to check the same rules as the setters (see [[Encapsulation]]). If the data are invalid, it can throw an exception.

### Order of construction and destruction
With [[Inheritance]] and composition, the object is built from the inside out: first the base class, then the attributes, then the body of the constructor. Destruction is exactly the reverse. Local objects are destroyed in the reverse order of their creation.

### The rule of three
<!-- ADDED: canonical, not in source notes -->
The copy supplied by the compiler copies attribute by attribute. If one is a [[Pointers|pointer]] to memory that the class owns, both objects end up with the *same* address, and both destructors free it. So if a class needs its own destructor, it almost surely also needs its own copy constructor and its own `operator=`. C++11 added two move operations, for five.

The better solution is the **rule of zero**: use attributes that already know how to copy and free themselves (`std::string`, `std::vector`, `std::unique_ptr`) and write none of the five. See [[Dynamic Memory in C++]].

## Examples
The messages show the order for an object with a base class and an attribute.
```cpp
#include <iostream>

struct Engine { Engine() { std::cout << "+Engine "; } ~Engine() { std::cout << "-Engine "; } };
struct Vehicle { Vehicle() { std::cout << "+Vehicle "; } ~Vehicle() { std::cout << "-Vehicle "; } };
struct Car : Vehicle {
    Engine engine;
    Car() { std::cout << "+Car\n"; }
    ~Car() { std::cout << "-Car "; }
};

int main() {
    { Car c; }
    std::cout << "\n";
}
```
Output:
```text
+Vehicle +Engine +Car
-Car -Engine -Vehicle 
```

## See also
[[Class and Object]], [[Encapsulation]], [[Inheritance]], [[Object Composition]], [[Dynamic Memory in C++]]
