# Binary Data Structures

## Block chain objects

### Address

### 

## Network messages

### Network message structure

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | _Payload_ | Bytes | 17 | N |

Magic Bytes are 0x12, 0x34, 0x56, 0x78.
Payload checksum is first 4 bytes of _FastHash_ of Payload bytes.

### Handshake message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Application name length (N) | Byte | 4 | 1 |
| 3 | Application name (UTF-8 encoded bytes) | Bytes | 5 | N |
| 4 | Application version major | Int | 5 + N | 4 |
| 5 | Application version minor | Int | 9 + N | 4 |
| 6 | Application version patch | Int | 13 + N | 4 |
| 7 | Node name length (M) | Byte | 17 + N | 1 |
| 8 | Node name (UTF-8 encoded bytes) | Bytes | 18 + N | M |
| 9 | Node nonce | Long | 18 + N + M | 8 |
| 10 | Declared address length (K) or 0 if no declared address was set | Int | 26 + N + M | 4 |
| 11 | Declared address bytes | Bytes | 30 + N + M | K |
| 12 | Timestamp | Long | 30 + N + M + K | 8 |
