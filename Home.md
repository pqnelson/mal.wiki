This is an experiment, a study in _writing_ about code, _études_ in
literate programming with formal methods, using Lisp as the object
language and C as the metalanguage. Using Lisp let's me focus on the
more interesting parts of the interpreter, rather than get bogged down
with lexing and parsing.

# To Do List

## Rewrite, Revise

- [ ] Add unit tests
- [ ] Re-Write using `noweb` literate programming (or something similar)
  - [ ] Support proving correctness using Hoare logic
    - Formally support [ACSL](https://en.wikipedia.org/wiki/ANSI/ISO_C_Specification_Language) (ANSI C Specification Language)
    - Informally support writing theorems/proofs the old fashioned way (by hand)
  - [ ] Support similar chunking as CWEB
- [ ] Re-examine C `struct` polymorphism
  - I think I need to rewrite generically, `struct Foo { LispType type; ...}` to `struct Foo { struct LispVal header; ...}` to adhere to strict aliasing rules (C99, 6.5.7)
  - [PDF on "physical subtyping"](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.47.1127&rep=rep1&type=pdf)

## New Features

- [ ] Write a garbage collector
- [ ] Add _études_ for the various data structures
  - [ ] Linked Lists
  - [ ] Strings
    - [ ] Null terminated
    - [ ] Length prefixed
    - [ ] Using `struct`
    - [ ] As a [rope](https://en.wikipedia.org/wiki/Rope_(data_structure))
  - [ ] Hash maps/tables
  - [ ] Symbols which are interned
  - [ ] Vectors
  - [ ] Dynamic arrays ([`ArrayList`](https://docs.oracle.com/en/java/javase/15/docs/api/java.base/java/util/ArrayList.html) for Java)
- [ ] Optimizations
  - [ ] NaN boxing
  - [ ] Cdr coding optimization

## Study for new directions

- [ ] Consider writing a virtual machine
  - The Lisp Machine appears to be a stack machine (with some shortcuts and warts). Its macroinstructions are the ISA for the Lisp Machine.
  - **Puzzle:** What modifications are necessary to get from an SECD machine to, say, a Symbolics I-machine?
