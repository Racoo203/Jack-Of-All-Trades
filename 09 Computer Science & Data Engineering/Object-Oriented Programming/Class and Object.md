---
title: "Class and Object"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Object-oriented problem solving"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 material repository, slides 1 (classes and objects) and 4 (arrays of objects); TC1033 activity Clase Reloj"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
A **class** is a type defined by the programmer: it says which data its objects have (**attributes**) and what they can do (**methods**). An **object**, or *instance*, is one concrete value of that type, with its own copy of the attributes.
```cpp
class Rectangle {
private:                              // the state
    double width = 0, height = 0;
public:                               // the behaviour
    void setWidth(double w)  { if (w > 0) width = w; }
    void setHeight(double h) { if (h > 0) height = h; }
    double area() const { return width * height; }
};                                    // the semicolon is required
```

| Concept | Meaning | In a bank account |
|---|---|---|
| State | the values of the attributes now | balance = 100 |
| Behaviour | the methods | `deposit`, `withdraw` |
| Identity | which object it is, even if two are equal | two accounts with the same balance |

## Properties
### Methods receive the object
`r.area()` runs the method of the class with `r` as a hidden argument. Inside, `this` is a [[Pointers|pointer]] to that object, and `width` means `this->width`. All the objects share one copy of the code; only the attributes are repeated. `this->` is needed only when a parameter has the same name as the attribute.

### `const` methods
A method marked `const` promises not to change the object. It is the only kind that can be called on a `const` object or through a `const&`. Mark every getter.

### Declaring outside the class
In a `.h` file goes the declaration, `double area() const;`. In the `.cpp` file goes the body, with the class name before `::`, the *scope resolution operator*:
```cpp
double Rectangle::area() const { return width * height; }
```
See [[C++ Compilation Process]].

### `class` and `struct`
<!-- ADDED: canonical, not in source notes -->
In C++ the only difference is the default access, of members and of base classes: private in a `class`, public in a `struct`. By custom, `struct` is used for plain data without rules.

### Copying
`b = a` copies attribute by attribute. The two objects are independent afterwards, unless an attribute is a pointer; see [[Constructor and Destructor]].

### Static members
<!-- ADDED: canonical, not in source notes -->
A `static` attribute belongs to the class and not to each object: there is one, shared by all. It serves to count instances or to give consecutive identifiers. A `static` method has no `this`.

### Arrays of objects
`Rectangle r[3];` creates three objects with the default constructor, and `r[i].setWidth(10)` acts on one of them. See [[C++ Arrays]].

## Examples
The class exercise: a clock with hour and minutes, which rejects invalid values.
```cpp
#include <iostream>
#include <string>

class Clock {
private:
    int hour = 0, minutes = 0;
    static std::string two(int n) { return (n < 10 ? "0" : "") + std::to_string(n); }
public:
    void setHour(int h)    { if (h >= 0 && h <= 23) hour = h; }
    void setMinutes(int m) { if (m >= 0 && m <= 59) minutes = m; }
    int getHour() const { return hour; }
    void addMinute() {
        minutes = (minutes + 1) % 60;
        if (minutes == 0) hour = (hour + 1) % 24;
    }
    std::string str() const { return two(hour) + ":" + two(minutes); }
};

int main() {
    Clock a, b;
    a.setHour(23);
    a.setMinutes(59);
    b = a;
    a.addMinute();
    a.setHour(25);                       // ignored
    std::cout << a.str() << " " << b.str() << "\n";
}
```
Output:
```text
00:00 23:59
```
The remainder does the "return to zero" without an extra `if`. Changing `a` did not affect the copy `b`.

## See also
[[Object-Oriented Programming]], [[Encapsulation]], [[Constructor and Destructor]], [[UML Class Diagram]], [[C++ Functions]]
