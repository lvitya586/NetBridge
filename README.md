# NetBridge

**Version: v0.1.1**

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

Thank you to everyone who has joined the effort and shared captures so far. Your bus dumps directly help test open hypotheses across real hardware setups.

Further raw logs remain welcome from any installation, especially multi-zone setups or systems with extra BridgeNet modules. Current focus areas include opcode `2038` and fault records (`2002` / `2004`), though captures from other message families help just as much.

If you'd like to contribute, please visit the [BridgeNet/eBUS Raw Log Collection](https://github.com/lvitya586/NetBridge/issues/1#issue-7319037900) issue.

## Sources and Acknowledgements

NetBridge builds on independent community work published before this project began. Special thanks go to the authors and threads that laid the groundwork and inspired deeper analysis:

- **[john30](https://github.com/john30/ebusd)** — creator and maintainer of `ebusd`, `ebusd-configuration`, and `ebusd-esp32`, providing the daemon, firmware, and tooling that make eBUS logging and analysis possible.
- **[ysard](https://github.com/ysard/ebusd_configuration_chaffoteaux_bridgenet)** — Chaffoteaux Mira C Green configuration and reverse engineering, which documented error frames, zone masks, and early opcode notes.
- **[wrongisthenewright](https://github.com/wrongisthenewright/ebusd-configuration-ariston-bridgenet)** — Ariston BridgeNet `ebusd` CSV definitions and message notes that helped guide early protocol analysis.
- **[Home Assistant community](https://community.home-assistant.io/t/ariston-group-integration-via-ebusd/738887)** — the Ariston `ebusd` discussion thread, where users shared live dumps, config snippets, and test results.
- **[gatisvil](https://github.com/gatisvil)** and **[smvicente](https://github.com/smvicente)** — thank you for sharing external bus captures that helped check and refine open hypotheses across different setups.
