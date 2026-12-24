---
subject: Knowledge-Based Systems
type: MOC
course_code: TC2033
course_name_es: "Análisis de sistemas basados en conocimiento"
domain: Machine Learning & AI
level: BSc
status: seeding
confidence: 0
tags:
  - moc
  - knowledge-based-systems
---
## Where the notes live

The vault is filed by concept, not by course, so this page is the course index. The notes are in `01 Mathematical Foundations/Mathematical Logic/` (the logic itself) and `06 Machine Learning & AI/Knowledge Representation and Reasoning/` (inference procedures and systems).

```base
views:
  - type: table
    name: "TC2033 notes"
    filters:
      and:
        - 'note.course_code == "TC2033"'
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
How can a machine draw conclusions from what it has been told? This course answers with logic, and ends in a working program. Its motivating problem is a company whose two doctors can no longer keep up with a health-orientation chat: could an [[Expert System]] ask the questions and make the basic recommendations?

1. **Represent facts.** [[Propositional Logic]] turns sentences into formulas, and a [[Truth Table]] gives their meaning.
2. **Reason with facts.** [[Logical Entailment]] defines what *follows*. [[Logical Equivalence]] rewrites formulas and [[Rules of Inference]] build proofs without enumerating every case. [[Conjunctive Normal Form]] prepares formulas for a machine.
3. **Represent objects.** Propositions cannot say "every student". [[First-Order Logic]] adds objects, relations and [[Quantifiers]].
4. **Reason with objects.** [[Skolemization]] and [[Unification]] extend [[Resolution Refutation]] to first-order logic, which proves that Colonel West is a criminal. Restricting knowledge to [[Horn Clause|Horn clauses]] makes inference efficient ([[Forward Chaining]], [[Backward Chaining]]), and that is what [[Prolog]] runs.
5. **Build the system.** A [[Knowledge-Based Agent]] separates knowledge from inference. The final project is one in Prolog that infers an illness from symptoms.

Logic handles certain knowledge. The next step, graded belief, is the subject of [[MOC - Reasoning and Uncertainty Methods]].

## Concept map
Units follow the numbering of the class activities.

### 1 - Representación proposicional
- [[Propositional Logic]]: atoms and $\neg,\land,\lor,\to,\leftrightarrow$; "$p$ only if $q$" is $p\to q$.
- [[Truth Table]]: $2^n$ rows; tautology, contradiction, contingency.

### 2 - Inferencia proposicional
- [[Logical Equivalence]]: $p\to q\equiv\neg p\lor q\equiv\neg q\to\neg p$; De Morgan.
- [[Logical Entailment]]: $KB\models\alpha\iff M(KB)\subseteq M(\alpha)\iff KB\cup\{\neg\alpha\}$ unsatisfiable.
- [[Rules of Inference]]: modus ponens, modus tollens, syllogisms, resolution; two classic fallacies.
- [[Conjunctive Normal Form]]: an AND of ORs; distribution can produce $2^n$ clauses.

### 3 - Representación en lógica de primer orden
- [[First-Order Logic]]: terms name objects, predicates state facts; entailment is only semidecidable.
- [[Quantifiers]]: $\forall$ with $\to$, $\exists$ with $\land$; $\neg\forall x\,\varphi\equiv\exists x\,\neg\varphi$.

### 4 - Razonamiento en lógica de primer orden y Prolog
- [[Skolemization]]: $\forall x\,\exists y\,R(x,y)$ becomes $R(x,F(x))$; equisatisfiable, not equivalent.
- [[Unification]]: most general $\theta$ with $\alpha\theta=\beta\theta$; occurs check.
- [[Resolution Refutation]]: add $\neg\alpha$, derive the empty clause; the Colonel West proof in 9 steps.
- [[Horn Clause]]: at most one positive literal; has a least model.
- [[Forward Chaining]]: from facts to conclusions, linear time for propositional Horn clauses.
- [[Backward Chaining]]: from the goal to facts, depth-first; can loop.
- [[Prolog]]: Horn clauses + backward chaining + negation as failure.

### Proyecto - KBA en Prolog
- [[Knowledge-Based Agent]]: TELL and ASK over a knowledge base.
- [[Expert System]]: rules, working memory, engine, explanation; $CF$ combination $a+b(1-a)$.

## Key dependency chains
```
Propositional Logic -> Truth Table -> Logical Equivalence -> Conjunctive Normal Form
          |                 |-> Logical Entailment -> Rules of Inference
          |-> First-Order Logic -> Quantifiers -> Skolemization
                       |-> Unification

Conjunctive Normal Form + Skolemization + Unification -> Resolution Refutation
Conjunctive Normal Form -> Horn Clause -> Forward Chaining
                                 |-> Backward Chaining -> Prolog
Logical Entailment -> Knowledge-Based Agent -> Expert System <- Prolog
```

## Exam focus
No exam questions were downloaded. The graded activities show what was expected:
- Translate sentences into propositional logic and build their truth tables (Actividad 1.1).
- Use truth tables to check equivalences and logical consequences, then prove premises with inference rules (Actividad 2.1; the proofs were worth 60%).
- Translate quantified sentences into first-order logic (Actividad 3.1).
- Convert to CNF and prove by refutation that West is a criminal, then do it in Prolog (Actividad 4.1).
- Design a Prolog knowledge base with at least seven illnesses, yes/no questions and structure beyond a list of ANDs (Evidencia 1).

## Glossary (ES → EN)
| Español | English note |
|---|---|
| Lógica proposicional | [[Propositional Logic]] |
| Tabla de verdad | [[Truth Table]] |
| Equivalencia lógica | [[Logical Equivalence]] |
| Consecuencia lógica | [[Logical Entailment]] |
| Reglas de inferencia | [[Rules of Inference]] |
| Forma normal conjuntiva (CNF) | [[Conjunctive Normal Form]] |
| Lógica de predicados / de primer orden | [[First-Order Logic]] |
| Cuantificadores | [[Quantifiers]] |
| Unificación | [[Unification]] |
| Resolución por reducción al absurdo | [[Resolution Refutation]] |
| Cláusula de Horn | [[Horn Clause]] |
| Encadenamiento hacia adelante | [[Forward Chaining]] |
| Encadenamiento hacia atrás | [[Backward Chaining]] |
| Base de conocimiento, agente basado en conocimiento (KBA) | [[Knowledge-Based Agent]] |
| Sistema experto | [[Expert System]] |

## Open questions
- [ ] The class slides were in a Google Drive folder that no longer opens (404), so the notes are canonical and scoped by the activities. Check them against anything you still have.
- [ ] Was forward chaining taught? [[Forward Chaining]] is `seeding` until you confirm.
- [ ] Which exercises did classes 2 to 5 use? The examples here are standard ones, except Colonel West, which the course names.
- [ ] Which Prolog example was "completed" in class 7? It is not in the downloaded files.
- [ ] Not written, because nothing shows they were taught: SAT solvers (DPLL), semantic networks and ontologies, fuzzy logic.
