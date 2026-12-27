# 3. BridgeNet Overview

## 3.1. The Role of BridgeNet

BridgeNet is a communication system used in Ariston heating and domestic hot water systems, enabling data exchange and cooperation between controllers, heat generators, and auxiliary devices.

The BridgeNet communication investigated by NetBridge uses the eBUS communication infrastructure. eBUS provides message transport and addressing between devices, while BridgeNet defines application-level messages, objects, and operational relationships.

System behavior does not depend solely on the connected physical devices. Their current configuration, logical roles, and available functions also play a significant part in communication.

## 3.2. Logical System Structure

**Terminology note:** The concepts and names used in NetBridge documentation are not official BridgeNet terminology. They were independently introduced by the project to describe observed communication structures and establish a unified system model. They do not necessarily reflect Ariston's internal terminology or data structures. Where an assigned operational meaning remains unverified, the documentation marks it as `HYPOTHESIS` rather than treating it as an observed fact.

Based on observations, BridgeNet behavior can be described using the following concepts:

| Concept | Meaning |
|---|---|
| Physical Device | A device connected to the bus and capable of independent communication. |
| Logical Family | A logical grouping representing related functions or roles. |
| Role | A function or responsibility performed by a device within the system. |
| Instance | A specific indexed occurrence of a logical role or function. |
| Object | An identifiable representation of data, state, or a configuration parameter related to system operation. |

The relationship between physical devices and logical roles is not necessarily one-to-one. A single physical device can perform several logical roles, while a given role may be assigned to different physical devices in different system configurations.

For example, a Sensys system controller may perform a particular zone-manager role, whereas an Energy Manager may implement several such roles.

Consequently, a role and the heating zone it controls must not automatically be treated as the same entity.

## 3.3. System-Level and Object-Level Communication

Two related areas of operation can be distinguished in BridgeNet communication.

**System-level communication:** Identifies system participants, negotiates configuration, assigns logical roles, and manages relationships between participants. This includes communication processes observed during initialization, device registration, and changes to system topology.

**Object-level communication:** Transfers data, status information, and configuration parameters required for system operation. Objects are distinguished by identifiers. Some object groups use indexed structures, allowing multiple logical instances of the same function to be represented.

These two areas are related: object availability and interpretation may depend on system configuration and the logical roles of its participants.

## 3.4. Dynamic System Configuration

A BridgeNet system's configuration is not necessarily static. Connected devices, their settings, and their logical roles may change. Communication includes mechanisms associated with identifying participants, reinitializing the system, and negotiating topology information.

A fundamental finding of the NetBridge research is that physical bus addresses, logical roles, and object identifiers represent different levels of identification.

By examining the relationships between these levels, the system structure can be reconstructed from observed communication rather than exclusively from predefined device configurations. This forms the basis for a general, configuration-independent BridgeNet system model.
