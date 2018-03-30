While the user writes WavesContracts code in high-level language, Waves Contracts execution engine is a straightforward evaluator of low-level expression tree. In order to achieve that, there're several stages which make text script produce an an execution result. These are:

* Parsing: convert text representation of a contract to untyped AST. At this phase syntax rules are checked.
* Typechecking: Untyped AST is enriched with types, types are checked, according to function signatures. For instance, compiling `3 + false` would result in failure, because `+` function requires two arguments of type `Long`.
* Compiling: Typed AST is reduced to minimal set of operations, which Executor can operate with.
* Evaluating: Evaluator recursively(but in stack-safe way!) traverses low-level typed AST, produced at previous step, returning either exectution result or execution error.

At the moment, Typechecking & Compiling are done in a single recursive traversal phase, but that will probably change when evolving.

## Evaluator

Evaluator operates a typed expression tree within a context. `Context` contains:

 - a map of predefined functions with signatures
 - predefined types, e.g. structures
 - predefined lazy values
 - lazy values that can be calculated upon calls within given tree path

Lazy vals are calculated maximum once.

Base types avalable are: 

 * Bottom type: `NOTHING`
 * Primitive types: `UNIT`, `LONG`, `BYTEVECTOR`, `BOOLEAN`, `STRING`, 
 * Complex types: `TYPEREF(typename)` and `Option(Type)`



## Syntax and Parser Description

## TypeChecker and Compiler

