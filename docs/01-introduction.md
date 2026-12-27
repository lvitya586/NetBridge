# 1. Introduction

NetBridge is an independent, open reverse-engineering and protocol research project aimed at investigating, understanding, and documenting the operation of the BridgeNet communication system used by Ariston.

The project originated from a practical integration need. While integrating an Ariston heating system into Home Assistant, it quickly became apparent that existing solutions and publicly available protocol knowledge did not provide enough information to understand the system's complete behavior.

The initial objective was to read data from a particular heating configuration and extend its control capabilities. However, the investigation increasingly suggested that BridgeNet communication was considerably more complex and that different devices, roles, objects, and system configurations might share a common operational model.

As a result, the project's objective gradually evolved.

NetBridge no longer focuses on integrating a single device or heating configuration. Instead, it aims to establish a **general, configuration-independent BridgeNet protocol model**.

The research is based on observing and analyzing real eBUS traffic, controlled configuration changes, targeted experiments, and comparisons of communication traces from different systems.

## Project Objectives

NetBridge's longer-term objectives are:

- **Protocol documentation:** Investigate the communication structure, object model, message types, and operational mechanisms of BridgeNet.
- **Automatic system discovery:** Identify bus participants, logical roles, relationships, and available capabilities.
- **Configuration-independent system model:** Provide a unified representation of different device combinations and heating configurations.
- **Home Assistant and MQTT integration:** Support broader monitoring and control of BridgeNet systems.
- **Integration of third-party devices:** Enable devices such as third-party thermostats to interact with BridgeNet systems through Home Assistant.
- **Virtual BridgeNet devices:** Lay the groundwork for software devices and protocol emulation capable of representing BridgeNet participants or functions.
- **Further applications:** Use the discovered system model for more advanced automation, diagnostics, and visualization.

NetBridge does not aim to create yet another integration tied exclusively to specific devices. Instead, it seeks to establish an open technical knowledge base that other developers and researchers can build upon.

## Nature of the Research and Documentation Status

**NetBridge is an unofficial, independent reverse-engineering project.** It is not affiliated with Ariston and does not represent the manufacturer.

The project is intended solely to advance knowledge for research, educational, and interoperability purposes. The documentation is based on original observations, analysis of communication data, experimental results, and conclusions drawn from that evidence.

The goal is to understand and document the protocol independently, not to reproduce manufacturer documentation, firmware, or other copyrighted material.

**The project is currently in an active research phase.** The published information must therefore not be treated as a complete, final, or officially verified protocol specification. New observations may require earlier interpretations to be refined or revised.

The documentation distinguishes between:

- **Observed facts (`OBSERVED`):** Protocol behavior directly identified and documented.
- **Supported inferences (`INFERRED`):** Consistent interpretations derived from multiple observations.
- **Hypotheses (`HYPOTHESIS`):** Possible operational models that require further evidence.

Hypotheses are included only with explicit labels and an account of the available evidence and known limitations.

NetBridge aims to progressively expand the available knowledge of BridgeNet behavior, making it more accurate and reproducible while supporting independent development and interoperability between different systems.
