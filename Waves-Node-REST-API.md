## Address 
### GET /addresses
Get list of all accounts addresses in the node's wallet.

**Response:**
```
[
  "3NBVqYXrapgJP9atQccdBPAgJPwHDKkh6A8",
  "3Mx2afTZ2KbRrLNbytyzTtXukZvqEB8SkW7"
]
```

### POST /addresses
Generate a new account address in the wallet. _Requires API_KEY to be provided_

**Request:**
```
```

**Response:**
```
{
  "address": "3Mx2afTZ2KbRrLNbytyzTtXukZvqEB8SkW7"
}
```

### GET /addresses/balance/{address}
Get account balance in WAVES by {address}:
```
  "address" - account's address in Base58 format
```
**Response:**
```
{
  "address": "3N3keodUiS8WLEw9W4BKDNxgNdUpwSnpb3K",
  "confirmations": 0,
  "balance": 100945889661986
}
```

### GET /addresses/balance/{address}/{confirmations}
Get account balance in WAVES by {address} after {confirmations} from now:
```
  "address" - account's address in Base58 format
  "confirmations" - N of confirmations
```

**Response:**
```
{
  "address": "3N3keodUiS8WLEw9W4BKDNxgNdUpwSnpb3K",
  "confirmations": 500,
  "balance": 100945388397565
}
```

## Payment Transactions
### POST /waves/create-signed-payment
Sign payment by provided wallet seed.
**Request:**
```
{
  "recipient": "3Mx2afTZ2KbRrLNbytyzTtXukZvqEB8SkW7",
  "senderWalletSeed": "FQgbSAm6swGbtqA3NE8PttijPhT4N3Ufh4bHFAkyVnQz",
  "timestamp": 1479217631000,
  "senderAddressNonce": 0,
  "amount": 100000000,
  "fee": 100000
}
```

**Response:**
```
{
  "timestamp": 1479217631000,
  "amount": 100000000,
  "fee": 100000,
  "recipient": "3Mx2afTZ2KbRrLNbytyzTtXukZvqEB8SkW7",
  "senderPublicKey": "DZUxn4pC7QdYrRqacmaAJghatvnn1Kh1mkE2scZoLuGJ",
  "sender": "3N3keodUiS8WLEw9W4BKDNxgNdUpwSnpb3K",
  "signature": "2neH3aRvLcoeu21cvW1Cj49DsSpByK67DUVAbU7Gtody2DY1h6moqE4Aio1L7LgEwVb7A3jgD84czCC5mrkd98uW"
}
```

### POST /waves/broadcast-signed-payment
Publish signed payment (created via `/waves/create-signed-payment`) to the network.
**Request:**
```
{
  "timestamp": 1479217631000,
  "amount": 100000000,
  "fee": 100000,
  "recipient": "3Mx2afTZ2KbRrLNbytyzTtXukZvqEB8SkW7",
  "senderPublicKey": "DZUxn4pC7QdYrRqacmaAJghatvnn1Kh1mkE2scZoLuGJ",
  "sender": "3N3keodUiS8WLEw9W4BKDNxgNdUpwSnpb3K",
  "signature": "2neH3aRvLcoeu21cvW1Cj49DsSpByK67DUVAbU7Gtody2DY1h6moqE4Aio1L7LgEwVb7A3jgD84czCC5mrkd98uW"
}
```
**Response params:**
```
"type" - Transaction type (2 for PaymentTransaction)
"id" - Id(hash) of transaction
"fee" - Transaction fee
"timestamp" - Transaction timestamp
"seder" - Sender account's address
"senderPublicKey" - Sender account's public key
"recipient" - Recipient account's address
"amount" - Transaction amount in WAVES
```
**Response JSON params:**
```
{
  "type": 2, -- Transaction Type
  "id": "2neH3aRvLcoeu21cvW1Cj49DsSpByK67DUVAbU7Gtody2DY1h6moqE4Aio1L7LgEwVb7A3jgD84czCC5mrkd98uW",
  "fee": 100000,
  "timestamp": 1479217631000,
  "signature": "2neH3aRvLcoeu21cvW1Cj49DsSpByK67DUVAbU7Gtody2DY1h6moqE4Aio1L7LgEwVb7A3jgD84czCC5mrkd98uW",
  "sender": "3N3keodUiS8WLEw9W4BKDNxgNdUpwSnpb3K",
  "senderPublicKey": "DZUxn4pC7QdYrRqacmaAJghatvnn1Kh1mkE2scZoLuGJ",
  "recipient": "3Mx2afTZ2KbRrLNbytyzTtXukZvqEB8SkW7",
  "amount": 100000000
}
```

## Assets
### GET /assets/balance/{address}
Account's balances for all assets (besides WAVES)
```
  "address" - account's address in Base58 format
```
**Response params:**
```
"address" -  Account's address in Base58 format
"balances" - List of balance objects for assets that the given account has ever
"assetId" - Asset ID in Base58 format
"balance" - Balance of that Asset on account
"issued" - Boolean flag whether this asset was issued by that account
```
**Response JSON params:**
```
{
  "address": "3Mv61qe6egMSjRDZiiuvJDnf3Q1qW9tTZDB",
  "balances": [
    {
      "assetId": "Ax9T4grFxx5m3KPUEKjMdnQkCKtBktf694wU2wJYvQUD",
      "balance": 4879179221,
      "issued": true
    },
    {
      "assetId": "49KfHPJcKvSAvNKwM7CTofjKHzL87SaSx8eyADBjv5Wi",
      "balance": 0,
      "issued": false
    }
  ]
}
```
