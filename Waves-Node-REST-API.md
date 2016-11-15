## Address 
### GET /addresses/balance/{address}
Get account balance in WAVES by {address}:
```
  "address" - account's address in Base58 format
```
**Example:**
`{
  "address": "3N3keodUiS8WLEw9W4BKDNxgNdUpwSnpb3K",
  "confirmations": 0,
  "balance": 100945889661986
}`

### GET /addresses/balance/{address}/{confirmations}
Get account balance in WAVES by {address} after {confirmations}:
```
  "address" - account's address in Base58 format
  "confirmations" - N of confirmations
```