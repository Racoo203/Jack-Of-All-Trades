---
subject: Computational Mathematics
type: MOC
course_code: TC1003B
course_name_es: "Modelación de la ingeniería con matemática computacional"
domain: Mathematical Foundations
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - computational-mathematics
---
## Where the notes live
Everything is in `01 Mathematical Foundations/`: `Set Theory/`, `Graph Theory/`, `Numerical Analysis/`, `Mathematical Logic/`, `Linear Algebra/Linear Systems/` and `Real Analysis/Integration/`. The notes on propositional and first-order logic came from TC2033 ([[MOC - Knowledge-Based Systems]]) and keep that code, so the table does not show them.

```base
views:
  - type: table
    name: "TC1003B notes"
    filters:
      and:
        - 'note.course_code == "TC1003B"'
    groupBy:
      property: note.course
      direction: ASC
    order:
      - file.name
      - note.unit
      - note.status
      - note.course_unit
```

## Concept narrative
The course has three modules and one project.

**Module 1, logic and proofs.** Statements are combined with connectives, and a [[Truth Table]] decides their value. Equivalences allow simplifying, rules of inference allow deducing, and quantifiers allow speaking about all the elements of a domain. With 0 and 1 in place of false and true, the same laws form a [[Boolean Algebra]], and each formula is a circuit of [[Logic Gates]].

**Module 2, sets, relations and functions.** The operations between sets repeat the laws of logic. A [[Binary Relation]] is a subset of a product, and three special kinds matter: an [[Equivalence Relation]] classifies, a [[Partial Order]] orders and a [[Function]] assigns. A relation drawn with points and arrows is a [[Graph (Discrete Mathematics)]].

**Module 3, linear algebra.** Many models end in a [[System of Linear Equations]]. It is solved directly ([[Gaussian Elimination]]) or by successive approximations ([[Jacobi and Gauss-Seidel Methods]]).

**The project** designs a glass and uses all three: Venn diagrams for a survey, a circuit with sensors, a contour with [[Polynomial Interpolation]], and the volume of a [[Solid of Revolution]], from which come the mass and the cost.

## Concept map

### Module 1: Logic and proofs
- [[Propositional Logic]], [[Truth Table]], [[Logical Equivalence]], [[Logical Entailment]], [[Rules of Inference]], [[Conjunctive Normal Form]]: propositions
- [[First-Order Logic]], [[Quantifiers]]: predicates
- [[Boolean Algebra]]: $p+pq=p$, $(p+q)'=p'q'$, duality
- [[Logic Gates]]: AND, OR, NOT, NAND, NOR, XOR; NAND is enough for everything
- [[Karnaugh Map]]: $Xp+Xp'=X$, seen in a grid
- [[Proof Methods]]: direct, contrapositive, contradiction, cases, counterexample
- [[Mathematical Induction]]: base and step, ordinary and strong
- [[Sequences and Summations]]: closed forms and telescoping

### Module 2: Sets, relations, functions and graphs
- [[Set]]: element is not subset; equality is double inclusion
- [[Set Operations]]: the laws, De Morgan, $\lvert A\cup B\rvert=\lvert A\rvert+\lvert B\rvert-\lvert A\cap B\rvert$
- [[Power Set and Cartesian Product]]: $2^n$ subsets, $mn$ pairs
- [[Binary Relation]]: reflexive, symmetric, antisymmetric, transitive
- [[Equivalence Relation]]: classes and partitions are the same thing
- [[Partial Order]]: maximal, maximum, Hasse diagram
- [[Function]]: domain, codomain, image, composition, floor, ceiling, modulus
- [[Injective, Surjective and Bijective Functions]]: it has an inverse if and only if it is bijective
- [[Recursive Definition]]: base cases and rule
- [[Graph (Discrete Mathematics)]]: $\sum\deg(v)=2\lvert E\rvert$, walks and powers of the matrix
- [[Eulerian and Hamiltonian Paths]]: Königsberg
- [[Countable and Uncountable Sets]]: extra, not taught

### Module 3: Linear algebra and numerical methods
- [[Matrix Operations]]: product as composition, $AB\ne BA$, inverse
- [[Determinant]], [[Invertible Matrix Theorem]], [[Eigenvalues and Eigenvectors]]: from MA1036
- [[System of Linear Equations]]: none, one or infinitely many
- [[Cramer's Rule]]: $x_i=\det A_i/\det A$
- [[Gaussian Elimination]]: partial pivoting, Gauss-Jordan, inverse, $\frac23n^3$
- [[LU Factorization]]: only named in class
- [[Jacobi and Gauss-Seidel Methods]]: converge if and only if $\rho(T)<1$; dominance is enough
- [[Condition Number]]: extra, not taught

### Project
- [[Polynomial Interpolation]]: contour of the glass
- [[Numerical Integration]]: trapezoid $O(h^2)$, Simpson $O(h^4)$
- [[Solid of Revolution]]: $V=\pi\int f^2$

## Key dependency chains
```
Propositional Logic -> Boolean Algebra -> Logic Gates -> Karnaugh Map
        |
        +-> Quantifiers -> Proof Methods -> Mathematical Induction -> Recursive Definition
        |
        +-> Set Operations -> Cartesian Product -> Binary Relation
                                                    |-> Equivalence Relation
                                                    |-> Partial Order
                                                    |-> Function -> Bijective -> Countable
                                                    +-> Graph -> Eulerian paths

Matrix Operations -> Linear System -> Gauss -> LU
                                   -> Jacobi / Gauss-Seidel
                                   -> Interpolation -> Numerical Integration -> Solid of Revolution
```

## Exam focus
There were written exams on logic and sets and on linear algebra, with the procedure justified. Typical questions:
- build a truth table, simplify an expression step by step and name each law;
- decide if an argument is valid, and with which rule;
- negate a statement with quantifiers;
- say if a relation is reflexive, symmetric, antisymmetric or transitive, and find the classes;
- say if a function is injective or surjective, and prove it;
- solve a system by Cramer, Gauss with pivoting, Gauss-Jordan, and some iterations of Gauss-Seidel.

## Glossary (ES → EN)
| Spanish | English |
|---|---|
| codominio | codomain |
| inyectiva, uno a uno | injective |
| sobreyectiva, suprayectiva | surjective |
| conjunto potencia | power set |
| tabla de verdad | [[Truth Table]] |
| compuerta lógica | [[Logic Gates]] |
| arista, lado | edge |
| loop, ciclo (as used in the graph deck) | loop |
| camino | walk |
| recorrido | trail |
| recorrido simple | path |
| circuito simple, grafo ciclo | cycle |
| métodos indirectos | iterative methods |
| pivoteo parcial | partial pivoting |
| piso, techo | floor, ceiling |

## Open questions
Statements in the decks that do not agree with the standard result. The notes give the standard one.
- [ ] Functions: "image" and "codomain" are used as synonyms. They are different ([[Function]]).
- [ ] Functions: $-3\bmod2=-1$. With the deck's own definition (non-negative remainder) it is $1$.
- [ ] Relations: transitivity is said to fail when there is no chain to check. In that case it holds ([[Binary Relation]]).
- [ ] Predicates: the example of "vacuously true" about primates and mammals is not vacuous, because primates exist. A vacuous one needs a hypothesis that nothing satisfies.
- [ ] Predicates: the negation of "some discrete mathematics student is talkative and will not pass" is given as "all discrete mathematics students will pass". It is "all the *talkative* students will pass".
- [ ] Equivalences: $\neg a\lor F\equiv a$ is a typing mistake. It is $\neg a$.
- [ ] Equivalences: the homework asks to prove $(p\land q)\lor(q\lor r)\equiv p\lor q$, which is false. By absorption the left side is $q\lor r$.
- [ ] Deduction: the example of disjunctive addition uses "and" where the rule needs "or".
- [ ] Iterative methods: the table of Jacobi jumps to iterations 42 to 45, and 10 are enough for the stated tolerance.

Coverage:
- [ ] The syllabus lists proofs, induction, sums and recursion, and there are no slides on them. Those notes are canonical.
- [ ] LU is only named in the decks, and Karnaugh maps only in the project. Were they done in class?
- [ ] The recorded classes and the Matlab files were not transcribed.
