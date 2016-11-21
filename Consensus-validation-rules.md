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

