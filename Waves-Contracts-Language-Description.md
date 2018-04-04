
# Introduction

WavesContracts language is 
 - lazy 
 - strong typed
 - statically typed 
 - expression-based.

Operations and constructs available are:
 - Binary operations: `>=`, `>`, `<`, `<=`, `+`, `&&`, `||`, `==`
 - Lazy сonstants declaration via `let`
 - `if-then-else` clause
 - Accessing fields of any of instances of predifined sctructures via `.`
 - Calls to predefined functions via `(` `)`

Avaliable data types are
 - `Long` 
 - `String`
 - `Boolean`
 - `ByteArray`
 - `Option[T]`
 - Predefined non-recursive data structure like `Transaction`, `Block` etc
 - `Nothing` - "bottom type", no instance of this type can exist

Instances of primitive types can be initialized as follows:
```
 let long = 123 
 let string = "hello"
 let bool = false
 let byteArray = '3P1zVfDFkmy7SmFXQc8UTxBhpX2UBaExTCq'
 let stringOpt = Some("world")
 let noString = None
 let noInt = None
```
### Option[T]

Few words on `Option[T]`:

`Option[T]` can be represented as 
 - `Some(t)` for any `t` of type `T` 
 -  `None`

It is higher-kind data type indicating a possibility of absence of value of inner type. This rather popular construct from functional programming languages(Haskell, Scala, Clojure) nowdays gets included in majority of standard libraries for many popular languages like Java, C#, etc.

# Predefined data structures

1.  `Address` and `AddressOrAlias`(case for recipient) contains `bytes`
2.  `Transaction` contains all possible transaction fields like 
*   `type`: `Long`
*   `id` : `ByteArray`
*   `fee` : `Long`
*   `feeAssetId` : `Option[ByteArray]`
*   `timestamp` : `Long`
*   `amount` : `Long`
*   `bodyBytes` : `ByteArray`
*   `senderPk` : `ByteArray`
*   `assetId` : `Option[ByteArray]`
*   `recipient` : `AddressOrAlias`
*   `proof0` : `ByteArray`
*   `proof1` : `ByteArray`
*   `proof2` : `ByteArray`
*   `proof3` : `ByteArray`
*   `proof4` : `ByteArray`
*   `proof5` : `ByteArray`
*   `proof6` : `ByteArray`
*   `proof7` : `ByteArray`

Note that if transaction doesn't contain certain field, like `PaymentTransaction` doesn't contain `assetId`, the scrpt execution will fail and result in exectution result being `false`. In order to protect from that failure, good practice is to check tx type upront, e.g.
```
if (tx.type == 4) then (tx.assetId == base58'8Pm...') else false
```

In every script, available instances are 
 -  `tx` : `Transaction` 
 -  `height` : `Long`
 -  `None` : `Option[Nothing]`

# Predefined functions
 WavesContracts standard librarty not only contains predefined data types and instances, but also predefined functions that can be called. Some of them are pure, others can access blockchain state.
 - `sigVerify` : `(body: ByteArray, signature: ByteArray, pubKey: ByteArray) => Boolean`
 - `keccack256`, `blake2b256`, `sha256`  : `ByteArray => ByteArray`
 - `extract` : `Option[T] => T`
 - `isDefined` : `Option[T] => Boolean`
 - `Some` : `T` => Option[T]`
 - `size` : `ByteArray => Long`

### Operations on Address
 - `addressFromPublicKey` : `ByteArray => Address`
 - `addressFromString` : `String => Option[Address]`
 - `addressFromRecipient` : `AddressOrAlias => Address`

### Accessing blockchain state and Oracle data
 WavesContracts can access last transacion for a given account address. Note last transaction may or may no exist:
  - `getTransactionById` provides tx in blockchain by id, `ByteArray => Option[Transaction]`
  - [NOT IMPLEMENTED]  `accountBalance`, `accountAssetBalance` provide balance info for any account, `Address => Long`
  - [NOT IMPLEMENTED]  `transactionHeight` provides height of tx in blockchain by id, `ByteArray => Option[Long]`



  
 `DataTransaction` can set/overwrite a typed primitive value for a key on account of sender. These fields can be accessed from WavesContracts via 
 - `getLong`: `(accountAddress: Address, key: String) => Option[Long]`
 - `getBoolean`: `(accountAddress: Address, key: String) => Option[Boolean]`
 - `getByteArray`: `(accountAddress: Address, key: String) => Option[ByteArray]`

# Examples

Here's a complete multisig 2 of 3 example. Keep in mind all `let`s could actually be inlined, they exist only for the sake of readability.
```
let alicePubKey  = base58'B1Yz7fH1bJ2gVDjyJnuyKNTdMFARkKEpV'
let bobPubKey    = base58'7hghYeWtiekfebgAcuCg9ai2NXbRreNzc'
let cooperPubKey = base58'BVqYXrapgJP9atQccdBPAgJPwHDKkh6A8'

let aliceSigned  = if(checkSig(tx.bodyBytes, tx.proof0, alicePubKey  )) then 1 else 0
let bobSigned    = if(checkSig(tx.bodyBytes, tx.proof1, bobPubKey    )) then 1 else 0
let cooperSigned = if(checkSig(tx.bodyBytes, tx.proof2, cooperPubKey )) then 1 else 0

aliceSigned + bobSigned + cooperSigned >= 2
```

For general information on how scripts operate within waves blockchain, please refer to [Waves Smart Contracts page](https://github.com/wavesplatform/Waves/wiki/Waves-Smart-Contracts)