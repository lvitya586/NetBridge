# 9. Protocol Reference

## 9.1. Using the Reference

This chapter documents the structure and operation of opcodes observed in BridgeNet communication. It draws on controlled experiments with the local system, raw bus logs, and observations from external systems.

Where available, opcode references document function, communication direction, payload and byte fields, concrete telegrams, temporal relationships, and open questions.

The interpretations are not derived from an official manufacturer specification. The labels `OBSERVED`, `INFERRED`, and `HYPOTHESIS` distinguish observations, inferences, and hypotheses.

The first payload byte is designated `D0`, the next `D1`, and so on. The byte order of multibyte values is specified separately in the detailed references.

## 9.2. Overview of Opcode Families

NetBridge research has investigated three functionally distinct areas of communication in greater detail.

| Opcode family | Investigated opcodes | Main functional area |
|---|---|---|
| `200x` | `2000`, `2001`, `200E`, `200F` | Querying objects and returning values and attributes |
| `2010` / `2020` | `2010`, `2020` | Publishing object values and configuration data |
| `203x` | `2031`, `2034`, `2036`, `2038`, `203A`, `203B`, `203C`, `203D` | System discovery, configuration negotiation, structural information, and installer communication |
| `2002 / 2004` | `2002`, `2004` | Fault log queries and live error notices |

This distinction is based on observed communication patterns. Other opcodes, such as `2050` and `2051`, also appear in bus logs. The documented list is not the complete BridgeNet opcode set.

## 9.3. `200x` Object Communication

The full description of `2000`/`200F` object-value queries and `2001`/`200E` object-attribute and value-range queries, including telegrams and field breakdowns:

[**9.3. `200x` Object Communication**](protocol/200x.md)

## 9.4. `2010` / `2020` Object Advertisements

Record classes, value lengths, object examples, and observed relationships for the two opcodes:

[**9.4. `2010` / `2020` Object Advertisements**](protocol/20x0.md)

The shared object model is described in [Chapter 8](08-object-model.md).

## 9.5. `203x` System Communication

Opcode-specific references for system discovery, participant state, structural advertisements, and installer communication:

| Section | Opcode | Reference |
|---|---|---|
| 9.5.1 | `2031` | [Device Identity and Role Advertisement](protocol/2031.md) |
| 9.5.2 | `2034` | [Initialization and State-Transition Records](protocol/2034.md) |
| 9.5.3 | `2036` | [Aggregated Participant State](protocol/2036.md) |
| 9.5.4 | `203A` | [Initialization Wait](protocol/203a.md) |
| 9.5.5 | `203B` | [Presence Advertisement](protocol/203b.md) |
| 9.5.6 | `203C` | [Installer-Menu Requests](protocol/203c.md) |
| 9.5.7 | `203D` | [Installer-Menu Responses](protocol/203d.md) |
| 9.5.8 | `2038` | [Structural and Role-Reference Advertisement](protocol/2038.md) |

## 9.6. 2002 / 2004 Error Communication

Error-history queries (`2002`), live fault appearance/clearance broadcasts (`2004`), scope-bit analysis, and attribution to foundational community research:

**[9.6. 2002 / 2004 Error Communication](protocol/2002-2004.md)**
