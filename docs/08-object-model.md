# 8. Object Model

## 8.1. Object-Based Operation in BridgeNet

In BridgeNet communication, physical devices and logical objects do not necessarily have a one-to-one relationship.

One physical participant may advertise several objects, while multiple distinct objects may belong to the same functional area.

At least four conceptual levels should therefore be distinguished from bus communication:

| Level | Meaning | Example |
|---|---|---|
| Physical participant | Device communicating on the bus | Boiler, Sensys |
| Logical role | Participant's configured system role | Z0, Z1, Z2 |
| Object | Logical data or functional unit with an identifier | `0990`, `0A90`, `0191` |
| Object advertisement | Object information published by a participant | `2010`, `2020` telegram |

NetBridge does not automatically identify an object with the physical device advertising it.

**`INFERRED`:** BridgeNet object identifiers form a logical namespace partly independent of physical bus addressing.

This may allow the same logical function to be provided by different physical participants in different system configurations.

## 8.2. Object Identifiers, Value Formats, and Advertisement Mechanisms

BridgeNet `2010` and `2020` telegrams publish data associated with object identifiers.

Observed object records consist of a two-byte identifier and a value field whose length depends on the identifier and opcode.

The objects appearing under these two opcodes are not simply two unrelated identifier lists. The investigation found systematic relationships between object identifier ranges, opcode selection, and value-field lengths.

### Object Identifiers and Address Ranges

An object identifier is represented by two bytes:

`Object ID = [High Byte][Low Byte]`

For example:

| Object | High Byte | Low Byte |
|---|---|---|
| `0081` | `00` | `81` |
| `6071` | `60` | `71` |
| `6996` | `69` | `96` |
| `C079` | `C0` | `79` |

Observations indicate that the first byte of the object identifier is related to the value format.

Four record classes were distinguished across the two opcodes:

| Record class | Opcode | Object identifier range | Value length |
|---|---|---|---|
| `2010-S` | `2010` | `00xx–1Fxx`, `C0xx–DFxx` | 2 bytes |
| `2010-L` | `2010` | `40xx–7Fxx` | 3 bytes |
| `2020-S` | `2020` | `00xx–1Fxx`, `C0xx–DFxx` | 1 byte |
| `2020-L` | `2020` | `40xx–7Fxx` | 2 bytes |

The S and L designations distinguish short and long record formats as defined by NetBridge.

**`OBSERVED`:** In the examined object advertisements, the identifier range together with the opcode determined the object value length.

This pattern allows variable-length telegrams containing multiple objects to be parsed consistently.

### Unified Value-Length Model

The four record classes can be expressed using one common relationship.

Let:

- `L` be the object value length in bytes;
- `B` be the length class determined by the object identifier range;
- `O` be the length adjustment associated with the opcode.

The model is:

`L = 1 + B + O`

where:

- `B = 0` for short object ranges and `B = 1` for long ranges;
- `O = 0` for `2020` and `O = 1` for `2010`.

This gives:

| Opcode | Short object | Long object |
|---|---|---|
| `2020` | 1 byte | 2 bytes |
| `2010` | 2 bytes | 3 bytes |

Including the two-byte object identifier, the complete record length is:

`R = 2 + L = 3 + B + O`

This model summarizes the four observed format classes with a single rule.

The formula is a mathematical summary of the identified formats. It does not assert that the BridgeNet implementation literally uses this calculation or that it automatically applies to unexamined object ranges.

### Record Structure Examples

**1. Short `2020` object**

```text
0081 01
```

| Field | Value |
|---|---|
| Object ID | `0081` |
| Value | `01` |
| Value length | 1 byte |
| Record length | 3 bytes |

Object `0081` is associated with selecting the Z1 heating temperature range.

Controlled parameter changes identified these values:

- `00`: low-temperature range, 20–45 °C.
- `01`: high-temperature range, 35–82 °C.

The object was mapped to Sensys installer parameter `4.2.0`.

**2. Long `2020` object**

```text
6071 1603
```

| Field | Value |
|---|---|
| Object ID | `6071` |
| Value | `1603` |
| Value length | 2 bytes |
| Record length | 4 bytes |

**3. Short `2010` object**

```text
0191 0100
```

| Field | Value |
|---|---|
| Object ID | `0191` |
| Value | `0100` |
| Value length | 2 bytes |
| Record length | 4 bytes |

**4. Long `2010` object**

```text
6996 2C0100
```

| Field | Value |
|---|---|
| Object ID | `6996` |
| Value | `2C0100` |
| Value length | 3 bytes |
| Record length | 5 bytes |

Object `6996` was particularly important in establishing the model: its three-byte value structure helped distinguish `2010-L` from `2020-L` records.

### Object Families and Instance Indices

Beyond value formats, functional and instance-related relationships were identified in object identifiers.

Three object ranges are especially important:

| Object group | Z1 example | Z2 example | Z6 example |
|---|---|---|---|
| `xx71–xx76` | `6071` | `6072` | `6076` |
| `Cx79–Cx7E` | `C079` | `C07A` | `C07E` |
| `xx81–xx86` | `0081` | `0082` | `0086` |

A regular offset is visible between the corresponding instance indices of these three ranges.

For the first instance: `71 → 79 → 81`.

For the second: `72 → 7A → 82`.

For the sixth: `76 → 7E → 86`.

**`OBSERVED`:** The three object ranges exhibit the same six-position instance geometry.

**`INFERRED`:** Different functional object families may refer to the same logical instance through different object identifier ranges.

This does not mean that objects with the same instance index represent the same value or function.

For example, `6071`, `C079`, and `0081` relate to different parameters but can be interpreted as data referring to the same logical instance.

### Relationship Between `2010` and `2020`

The difference between the two opcodes is not limited to value-field length.

Functional relationships were also observed between investigated objects.

During a controlled parameter change, for example:

| Object | Opcode | Observed role |
|---|---|---|
| `6271` | `2020` | Configured comfort temperature setpoint |
| `6996` | `2010` | Currently applied temperature setpoint |

After the value of `6271` was changed, the setpoint advertised by `6996` also changed.

This suggests that the two objects may represent different states of the same control process.

A similar relationship was investigated between `6571` and `6197`, involving configuration data and a calculated flow-temperature setpoint.

**`INFERRED`:** `2010` and `2020` may be different data-publication or representation mechanisms within a broader shared object model.

**`HYPOTHESIS`:** `2020` may be more closely associated with configuration data, while `2010` may be more closely associated with operational states and calculated values.

This is not an exclusive distinction and must not be treated as a generally proven semantic definition of the two opcodes.

The exact formats and detailed operation of individual telegrams are covered in Chapter 9, Protocol Reference.

## 8.3. Object Publishers and Functional Responsibility

In BridgeNet, the participant advertising an object is not necessarily the device that performs the physical function associated with that object.

For example, Sensys queries a substantial amount of information directly from the boiler while also advertising its own measured values.

An object advertisement therefore does not, by itself, establish that the publisher fully controls the function represented by the object.

The research distinguishes three concepts:

| Concept | Meaning |
|---|---|
| Publisher | Participant transmitting a telegram associated with the object |
| Provider | Participant actually supplying the object's data or function |
| Manager | Coordination role associated with the object or object group |

The publisher can be identified directly from the telegram source address.

The provider and manager roles, however, cannot always be determined from the telegram alone.

**`INFERRED`:** Object advertisement and functional responsibility can be separated within the system.

Provider and Manager are concepts in the NetBridge internal model, not verified official BridgeNet role names.

## 8.4. Structural Object References

Alongside object advertisements, BridgeNet communication contains telegrams that may relate to the system's logical structure.

`2038` records contain family identifiers, indices, and context values.

Observations suggest that these records may be associated with logical roles and functional responsibility related to objects.

**`INFERRED`:** `2038` may describe part of the system's object structure or relationships between roles.

The precise field semantics and the relationship to `2010`/`2020` object advertisements remain under investigation.

**`HYPOTHESIS`:** Mathematically expressible relationships may exist between the family and instance references in `2038` records and the object identifiers in `2010`/`2020`.

The research also developed a mapping model based on LOW/HIGH components to interpret relationships between structural references and object identifiers consistently.

The model's formulas, applicability conditions, observed matches, and counterexamples are covered in Chapter 9, Protocol Reference.

## 8.5. Relationships Between Objects and Logical Roles

In the BridgeNet object model, the relationship between logical roles and object identifiers cannot be reduced simply to the number of physical devices.

In the local system, the same Sensys advertised different structural family identifiers under different roles.

Observations from an external system indicate that one publisher may advertise several objects associated with different logical contexts.

This suggests that one physical participant may provide information for several logical objects or functional areas.

**`INFERRED`:** Physical devices, configured roles, and managed object sets are distinct concepts in the BridgeNet logical object model.

This separation is particularly important for configuration-independent system discovery.

The logical system model should therefore not assign every object directly and exclusively to the physical device advertising it.

Instead, it should track separately:

- The physical participant's identifier and communication address.
- Its observed or configured logical role.
- The object identifier.
- The participant advertising the object.
- Known or hypothesized relationships between the object and logical role.
- The observations supporting each relationship and their confidence levels.

## 8.6. Object Discovery and Interpretation of Missing Advertisements

BridgeNet object advertisements do not necessarily cover every object that could theoretically exist in the system.

The observed object set may depend on system configuration, active roles, and functions actually managed by participants.

The following states must therefore be distinguished:

| State | Meaning |
|---|---|
| Observed | The object identifier actually appeared in bus communication |
| Inferred | The object's existence can be inferred from other observations |
| Not observed | The object was not seen during the observation period |
| Not supported | A controlled capability probe established that the function is not supported |

**Not observed** is not equivalent to **Not supported**.

For example, if a publisher advertises only three `xx90` objects, this does not imply that additional indices do not exist.

The participant may simply manage only three active logical objects.

**`INFERRED`:** Object advertisements may provide only a partial view of the configuration actually in use, rather than the complete supported object catalog.

This distinction is fundamental to automatic, configuration-independent system discovery.
