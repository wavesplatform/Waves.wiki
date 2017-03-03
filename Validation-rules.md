**_INFO_**

The document is current as of November 29, 2016 (node version 0.3.5).

***

# Account validation

Account is valid then it is a valid Base58 string and the length of corresponding array is 26 bytes.
Version of address (1st byte) is equal to 1.
The network byte (2nd byte) is equal to network ID. The checksum of address (last 4 bytes) is correct.

# Transactions validation

## Transfer transaction

Transfer transaction is valid then:

1. Recipient address is valid. If not, _InvalidAddress_ validation result will be returned.
1. Size of attachment is less or equal then _MaxAttachementSize_ (140 bytes). In other case _TooBigArray_ validation result will be returned.
1. Transaction's amount is more then 0, otherwise _NegativeAmount_ validation result is returned.
1. Transaction's fee is positive, otherwise _InsufficientFee_ validation result is returned.
1. Adding fee to amount does not lead to Long overflow. In case of Long overflow _OverflowError_ validation result will be returned.
1. Transaction's signature is valid, otherwise _InvalidSignature_ validation result is returned.

## Issue transaction

Issue transaction is valid then:

1. Sender's address is valid. If not, _InvalidAddress_ validation result will be returned.
1. Quantity of asset is positive, otherwise _NegativeAmount_ validation result is returned.
1. Transaction's fee is more or equal to _MinFee_(100000000 wavelets = 1 Wave), in other case _InsufficientFee_ validation result is returned.
1. Size of description is less or equal to _MaxDescriptionLength_(1000 bytes), otherwise _TooBigArray_ is returned.
1. Size of name is more or equal to _MinAssetNameLength_ and less or equal to _MaxAssetNameLength_, in other case _InvalidName_ validation result will be returned.
1. Decimals is positive and less or equal to _MaxDecimals_, in other case _TooBigArray_ is returned.
1. Transaction's signature is valid, otherwise _InvalidSignature_ validation result is returned.

## Reissue transaction

Reissue transaction is valid then:

1. Sender's account is valid. Otherwise _InvalidAddress_ validation result is returned.
1. Quantity is positive, in other case _NegativeAmount_ validation result will be returned.
1. Transaction's fee is positive, in other case _InsufficienFee_ result will be returned.
1. Transaction's signature is valid, otherwise _InvalidSignature_ validation result is returned.

## Payment transaction

Payment transaction is valid then:

1. Recipient's address is valid. Otherwise _InvalidAddress_ validation result is returned.
1. Amount is positive, otherwise _NegativeAmount_ validation result is returned.
1. Transaction's fee is positive, in other case _InsufficientFee_ validation result is returned.
1. Adding fee to amount does not lead to Long overflow. In case of Long overflow _OverflowError_ validation result will be returned.
1. Transaction's signature is valid. If not, _InvalidSignature_ is returned.

# Block validations

Block is valid then:

1. Block chain contains referenced block.
1. Block's signature is valid.
1. Block's consensus data is valid.
1. Block's transactions are valid.

## Consensus data validation

Block's consensus data is valid then:

1. Block creation time is no more then _MaxTimeDrift_ (15 seconds) in future.
1. Block's transactions are sorted. This rule works only after 1477958400000 on Testnet and 1479168000000 on Mainnet.
1. Block chain contains parent block or block chain height is equal 1.
1. Block's base target is valid.
1. Block's generator signature is valid.
1. Generator's balance is more or equal then _MinimalEffectiveBalanceForGeneration_ (1000000000000 wavelets). This rule always works on Testnet and works only after 1479168000000 on Mainnet.
1. Block's hit is less then calculated block's target.

## Transactions data validation

Block's transactions are valid then:

1. Creation time of every transaction in block is less then block's creation time no more then on _MaxTxAndBlockDiff_ (2 hours).
1. All transactions are valid against state.

### Transaction validation against state

Transactions are valid then:

1. Transaction is valid by transaction validation rules.
1. If transaction type is PaymentTransaction transaction creation time should be more then creation time of the last transaction of the same type on payer's account. This rule works only after 1477958400000 on Testnet and after 1479168000000 on Mainnet. This rule works only for PaymentTransactions.
1. Transaction creation time more then block's creation time no more then on _MaxTimeForUnconfirmed_ (90 minutes). This limitation works always on Testnet and only after 1479168000000 on Mainnet.
1. Application of transaction to accounts should not lead to temporary negative balance. This rule works after 1479168000000 on Mainnet and after 1477958400000 on Testnet.
1. Changes made by transaction should be sorted by their amount. This rule works on both Mainnet and Testnet after 1479416400000.
1. Application of transaction's amount to current balance should not lead to Long overflow.
1. After application of all block's transactions affected balances should not be negative.

# Unconfirmed Transactions Pool validation

Transaction could be inserted in Unconfirmed Transactions Pool then:

1. Transaction is valid by transaction validation rules.
1. If transaction's fee is more or equal to a minimum fee that was set by the owner of a node.
1. There is a space for a new transaction if Unconfirmed Transactions Pool. By default the pool is limited by 1000 transactions.
1. Unconfirmed Transactions Pool does not contain transaction with the same ID.
1. Transaction created not later then _MaxTimeForUncofimed_ (90 minutes) after the last block was created.
1. Transaction creation time is no more then _MaxTimeDrift_ (15 seconds) in future.
1. Transaction is valid against state. 