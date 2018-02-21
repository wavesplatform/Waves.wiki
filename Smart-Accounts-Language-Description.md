# Introduction

WavesContracts language is 
 - lazy 
 - strong typed
 - statically typed 
 - expression-based.

Operations and constructs available are:
 - Constants declaration via `let`
 - Binary operations: `>=`, `>`, `<`, `<=`, `+`, `&&`, `||`
 - Accessing field of sctructure instance via `.`
 - Calls to predefined functions via `(` `)`

Avaliable data types are
 - `Long` 
 - `String`
 - `Boolean`
 - `ByteArray`
 - `Option[T]`
 - Predefined non-recursive data structure like `Transaction`, `Block` etc
 - `Nothing` - "bottom type", no instance of this type can exist

### Option[T]

`Option[T]` can be represented as 
 - `Some(t)` for any `t` of type `T` 
 -  `None`

It is higher-kind data type indicating a possibility of absence of value of inner type. This rather popular construct from functional programming languages(Haskell, Scala, Clojure) get included in majority of standard libraries for languages like Java, C#, etc.

# Predefined data structures
 - `Transaction` contains all possible transaction fields like 
*   `sender` : `ByteArray`
*   `recipient` : `ByteArray`
*   `assetId` : `ByteArray`
*   `alias` : `String`
*   `id` : `ByteArray`
*   `amount` : `Long`
*   etc

 - `LastBlock` data type contains `timestamp` and `height

