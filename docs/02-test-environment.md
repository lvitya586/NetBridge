# 2. Test Environment

NetBridge's primary test environment is a real heating system consisting of an **Ariston CARES S 24 boiler and a Sensys HD system controller**.

An **eBUS Adapter Shield C6** is used to observe BridgeNet communication and transmit experimental telegrams. It connects to Home Assistant through **ebusd**. AppDaemon is used to automate targeted protocol experiments, while Python and Excel are used to process and compare the collected data.

During the research, the Sensys controller was configured for different logical roles, and controlled bus-communication experiments were conducted alongside normal system operation. Results from the local system are also compared with communication traces from other BridgeNet configurations.

The following Sensys HD roles and bus addresses were identified:

| Sensys role | Master address | Slave address |
|---|---|---|
| Z0 | `10` | `15` |
| Z1 | `70` | `75` |
| Z2 | `F0` | `F5` |
| Z3 | `01` | `06` |
| Z4 | `11` | `16` |
| Z5 | `31` | `36` |
| Z6 | `71` | `76` |

The table shows addresses associated with alternative roles of the **same Sensys controller**, not devices present simultaneously. **An eBUS-adapter-emulated participant was also used when investigating the Z5 role.**

**The test environment represents one specific system configuration, not the range of configurations that NetBridge aims to support.** The research seeks to derive generalizable, configuration-independent protocol knowledge from these observations.
