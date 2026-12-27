# 4. eBUS Communication & Addressing

## 4.1. The Role of eBUS

eBUS is a serial, shared, multi-master communication bus used, among other applications, to exchange data between heating devices. BridgeNet builds on eBUS message transport and addressing. eBUS communication addresses are not the same as BridgeNet logical roles or object identifiers.

## 4.2. eBUS Addressing System

### 4.2.1. Address Categories

eBUS uses one-byte (8-bit) addressing, providing 256 distinct address values.

| Address category | Count | Purpose |
|---|---:|---|
| Master address | 25 | Participants permitted to initiate communication |
| Dedicated slave address | 25 | Response address associated with a master |
| Other slave address | 203 | Slave participants without their own master address |
| Broadcast address | 1 | Messages addressed to all participants |
| Reserved values | 2 | Special protocol control characters |

### 4.2.2. Master Address Formation

eBUS defines 25 valid master addresses. Each hexadecimal digit can only be `0`, `1`, `3`, `7`, or `F`.

| Hex | Binary | Number of set bits |
|---|---|---:|
| `0` | `0000` | 0 |
| `1` | `0001` | 1 |
| `3` | `0011` | 2 |
| `7` | `0111` | 3 |
| `F` | `1111` | 4 |

Combining five possible upper nibbles with five possible lower nibbles yields 25 master addresses.

| Priority class | Master addresses |
|---|---|
| `p0` | `00`, `10`, `30`, `70`, `F0` |
| `p1` | `01`, `11`, `31`, `71`, `F1` |
| `p2` | `03`, `13`, `33`, `73`, `F3` |
| `p3` | `07`, `17`, `37`, `77`, `F7` |
| `p4` | `0F`, `1F`, `3F`, `7F`, `FF` |

The lower nibble determines the priority class.

### 4.2.3. Bus Access Priority

eBUS is a multi-master system. If multiple participants attempt to initiate communication simultaneously, arbitration determines which one can use the bus. A lower priority index means higher bus access priority: `p0 > p1 > p2 > p3 > p4`. Within a class, other address bits determine the arbitration outcome.

For example, `10` has higher priority than `70`; `70` than `F0`; `F0` than `01`; and `37` than `7F`. Address `00` has the highest arbitration priority, and `FF` the lowest.

**Important:** Arbitration priority is not equivalent to the importance of a logical role within BridgeNet.

### 4.2.4. Dedicated Slave Addresses

Each master address has exactly one associated slave address. The formation rule is **Slave = (Master + 0x05) mod 256**.

| Master | Slave | Master | Slave | Master | Slave |
|---|---|---|---|---|---|
| `00` | `05` | `01` | `06` | `03` | `08` |
| `10` | `15` | `11` | `16` | `13` | `18` |
| `30` | `35` | `31` | `36` | `33` | `38` |
| `70` | `75` | `71` | `76` | `73` | `78` |
| `F0` | `F5` | `F1` | `F6` | `F3` | `F8` |
| `07` | `0C` | `17` | `1C` | `37` | `3C` |
| `77` | `7C` | `F7` | `FC` | `0F` | `14` |
| `1F` | `24` | `3F` | `44` | `7F` | `84` |
| `FF` | `04` | | | | |

For `FF`, 8-bit overflow occurs: `0xFF + 0x05 = 0x104 → 0x04`.

### 4.2.5. Other Slave Addresses

In addition to the 25 dedicated slave addresses, eBUS provides another 203 slave addresses. These can be used to address participants without an independent master address. They are obtained from the 256-value address space by excluding the 25 master addresses, 25 associated slave addresses, the broadcast address, and the two reserved values.

### 4.2.6. Reserved and Special Values

| Value | Meaning |
|---|---|
| `FE` | Broadcast address |
| `AA` | SYN, synchronization character |
| `A9` | ESC, escape character |
| `00` | Positive ACK in the appropriate protocol position |
| `FF` | Negative ACK in the appropriate protocol position |

A telegram sent to address `FE` may be received by every bus participant without a direct reply. `AA` and `A9` cannot be used as normal participant addresses. `00` and `FF` are also valid master addresses, so their meaning depends on their position in the protocol.

### 4.2.7. Application of eBUS Addressing in BridgeNet

| Sensys role | Master | Slave | Priority |
|---|---|---|---|
| Z0 | `10` | `15` | p0 |
| Z1 | `70` | `75` | p0 |
| Z2 | `F0` | `F5` | p0 |
| Z3 | `01` | `06` | p1 |
| Z4 | `11` | `16` | p1 |
| Z5 | `31` | `36` | p1 |
| Z6 | `71` | `76` | p1 |

**`OBSERVED`:** These address pairs were identified during Sensys role changes.

**`INFERRED`:** The address sequence of these roles is consistent with the standard eBUS master address table. This alone does not prove that BridgeNet assigns addresses to every logical role using the same rule.

## 4.3. Further Information

NetBridge does not aim to redocument the entire eBUS protocol, but focuses on the information needed to understand BridgeNet. For telegram framing, bus access, and other eBUS technical details, refer to the documentation of the ebusd project developed by john30:

- [john30/ebusd GitHub](https://github.com/john30/ebusd)
- [eBUS background](https://github.com/john30/ebusd/wiki/eBUS-background/HowTos)
