# Binary Data Structures

## Block chain objects

### Address

### 

## Network messages

### Network message structure

All network messages shares the same structure except the Handshake.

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

Handshake is used to start communication between two nodes.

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
| 11 | Declared address bytes (if length is not 0) | Bytes | 30 + N + M | K |
| 12 | Timestamp | Long | 30 + N + M + K | 8 |

### GetPeers message

GetPeers message is sent when sending node wants to know of other nodes on network.

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x01) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |

### Peers message

Peers message is a reply on GetPeers message.

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x02) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Peers count (N) | Int | 13 | 4 |
| 7 | Peer #1 IP address | Bytes | 17 | 4 |
| 8 | Peer #1 port | Int | 21 | 4 |
| ... | ... | ... | ... | ... |
| 6 + 2 * N - 1 | Peer #N IP address | Bytes | 13 + 8 * N - 4 | 4 |
| 6 + 2 * N | Peer #N port | Int | 13 + 8 * N | 4 |

### GetSignatures message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x14) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Block IDs count (N) | Int | 13 | 4 |
| 7 | Block #1 ID | Bytes | 17 | 64 |
| ... | ... | ... | ... | ... |
| 6 + N | Block #N ID | Bytes | 13 + 64 * N - 60 | 64 |

### Signatures message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x15) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Block signatures count (N) | Int | 13 | 4 |
| 7 | Block #1 signature | Bytes | 17 | 64 |
| ... | ... | ... | ... | ... |
| 6 + N | Block #N signature | Bytes | 13 + 64 * N - 60 | 64 |

### GetBlock message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x16) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Block ID | Bytes | 17 | 64 |

### Block message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x17) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Block bytes (N) | Bytes | 17 | N |

### Score message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x18) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Score (N bytes) | BigInt | 17 | N |

### Transaction message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x19) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Transaction (N bytes) | Bytes | 17 | N |

### Checkpoint message

| # | Field name | Type | Position | Length |
| ---: | :--- | :---: | ---: | ---: |
| 1 | Packet length (BigEndian) | Int | 0 | 4 |
| 2 | Magic Bytes | Bytes | 4 | 4 |
| 3 | Content ID (0x64) | Byte | 8 | 1 |
| 4 | Payload length | Int | 9 | 4 |
| 5 | Payload checksum | Bytes | 13 | 4 |
| 6 | Checkpoint items count (N) | Int | 13 | 4 |
| 7 | Checkpoint #1 height | Long | 17 | 8 |
| 8 | Checkpoint #1 signature | Bytes | 25 | 64 |
| ... | ... | ... | ... | ... |
| 6 + 2 * N - 1 | Checkpoint #N height | Long | 13 + 72 * (N - 1) + 4 | 8 |
| 6 + 2 * N | Checkpoint #N signature | Bytes | 13 + 72 * (N - 1) + 12 | 64 |
