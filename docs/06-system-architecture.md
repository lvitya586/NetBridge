# 6. System Architecture

## 6.1. Layers of the BridgeNet System

The BridgeNet system architecture cannot be described merely by listing the devices connected to the bus.

Observed communication suggests several related levels of identification and operation:

| Layer | Description |
|---|---|
| **Physical device** | Equipment actually connected to the bus, such as a boiler or system controller. |
| **Communication participant** | A communication endpoint identified through eBUS addresses. |
| **Logical role** | A task or function performed within the system. |
| **Logical family and instance** | A model used to identify related functions and their individual occurrences. |
| **Object** | A representation of operating values, states, and configuration parameters. |

These layers do not necessarily have one-to-one relationships.

A physical device may implement multiple logical functions, and a single communication participant may publish data associated with several logical instances.

NetBridge therefore treats physical topology and logical system structure separately.

## 6.2. Physical Devices and Communication Participants

In BridgeNet communication, eBUS addresses identify the actual senders and recipients of messages.

NetBridge distinguishes between:

- The physical device implementing the communication.
- The master address from which the device initiates telegrams.
- The slave address associated with the device's communication endpoint.
- The logical roles advertised by the device.

For example, a Sensys HD can be configured for different roles. Changing its role also changes its communication address, while the physical device remains the same.

**`OBSERVED`:** Sensys roles Z0–Z6 have distinct eBUS address pairs, documented in Chapters 2 and 4.

The appearance of a new bus address therefore does not, by itself, prove that a new physical device has been connected.

Similarly, a communication address must not be treated as a permanent identifier of a physical device.

## 6.3. Logical Roles

A logical role represents a function performed by a device within the system.

BridgeNet communication includes data that indicates not only device identity but also the role implemented by a participant.

The `2031`, `2034`, and `203D` telegrams have been particularly useful for investigating these relationships.

**`OBSERVED`:** In Sensys Z1–Z6 configurations, the role identifier field of the `2031` telegram follows this single-bit pattern:

| Role | Role value |
|---|---|
| Z1 | `02` |
| Z2 | `04` |
| Z3 | `08` |
| Z4 | `10` |
| Z5 | `20` |
| Z6 | `40` |

Z0/Master 1 and certain other participants may use different role values, such as `FE`.

**Important:** These values are not eBUS addresses. They relate to application-level role identification in BridgeNet.

Roles do not necessarily correspond directly to individual physical heating zones.

For example, a device may provide logical functions associated with the operation of several zones.

## 6.4. Logical Families and Instances

The presence of indexed logical structures is an important aspect of BridgeNet system architecture.

NetBridge uses the terms *Logical Family* and *Instance* to describe them.

These are modeling terms introduced during the research, not official Ariston terminology.

In `2038` telegrams, a structure can be observed in which the family identifier and the index within that family appear in separate fields.

The following family identifiers were identified or incorporated into the observed numbering model:

| Logical role or context | Family ID | Origin |
|---|---|---|
| General/base role (candidate) | `5A` | Numbering model; possible connection to `2034` |
| Sensys Z0 | `64` | Local system |
| Sensys Z1 | `6E` | Local system |
| Sensys Z2 | `78` | Local system |
| Sensys Z3 | `82` | Local system |
| Sensys Z4 | `8C` | Local system |
| Sensys Z5 | `96` | Local system |
| Sensys Z6 | `A0` | Local system |
| External system, participant `7F` | `C8` | Observed in an external BridgeNet configuration |

The family identifiers follow a sequence with increments of ten in decimal representation.

**`INFERRED`:** A generalized relationship fitting the observed values is:

**`FamilyID = 90 + 10 × FamilyIndex`**

where:

- `FamilyIndex = 0` gives `FamilyID = 90 = 0x5A`.
- `FamilyIndex = 1` gives `FamilyID = 100 = 0x64` (Sensys Z0).
- `FamilyIndex = 2` gives `FamilyID = 110 = 0x6E` (Sensys Z1).
- `FamilyIndex = 6` gives `FamilyID = 150 = 0x96` (Sensys Z5).
- `FamilyIndex = 7` gives `FamilyID = 160 = 0xA0` (Sensys Z6).
- `FamilyIndex = 11` gives `FamilyID = 200 = 0xC8` (external system).

Thus, Sensys roles Z0–Z6 correspond to family indices 1–7 in this model.

The `C8` family identifier fits the same numbering scheme, but this alone does not imply that the associated device implements a continuation of the Sensys roles.

The formula describes an observed numbering pattern. It has not been demonstrated that the internal BridgeNet implementation actually performs this calculation.

**The `5A` identifier and its relationship to `2034`**

The starting value of the family numbering model is `5A` (90 decimal).

This value also appears in another BridgeNet communication mechanism: `5A` is among the record types observed in the D1 field of opcode `2034`.

During the research, `2034/5A` records appeared repeatedly in connection with system configuration changes and reinitialization processes.

**`OBSERVED`:** The value `5A` does occur in the D1 field of `2034`.

**`HYPOTHESIS`:** A semantic relationship may exist between the `2034/5A` record type and the `5A` starting value of the logical family identifiers. `5A` might represent a general logical role or system function on which additional indexed families are based.

The numerical equality of the two fields does not, by itself, prove that they have the same meaning.

NetBridge therefore documents this as a possible architectural relationship, not a verified protocol rule.

**Indexing within a family**

Indices within a family distinguish multiple logical entries belonging to that family.

For example, some `2038` record types contain hexadecimal indices `01`–`10`, representing 16 distinct positions.

The exact functional meaning of these indices is not known in every case.

## 6.5. Participants Implementing Multiple Roles

Comparisons between different BridgeNet configurations suggest that the relationship between physical participants and logical functions is not necessarily one-to-one.

Some devices may publish data associated with several logical instances.

For example, in an external system examined during the research, a single master address `7F` published several `2038` records with different indices under the same `C8` family.

This suggests that one communication participant may represent multiple logical functions or instances.

Logical instances do not necessarily correspond to independent physical devices or heating zones.

NetBridge therefore represents physical participants, logical families, and individual instances as separate entities and models their relationships explicitly.

The discovery of system participants, logical roles, and relationships from communication, along with the mechanisms by which topology is established and changes, is covered in Chapter 7, System Discovery & Initialization.
