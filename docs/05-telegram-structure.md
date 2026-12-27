# 5. Telegram Structure

## 5.1. General Telegram Structure

BridgeNet uses eBUS communication framing. Application-level commands are identified by two consecutive bytes, represented by NetBridge as a four-digit hexadecimal opcode.

| Field | Size | Description |
|---|---|---|
| `QQ` | 1 byte | Sender's master address |
| `ZZ` | 1 byte | Destination address |
| `PB` | 1 byte | Primary command identifier |
| `SB` | 1 byte | Secondary command identifier |
| `NN` | 1 byte | Payload length |
| `DATA` | NN bytes | Application-level data |
| `CRC` | 1 byte | eBUS checksum |

`Opcode = PB || SB`, for example `20 3C` → `203C`. The opcode appears on the bus as two separate bytes.

Detailed handling of CRC, ACK/NACK, and slave responses belongs to the eBUS protocol; see the [references in Chapter 4](04-ebus-communication-addressing.md#43-further-information).

## 5.2. Interpreting the BridgeNet Payload

The structure of the `DATA` field is determined by the opcode. Different commands may use data fields with different lengths and layouts. Payload bytes are indexed from zero: `D0`, `D1`, `D2`, …, `Dn`.

For each opcode, the lengths, field positions, data types, byte order, meanings of known values, and unidentified fields are documented separately. We do not assume that every multibyte value uses the same byte order.

## 5.3. Example: `203C/203D` Installer-Menu Communication

`203C` initiates a device-related operation, while `203D` carries the associated response data. The following documented telegram examples illustrate querying the Sensys device list.

### 5.3.1. The `203C` Request

```text
70 FE 20 3C 0F
75 33 30 32 33 32 39 59 36 36 38 30 32 01 00
```

| Field | Value | Meaning |
|---|---|---|
| `QQ` | `70` | Sensys Z1 master address |
| `ZZ` | `FE` | Broadcast |
| `PB` | `20` | Primary command |
| `SB` | `3C` | Secondary command |
| `NN` | `0F` | 15-byte payload |
| `D0` | `75` | Target device's slave address |
| `D1–D12` | `33 30 32 33 32 39 59 36 36 38 30 32` | ASCII device identifier |
| `D13` | `01` | Query class |
| `D14` | `00` | Query index |

The ASCII identifier is `302329Y66802`.

**`OBSERVED`:** The 12-byte device identifier matches the identifier advertised by the same device in its `2031` telegram. The `01 00` field pair is associated with querying the device list.

### 5.3.2. The `203D` Response

The documented response example has this payload:

```text
01 00 07
```

| Position | Value | Meaning |
|---|---|---|
| `D0` | `01` | Echo of the request class |
| `D1` | `00` | Echo of the request index |
| `D2` | `07` | Result data |

**`OBSERVED`:** The first two response bytes mirror the `01 00` coordinates of the request. The precise application-level meaning of `07` is not defined here.

**Source limitation:** The request and response are separately documented examples of real telegrams. Their original log timestamps have not been checked to establish that they belong to the same individual transaction. They therefore illustrate the structure, not a temporally verified request-response pair. The byte sequences shown are the application-level frame portions; CRC/ACK is not included.

### 5.3.3. Interpreting the Communication

BridgeNet can identify a specific device even within a broadcast telegram. The eBUS destination is `FE`, while the payload separately contains the target device's slave address and unique identifier. Decoding must therefore distinguish the eBUS sender and recipient, the BridgeNet logical target, and the operation coordinates. Detailed operation types are covered in the Protocol Reference chapter.

## 5.4. Raw and Decoded Telegrams

**Raw telegram:** The original byte sequence observed on the bus.

**Decoded telegram:** A structured representation derived from the raw data that identifies the participants, opcode, and application-level data fields.

Decoding must preserve the original data, timestamp, source and destination addresses, opcode, complete payload, and the interpretation's confidence level (`OBSERVED`, `INFERRED`, `HYPOTHESIS`). This allows the data to be reinterpreted later.
