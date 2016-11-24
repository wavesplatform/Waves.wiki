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
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (  | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Application name length (N) | Byte | 13 | 1 |
| 7 | Application name (UTF-8 encoded bytes) | Bytes | 14 | N |
| 8 | Application version major | Int | 14 + N | 4 |
| 9 | Application version minor | Int | 19 + N | 4 |
| 10 | Application version patch | Int | 23 + N | 4 |
| 11 | Node name length (M) | Byte | 27 + N | 1 |
| 12 | Node name (UTF-8 encoded bytes) | Bytes | 28 + N | M |
| 13 | Node nonce | Long | 28 + N + M | 8 |
