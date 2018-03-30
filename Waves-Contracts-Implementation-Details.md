While the user writes WavesContracts code in high-level language, Waves Contracts execution engine is a straightforward evaluator of low-level expression tree within context. In order to achieve that, there're several stages which make text script produce an an execution result. These are:

* Parsing
* Typechecking & Compiling 
* Evaluating

## Syntax and Parser Description

Parser builds untyped Abstract Syntax Tree(AST) from script text. It produces structures similar to ones that `Evaluator` operate with, but with some extra helpers like `BINARY_OP`, and they are untyped. Only syntax rules are checked at this phase, like correct variable names, function invocation with `()` and so on. 

The syntax doesn't require line breaks(`\n`) or `;`.
The full description goes as follows:
```
number = [+-]?['0'-'9']+
string = """, [1234567890ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-]*, """
byteVector = "base58'", [123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz]* , "'"
binaryOp = expr , ("||" | "&&" | "==" | ">=" | ">" | "+") , expr 
expresssion = binaryOp | atom
varName = {latin-numeric string strating with char, excluding keywords}
let = "let " , varName , "=" , block
block = let? , expr
if = "if" , "(" , block , ")" , "then" , block , "else" , block
ref = varName
getter = ref , "." , varName
functionCall = varName , "(" , expr* , ")"
braces = "(" , block , ")"
atom = if | functionCall | byteVector | string | number | braces | getter | ref
```
All types available are:

 * Bottom type: `NOTHING`
 * Primitive types: `UNIT`, `LONG`, `BYTEVECTOR`, `BOOLEAN`, `STRING`, 
 * Complex types: `TYPEREF(typename)` and `Option(Type)`

User can't create new types, only predefined ones are available. 

Parser generated AST is based on the following constructs:

  * `LET(name, expr)`, to define a variable
  * `REF(name)` to access its value
  * `GETTER(expr, fieldName)` to access field of structure
  * `FUNCTION_CALL(name, argExprs)` to invoke a predefined function within context
  * `IF(clause, ifTrue, ifFalse)` for lazy branching
  * leafs: `CONST_LONG(long)`, `CONST_BYTEVECTOR(byteVector)`, `CONST_STRING(string)`
  * `BINARY_OP(EXPR,OP_KINF,EXPR)`

The last one, `BINARY_OP`, is used exclusively for ease of parsing.

## TypeChecker and Compiler
Untyped AST is enriched with types, types are checked, according to function signatures. 
It operates within a context of type definitions, types of defined values and predefined function signatures. 



An expression operates `BLOCK`, which consists of `EXPR`s. 

Each `EXPR` has a type and is one of: 

  * `LET(name, expr)`, to define a variable
  * `REF(name, resultType)` to access its value
  * `GETTER(expr, fieldName, resultTtype)` to access field of structure
  * `FUNCTION_CALL(name, argExprs, resultType)` to invoke a predefined function within context
  * `IF(clause, ifTrue, ifFalse, resultType)` for lazy branching
  * leafs: `CONST_LONG(long)`, `CONST_BYTEVECTOR(byteVector)`, `CONST_STRING(string)`

These are very similar to those in previous step, but they are typed(for example, Untyped `REF` is enriched with type, derived from right-side expression). This set doesn't include `BINARY_OP` as well, it gets translated to `FUNCTION_CALL`.

This step is important to validate user input so that less mistakes are made: for instance, `3 + false` is valid syntaxically, but typechecker won't compile it, because `+` function requires two arguments of type `Long`.

The output of this stage is exaclty what is put to blockchain.

## Evaluator

Evaluator operates a typed expression tree within a context. It traverses low-level typed AST recursively(but in stack-safe way!), produced at previous step, returning either exectution result or execution error.

`Context` contains:

 - a map of predefined functions with implementation
 - predefined types, e.g. structures
 - lazy values that can be calculated upon calls within given tree path. They cannot be re-defined.

Lazy vals are calculated maximum once.

If evaluator results in exception(for instance, Long Overflow), result of script evaluation is `false`.
