While the user writes WavesContracts code in high-level language, Waves Contracts execution engine is a straightforward evaluator of low-level expression tree. In order to achieve that, there're several stages which make text script produce an an execution result. These are:

* Parsing
* Typechecking & Compiling 
* Evaluating

## Syntax and Parser Description

Parser builds untyped AST from script text. It operates similar structures as `Evaluator` with some extra helpers like `BINARY_OP`, but they are untyped. Only syntax rules are checked at this phase, like correct variable names, function invocation with `()` and so on.

## TypeChecker and Compiler
 Untyped AST is enriched with types, types are checked, according to function signatures. For instance, `3 + false` is valid syntaxically, but typechecker won't compile it, because `+` function requires two arguments of type `Long`. Then typed AST is reduced to smaller set of typed operations, which Executor can operate with.

## Evaluator

Evaluator operates a typed expression tree within a context. It traverses low-level typed AST recursively(but in stack-safe way!), produced at previous step, returning either exectution result or execution error.

`Context` contains:

 - a map of predefined functions with signatures
 - predefined types, e.g. structures
 - predefined lazy values
 - lazy values that can be calculated upon calls within given tree path. They cannot be re-defined.

Lazy vals are calculated maximum once.

Base types avalable are: 

 * Bottom type: `NOTHING`
 * Primitive types: `UNIT`, `LONG`, `BYTEVECTOR`, `BOOLEAN`, `STRING`, 
 * Complex types: `TYPEREF(typename)` and `Option(Type)`

An expression operates `BLOCK`, which consists of `EXPR`s. 

Each `EXPR` has a type and is one of: 

  * `LET(name, expr)`, to define a variable
  * `REF(name, resultType)` to access its value
  * `GETTER(expr, fieldName, resultTtype)` to access field of structure
  * `FUNCTION_CALL(name, argExprs, resultType)` to invoke a predefined function within context
  * `IF(clause, ifTrue, ifFalse, resultType)` for lazy branching
  * leafs: `CONST_LONG(long)`, `CONST_BYTEVECTOR(byteVector)`, `CONST_STRING(string)`
