# Description

This document describes how the algorithms used in the project to create private and public keys from seed, addresses from public key, blocks and transactions signing. There are all the details of the use of cryptographic algorithms in the project area.

Briefly: in the project to create a cryptographic hashes used `Blake2b256` and` Keccak256` algorithms (in the form of hash chain and separately). `Curve25519` scheme applied to create and verify signatures. `Base58` is used to create the string form of bytes. If you want to create an application, you should find the implementation of these algorithms on your programming language.

# Bytes encoding Base58

In order to ease human readable, all arrays of bytes in the project are encoded by Base58 algorithm with Bitcoin alphabet.

## Example 
The string `teststring` are coded into the bytes `[5, 83, 9, -20, 82, -65, 120, -11]`.
The bytes `[1, 2, 3, 4, 5]` are coded into the string `7bWpTW`.

# Creating a private key from a seed

A seed string is a representation of entropy, from which you can re-create deterministically all the private keys for one wallet. It should be long enough so that the probability of selection was a unrealistic negligible.

In fact, seed can be any array of bytes, but for ease of memorization lite wallet uses [Brainwallet](https://en.bitcoin.it/wiki/Brainwallet), to ensure that the seed is made up of words, that is easy to write down or remember. The app takes the UTF-8 bytes of the string and uses them to create keys and addresses.

For example, seed string `manage manual recall harvest series desert melt police rose hollow moral pledge kitten position add` after reading as UTF-8 bytes and encoding them to Base58 string are coded as `xrv7ffrv2A9g5pKSxt7gHGrPYJgRnsEMDyc4G7srbia6PhXYLDKVsDxnqsEqhAVbbko7N1tDyaSrWCZBoMyvdwaFNjWNPjKdcoZTKbKr2Vw9vu53Uf4dYpyWCyvfPbRskHfgt9q`.

A seed string is involved with the creation of private keys. To create private key, to 4 bytes of int 'nonce' field (big-endian representation), which initially has a value of 0 and increases every time you create the new address, should be prepended to seed bytes. Then we use this array of bytes for calculate hash `blake2b256(keccak256(bytes))`.  This resulting array of bytes we call `account seed`, from it you can definitely generate one private and public key pair. 

Then this bytes hash passed in the method of creating a pair of public and private key of `Curve25519` algorithm. 

## Example

Brainwallet seed string
```
manage manual recall harvest series desert melt police rose hollow moral pledge kitten position add
```

As UTF-8 bytes encoded in Base58
```
xrv7ffrv2A9g5pKSxt7gHGrPYJgRnsEMDyc4G7srbia6PhXYLDKVsDxnqsEqhAVbbko7N1tDyaSrWCZBoMyvdwaFNjWNPjKdcoZTKbKr2Vw9vu53Uf4dYpyWCyvfPbRskHfgt9q
```

Account seed bytes before apply hash function
```
1111xrv7ffrv2A9g5pKSxt7gHGrPYJgRnsEMDyc4G7srbia6PhXYLDKVsDxnqsEqhAVbbko7N1tDyaSrWCZBoMyvdwaFNjWNPjKdcoZTKbKr2Vw9vu53Uf4dYpyWCyvfPbRskHfgt9q
```

Account seed
```
68pUDh8ZUts2WAyc4ia9SwBEfphVxrUYtGkbLu1NJdtb
```

Created private key
```
3kMEhU5z3v8bmer1ERFUUhW58Dtuhyo9hE5vrhjqAWYT
```

Created public key
```
HBqhfdFASRQ5eBBpu2y6c6KKi1az6bMx8v1JxX4iW1Q8
```

# Creating address from public key

Our network address obtained from the public key depends on the byte chainId ('T' for testnet and 'W' for mainnet), so different networks obtained a different address for a single seed (and hence public keys). Creating a byte addresses described in more detail [here](https://github.com/wavesplatform/Waves/wiki/Data-Structures#address).

## Example

For public key
```
HBqhfdFASRQ5eBBpu2y6c6KKi1az6bMx8v1JxX4iW1Q8
```
in mainnet network (chainId 'W') will be created this address
```
3PPbMwqLtwBGcJrTA5whqJfY95GqnNnFMDX
```

# Signing

`Curve25519` is used for all the signatures in the project.

The process is as follows: create the special bytes for signing (for transaction or block, you can find it [here](https://github.com/wavesplatform/Waves/wiki/Data-Structures)), then create a signature using these bytes and the private key bytes.

For the validation of signature is enough signature bytes, signed object bytes and the public key.

Do not forget that there are many valid (not unique!) signatures for a one array of bytes (block or transaction). Also you should not assume that the id of block or transaction is unique. The collision can occur one day! They have already taken place for some weak keys.

# Calculating Transaction Id

Transaction Id is not stored in the transaction bytes and for most of transactions (except Payment) it can be easily calculated from the special bytes for signing using
`blake2b256(bytes_for_signing)`. For Payment transaction Id is just the signature of this transaction.