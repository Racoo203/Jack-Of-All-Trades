---
title: "Object Composition"
domain: "Computer Science & Data Engineering"
course: "Object-Oriented Programming"
course_code: "TC1033"
course_name: "Object-Oriented Computational Thinking"
course_unit: "Construction of object-oriented software"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC1033 material repository, slides 3 (composition); TC1033 project (series with an array of episodes); Gamma et al., Design Patterns (1994), ch. 1"
tags: [object-oriented-programming, oop-concepts]
---
## Definition
There is **composition** when a class has attributes whose type is another class: a circle *has a* centre, a series *has* episodes. The outer object is built from the inner ones and uses them to do its work.

| | Composition | Aggregation |
|---|---|---|
| The part | belongs to one whole | exists on its own |
| When the whole dies | the part dies too | the part continues |
| UML | filled diamond | empty diamond |
| In C++ | attribute by value, or `unique_ptr` | pointer or reference that does not own |
| Example | a triangle and its vertices | a team and its players |

## Properties
### Construction
The parts are created before the body of the outer constructor. If a part has no default constructor, it must be in the initialiser list:
```cpp
Circle(const Point& c, double r) : centre(c), radius(r) {}
```
See [[Constructor and Destructor]].

### Delegation
The outer class does not repeat the work of the parts. `Circle::str()` calls `centre.str()`, and the perimeter of a triangle calls the distance method of `Point`. Even the outer class cannot see the private attributes of its parts, so each class keeps its own rules.

### Changing a part through a getter
If `getCentre()` returns by value, it returns a *copy*. So `c.getCentre().setX(5)` changes the copy, and the circle stays the same. To change the centre: take it, modify it and give it back with `setCentre`, or offer a method `moveTo(x, y)`.

### Collections of parts
A series with `Episode episodes[5]` needs an attribute with the number of episodes in use, and must reject the sixth. A `std::vector<Episode>` solves both. The average rating of a series with no episodes also needs a decision, since the formula divides by 0.

### Composition or inheritance
<!-- ADDED: canonical, not in source notes -->
Use inheritance when the new class can take the place of the other *everywhere*, and composition in any other case. If the purpose is only to reuse code, composition is safer:
- it uses the public interface of the part, while a derived class may depend on internal details;
- the part can be replaced while the program runs;
- it does not expose methods that make no sense. A stack that *inherits* from a list also offers "insert in the middle", which breaks the [[Stack]].

## Examples
A triangle made of three points, with the test values of the class. The area comes from the cross product of two sides.
```cpp
#include <cmath>
#include <iostream>

class Point {
    double x, y;
public:
    Point(double a, double b) : x(a), y(b) {}
    double getX() const { return x; }
    double getY() const { return y; }
    double distance(const Point& p) const { return std::hypot(x - p.x, y - p.y); }
};

class Triangle {
    Point a, b, c;
public:
    Triangle(const Point& p, const Point& q, const Point& r) : a(p), b(q), c(r) {}
    double perimeter() const { return a.distance(b) + b.distance(c) + c.distance(a); }
    double area() const {
        return std::abs((b.getX() - a.getX()) * (c.getY() - a.getY())
                      - (c.getX() - a.getX()) * (b.getY() - a.getY())) / 2;
    }
};

int main() {
    Triangle t({-2, -3}, {-1, 3}, {5, -4}), u({-5, -5}, {1, 3}, {4, -6});
    std::cout << t.perimeter() << " " << u.area() << "\n";
}
```
Output:
```text
22.3734 39
```

## See also
[[Class and Object]], [[Inheritance]], [[UML Class Diagram]], [[C++ Arrays]], [[Constructor and Destructor]]
