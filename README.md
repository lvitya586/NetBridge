# NetBridge

**Version: v0.1**

**Ariston BridgeNet / eBUS Protocol Research and System Discovery**

NetBridge is an independent, unofficial research project dedicated to understanding Ariston BridgeNet communication, device discovery, system architecture, and the object model. Its goal is to develop an observation-based, configuration-independent system model that may eventually support Home Assistant/MQTT integration and virtual BridgeNet participants.

This documentation presents reverse-engineering findings, not an official Ariston specification. Direct observations, supported inferences, and hypotheses requiring further testing are distinguished using `OBSERVED`, `INFERRED`, and `HYPOTHESIS`. Protocol interpretations may change as further experiments are conducted.

### Table of Contents

The following links point to Markdown chapters in the repository's `docs/` directory.

- [Introduction](docs/01-introduction.md) - Introduction, objectives, and research scope
- [Test Environment](docs/02-test-environment.md) - Test environment and devices under investigation
- [BridgeNet Overview](docs/03-bridgenet-overview.md) - BridgeNet overview and conceptual model
- [eBUS Communication & Addressing](docs/04-ebus-communication-addressing.md) - eBUS communication, addressing, and priorities
- [Telegram Structure](docs/05-telegram-structure.md) - Telegram framing and fields
- [System Architecture](docs/06-system-architecture.md) - System architecture
- [System Discovery & Initialization](docs/07-system-discovery-initialization.md) - Discovery, initialization, and recovery
- [Object Model](docs/08-object-model.md) - Object identification, instance indexing, and object families
- [Protocol Reference](docs/09-protocol-reference.md) - Opcodes, telegram structures, and observed behavior

### Independence and Responsibility

NetBridge is not affiliated with Ariston and does not represent the manufacturer's official position.

Experiments involving bus communication and emulated devices may affect the operation of connected equipment. The findings do not constitute manufacturer approval or a safety guarantee.

## Community Contributions

Community-provided eBUS logs are very welcome and can help improve our understanding of the BridgeNet protocol.

Logs from any system configuration are useful, although more complex setups with multiple heating zones, controllers, or additional BridgeNet devices are particularly interesting.

The current research focus is the `2038` opcode, but contributions covering other parts of the protocol are equally appreciated.

If you'd like to contribute, please visit the [BridgeNet/eBUS Raw Log Collection](https://github.com/lvitya586/NetBridge/issues/1#issue-7319037900) issue.