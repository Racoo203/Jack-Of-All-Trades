---
subject: Object-Oriented Computational Thinking
type: MOC
course_code: TC1033
course_name_es: "Pensamiento computacional orientado a objetos"
domain: Computer Science & Data Engineering
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - object-oriented-programming
---
## Where the notes live
In `09 Computer Science & Data Engineering/`, in the folders `C++ Programming`, `Object-Oriented Programming` and `Software Engineering`. [[Recursion]] is in `Data Structures and Algorithms`. The course continues in [[MOC - Object-Oriented Programming]] (TC1030).

```base
views:
  - type: table
    name: "TC1033 notes"
    filters:
      and:
        - 'note.course_code == "TC1033"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.status
      - note.course_unit
```

## Concept narrative
The course starts from programming in Python and changes two things. First the language: C++ is compiled, asks for the type of every variable and lets the programmer see the memory. Then the way of organising a program: a class joins the data with the operations that keep them valid.

The project puts both together. A catalogue of series and episodes is read from text files, each series contains its episodes (composition), and every setter protects its attribute.

## Concept map
### 1. Structured programming in compiled languages
- [[C++ Compilation Process]]: preprocess, compile, assemble, link; interface and implementation files; include guards.
- [[C++ Types and Expressions]]: integer division, $a=(a/b)\,b+(a\,\%\,b)$; short circuit; limits of the types.
- [[C++ Control Structures]]: selection and repetition; sentinel loop; loop invariant.
- [[C++ Functions]]: prototype, signature, overloading, default arguments, scope, templates.
- [[Pass by Value and Pass by Reference]]: copy or alias; `const T&`.
- [[C++ Arrays]]: address $=$ base $+\,i\,s$; matrices; arrays of objects; `vector`.
- [[C++ Streams and Text Files]]: `cin`, `getline`, fail state, reading a CSV.
- [[Recursion]]: base case, induction; naive Fibonacci makes $2F_{n+1}-1$ calls.
- [[Test Case Design]]: equivalence classes; limits $a-1,a,b,b+1$; loops.
- [[Coding Standards]]: the standard used to grade the course.

### 2. Object-oriented problem solving
- [[Object-Oriented Programming]]: four principles; is-a and has-a; when objects pay off.
- [[Class and Object]]: state, behaviour, identity; `this`; `const` methods; the clock.
- [[UML Class Diagram]]: boxes, relations, multiplicity; from the text to the diagram.
- [[Inheritance]]: introduced here, studied in TC1030.

### 3. Construction of object-oriented software
- [[Encapsulation]]: `private`, `protected`, `public`; class invariant; setters that validate.
- [[Constructor and Destructor]]: kinds, initialiser list, order, rule of three and of zero.
- [[Object Composition]]: attributes of another class; delegation; triangle made of points.

### 4. Version control
- [[Git and GitHub Workflow]]: commit, branch, pull request, merge (note from the final semester).

## Key dependency chains
```text
Types -> Control structures -> Functions -> Pass by reference -> Arrays -> Text files
                                  |                                          |
                                  v                                          v
            Class and Object -> Encapsulation -> Constructors -> Composition -> project
                  |
                  v
          UML Class Diagram -> Inheritance (TC1030)
```

## Exam focus
- Write the header of a constructor, a getter and a setter: the constructor has no return type, and the setter returns `void`.
- Write a class from its diagram, with validation in the setters, and a `main` that tests it.
- Complete a class whose attribute is an object of another class (an employee and a birthday).
- Read an array of objects from a file and print it with `str()`.
- Predict the output of integer divisions and of passing by value or by reference.

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Proceso de compilación | [[C++ Compilation Process]] |
| Estatutos de control, ciclo centinela | [[C++ Control Structures]] |
| Firma, prototipo, sobrecarga | [[C++ Functions]] |
| Paso por valor, paso por referencia | [[Pass by Value and Pass by Reference]] |
| Arreglo unidimensional, matriz | [[C++ Arrays]] |
| Clase, objeto, instancia, atributo, método | [[Class and Object]] |
| Encapsulamiento, ocultamiento de información | [[Encapsulation]] |
| Métodos de acceso y modificadores | [[Encapsulation]] |
| Constructor por omisión | [[Constructor and Destructor]] |
| Composición, agregación | [[Object Composition]] |
| Diagrama de clases | [[UML Class Diagram]] |
| Casos de prueba, plan de pruebas | [[Test Case Design]] |
| Estándar de codificación | [[Coding Standards]] |

## Open questions
- [ ] Recursion, templates and storage classes are in the functions slides. Were they covered in class?
- [ ] The class videos and the Genially presentation were not read; only text and slides were.
