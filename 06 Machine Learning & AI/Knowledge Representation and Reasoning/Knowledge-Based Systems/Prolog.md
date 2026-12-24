---
title: "Prolog"
domain: "Machine Learning & AI"
course: "Knowledge Representation and Reasoning"
course_code: "TC2033"
course_name: "Knowledge-Based Systems"
course_unit: "Actividad 4.1 - Razonamiento en Logica de Primer Orden y Prolog"
unit: "Knowledge-Based Systems"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "TC2033 Actividad 4.1 and Evidencia 1 (project brief); Russell & Norvig, AIMA 4e, ch. 9"
tags: [knowledge-based-systems, logic-programming, prolog]
---
## Definition
**Prolog** is a logic programming language. A program is a set of definite clauses ([[Horn Clause]]) and running it means asking a query, which Prolog tries to prove by [[Backward Chaining]]. You state what is true, and the interpreter searches for a proof.

```prolog
parent(ana, luis).                          % fact
parent(luis, eva).
ancestor(X, Y) :- parent(X, Y).             % rule: head :- body
ancestor(X, Y) :- parent(X, Z), ancestor(Z, Y).

?- ancestor(ana, Y).                        % query
Y = luis ;
Y = eva.
```

| Prolog | Logic |
|---|---|
| `:-` | $\leftarrow$ |
| `,` | $\land$ |
| `;` | $\lor$ |
| lowercase name, `ana` | constant or predicate |
| Capitalised name, `X` | variable |
| `_` | variable whose value is ignored |
| `\+ G` | "`G` cannot be proved" |

## Properties
### Execution model
1. Take the leftmost goal.
2. Try the clauses in the order written. Unify the goal with the clause head ([[Unification]]).
3. Replace the goal by the clause body and continue.
4. On failure, **backtrack**: undo the bindings made since the last choice and try the next clause.

This is depth-first search over SLD resolution. Variables in a query are answered by the bindings of the successful proof, and `;` asks for the next one.

### Declarative meaning versus procedural behaviour
Reordering clauses or goals does not change what the program *means*, but it can change whether it *terminates*. The version below never answers, because its first goal is again `ancestor(ana, _)`:

```prolog
ancestor(X, Y) :- ancestor(X, Z), parent(Z, Y).   % left recursion: loops
ancestor(X, Y) :- parent(X, Y).
```

Rule of thumb: base case first, recursive call last.

### Negation as failure
`\+ G` succeeds when `G` cannot be proved. This matches logical negation only under the **closed-world assumption**: what is not derivable is false. It makes Prolog non-monotonic, because adding a fact can remove a conclusion (contrast [[Logical Entailment]]).

It also needs its variables bound first:

```prolog
bird(tweety).  bird(pingu).  penguin(pingu).
flies(X)  :- bird(X), \+ penguin(X).     % ?- flies(X).   X = tweety.
flies2(X) :- \+ penguin(X), bird(X).     % ?- flies2(X).  false.
```

In `flies2`, `X` is unbound when `\+ penguin(X)` runs, so it asks whether there is *no penguin at all*, and fails.

### The cut
`!` always succeeds and commits to the choices made so far in the current clause: later clauses of the same predicate and earlier alternatives in the body are discarded.
- A **green cut** only prunes branches that would fail anyway.
- A **red cut** changes the answers, so the program no longer reads correctly as logic.

```prolog
max(X, Y, X) :- X >= Y, !.      % wrong: ?- max(3, 2, 2). succeeds
max(_, Y, Y).

max2(X, Y, M) :- X >= Y, !, M = X.   % correct: bind the output after the cut
max2(_, Y, Y).
```

### Differences from first-order logic
- Unification skips the occurs check, so `X = f(X)` succeeds.
- Different constants denote different objects, and unlisted facts are treated as false.
- `X is 2 + 3` evaluates arithmetic, whereas `X = 2 + 3` only unifies `X` with the term `2+3`.
- Disjunctive conclusions such as $p\to(q\lor r)$ cannot be written as a clause.

## Examples
### Colonel West (Actividad 4.1)
A direct transcription of the clauses in [[Resolution Refutation]]:

```prolog
criminal(X) :- american(X), weapon(Y), sells(X, Y, Z), hostile(Z).
sells(west, X, nono) :- missile(X), owns(nono, X).
weapon(X)  :- missile(X).
hostile(X) :- enemy(X, america).

owns(nono, m1).
missile(m1).
american(west).
enemy(nono, america).

?- criminal(X).
X = west.
```

The Skolem constant $M_1$ becomes the atom `m1`. The negated goal is not written: asking the query is what adds it.

### A yes/no diagnosis program (pattern for Evidencia 1)
The project asks for a system that questions the user, handles several illnesses and is more than one long AND per illness. The pattern below groups symptoms by category, asks each question once, and stores the answers.

```prolog
:- dynamic known/2.

% symptom(Symptom, Category)
symptom(fever, general).          symptom(fatigue, general).
symptom(cough, respiratory).      symptom(runny_nose, respiratory).
symptom(sneezing, respiratory).   symptom(sore_throat, respiratory).
symptom(nausea, digestive).       symptom(diarrhea, digestive).

% illness(Illness, Category, KeySymptoms)
illness(common_cold, respiratory, [runny_nose, sneezing]).
illness(flu, respiratory, [fever, fatigue, cough]).
illness(pharyngitis, respiratory, [sore_throat, fever]).
illness(gastroenteritis, digestive, [nausea, diarrhea]).

% ask each question at most once and remember the answer
has(S) :- known(S, Answer), !, Answer == yes.
has(S) :- format("Do you have ~w? (yes/no) ", [S]),
          read_term(Answer, []),
          assertz(known(S, Answer)),
          Answer == yes.

affected(Category) :- symptom(S, Category), has(S), !.

diagnosis(I) :- illness(I, Category, Symptoms),
                affected(Category),
                forall(member(S, Symptoms), has(S)).
```

Answering `no.` to cough and `yes.` to runny nose and sneezing gives `I = common_cold` after three questions. The knowledge (facts `symptom/2` and `illness/3`) is separate from the reasoning (the three rules), so adding an illness means adding one fact. Between consultations, clear the memory with `retractall(known(_, _))`.

This is a toy: real diagnosis needs graded evidence, not all-or-nothing symptoms. See [[Expert System]] for certainty factors and [[Bayesian Network]] for the probabilistic approach.

## See also
[[Backward Chaining]], [[Horn Clause]], [[Unification]], [[Resolution Refutation]], [[Expert System]], [[First-Order Logic]], [[Depth First Search]]
