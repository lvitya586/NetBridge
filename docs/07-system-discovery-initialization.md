# 7. System Discovery & Initialization

## 7.1. Standalone Boiler Initialization

The boiler in the local system can operate as an independent BridgeNet participant without a separate system controller.

In this configuration, it uses master address `37` and slave address `3C`.

The following communication steps are observed during standalone initialization:

| Order | Opcode | Observed event |
|---|---|---|
| 1 | `2034/01` | Announcement of the boiler's initialization state |
| 2 | `2031` | Advertisement of the boiler's device identity and role information |
| 3 | `203A` | Ordered waiting/timing sequence |
| 4 | `203B` | Presence advertisement for the boiler's communication endpoint |

`2034/01` is associated with the initial state announcement in the observed startup process.

The `2031` telegram contains the boiler's device identifier and slave endpoint.

This is followed by `203A`, which appears as an ordered sequence of 51 elements ending with `FE`.

**`203A` as a waiting timer**

In NetBridge research, the `203A` sequence is interpreted not as a simple address scan but as an interruptible waiting mechanism used during initialization.

Observations indicate that:

- The sequence traverses values in a defined order.
- A complete traversal ends with `FE`.
- Registration and configuration telegrams from other participants may appear while the sequence is running.
- Certain events may interrupt the process or initiate another initialization phase.

**`INFERRED`:** `203A` may represent an initialization window during which participants can appear and configuration information can be negotiated.

Its interruptibility is particularly significant: the sequence is not necessarily a fixed address query that must always run to completion.

The complete list of sequence bytes is provided in Chapter 9, Protocol Reference.

## 7.2. Sensys Connection and Formation of a Shared System

When a Sensys system controller joins the BridgeNet bus, the system establishes a shared configuration state following the appearance of the new participant.

Controlled experiments indicate the following steps.

**1. Participant appearance**

Sensys begins communicating at the eBUS address corresponding to its configured role.

For example, in role Z2 it uses the `F0/F5` address pair.

The device announces its presence through initialization and state telegrams.

**2. Device identification**

Participants announce their identifiers and role information through `2031` telegrams.

The identities, communication endpoints, and logical roles of the boiler and Sensys can therefore be identified from bus communication.

**3. Waiting cycle and interruption**

During initialization, the `203A` sequence provides the observed waiting phase.

It does not always run uninterrupted to completion.

Events associated with the appearance of participants or configuration changes may interrupt the current cycle, followed by a new initialization phase.

This is consistent with a model in which `203A` is not solely an address-scanning mechanism, but provides a time window for establishing system configuration.

**4. Formation of shared participant state**

The discovery phases are followed by `2036` aggregated state advertisements.

The boiler and Sensys publish aggregate values associated with the same established participant configuration.

For the boiler and a Z2 Sensys:

`0x3C + 0xF5 = 0x0131`

The value appears in little-endian byte order as `31 01` in the telegram.

Once the shared state is established, normal system communication resumes.

## 7.3. Two Initialization Phases

Controlled system startups and role changes show initialization divided into two consecutive discovery phases.

Two complete `203A` sequences were observed in the investigated cases.

`2036/D0=00` records appeared after the first sequence, and `2036/D0=01` records after the second.

| Phase | Observed event | Result |
|---|---|---|
| Start of initialization | `2034`, `2031` | Identification of participants and roles |
| First waiting cycle | `203A` | First configuration-negotiation window |
| First aggregation | `2036/D0=00` | Participant-group aggregation |
| Second waiting cycle | `203A` | Second configuration-negotiation window |
| Second aggregation | `2036/D0=01` | Second aggregated state |
| Normal operation | Periodic communication | Maintenance of the established configuration |

Between the two waiting cycles, the system state may already be partly established even though initialization is not yet complete.

Because `203A` may be interrupted or restarted, initialization duration can vary.

**Waiting-cycle interruption and recovery**

Controlled experiments with the virtual Z5 participant showed that incorrect or incomplete registration communication can interrupt a `203A` waiting cycle.

**`OBSERVED`:** In several such cases, recovery began after approximately **30 `203A` telegrams**, with `2034/0B` records appearing.

This supports the interpretation that `203A` is not merely an immutable address-scanning sequence, but an initialization mechanism that can be interrupted depending on system state.

The 30-telegram observation is not a fixed threshold applicable to every configuration; it is a pattern observed in the investigated experimental conditions.

## 7.4. Sensys Role Changes

Changing the logical role of Sensys triggers system reinitialization.

Several controlled changes between Sensys roles Z0–Z6 were performed during the research.

A role change can be initiated through installer-menu communication.

The observed process is:

- Sensys operates at the bus address corresponding to its previous role.
- A new role is selected through a `203C` telegram.
- The `203D` response acknowledges the operation.
- Sensys restarts.
- Sensys reappears at the eBUS address corresponding to its new role.
- The participants repeat the waiting and configuration-negotiation processes.
- The system resumes operation based on the new participant state.

The boiler may also restart during a role change, so the process is not limited to a local Sensys configuration update.

An important characteristic is that the same physical Sensys appears at a new communication address while its device identity remains unchanged.

## 7.5. Virtual Participant Registration and Recovery

In NetBridge research, a virtual Sensys-like Z5 participant was created using the eBUS adapter.

The experiment aimed to investigate which communication steps are required for BridgeNet to accept a new participant.

The initial configuration was:

| Participant | Master | Slave |
|---|---|---|
| Boiler | `37` | `3C` |
| Physical Sensys Z2 | `F0` | `F5` |
| Virtual Z5 | `31` | `36` |

**1. Appearance of the virtual participant**

The virtual Z5 appeared through the eBUS adapter using the communication address assigned to the Z5 role.

Sensys-like identity and state telegrams were transmitted during the experiments.

The virtual participant also appeared in the physical Sensys installer menu.

**2. Device identity advertisement**

The virtual participant advertised its device identity, communication endpoint, and role identifier through a `2031` telegram.

In the successful experiment, the virtual `2031` advertisement occurred in two separate initialization windows.

This is particularly important because the second identity advertisement was missing in one earlier unsuccessful experiment.

**3. Participation in shared configuration negotiation**

The virtual Z5 transmitted a `2036` aggregated state advertisement consistent with those of the real participants.

The sum of the three participants' slave addresses is:

`0x3C + 0xF5 + 0x36 = 0x0167`

In the successful experiment, the virtual participant transmitted this `2036/D0=00` payload:

```text
00 67 01 02 36
```

Fields D1–D2 contained the aggregate address value for the three participants, D3 contained the index associated with the three-participant configuration, and D4 contained the virtual participant's slave address.

The real participants published aggregate data corresponding to the same three-participant configuration.

**4. Acceptance of the virtual participant**

After successful initialization, the system continued operating with three participants.

The virtual Z5 did not appear for just a single telegram; it became part of the shared configuration state.

The experiment showed that the system does not accept a new participant solely on the basis of one device identity advertisement.

In the investigated case, successful integration also required identity advertisement within the initialization windows and consistent publication of the shared aggregate state.

**Unsuccessful registration experiments**

During development of the virtual Z5, several experiments used identity or aggregate-state advertisements whose timing, repetition, or content differed from the communication expected by the system.

In these cases, the system did not maintain the three-participant configuration and instead entered reinitialization or recovery.

`2034/0B` records appeared during recovery and were associated with renegotiation of participant state.

Compared with the successful experiment, particularly important differences were the `2031` identity advertisement in both initialization windows and the correct `2036` aggregate state.

**5. Recovery and removal of the virtual participant**

The successfully established three-participant configuration later reverted to the two real participants without any additional manual intervention.

The reversion was preceded by a boiler `2034/01` telegram, followed by further initialization and recovery communication.

The previous aggregate value `0167` was replaced by `0131` again.

The virtual Z5 thus disappeared from the shared participant state.

**`OBSERVED`:** The virtual Z5 did not transmit `2038` telegrams. Approximately 30 minutes after the successful establishment of the three-participant configuration, the system returned to the two-real-participant state without manual intervention.

**`HYPOTHESIS`:** The `0708` value observed in `2038` telegrams, which corresponds to **1800 seconds or 30 minutes** when interpreted as big-endian, matches the reversion time in the virtual Z5 experiment. This may indicate a relationship with a system timing or grace-period mechanism.

No controlled experiment has yet been performed in which the virtual participant also transmitted appropriate `2038` telegrams. The causal role of this proposed relationship therefore remains unverified.

## 7.6. Maintaining System State

After initialization, BridgeNet participants continue to publish periodic system information.

Two timing mechanisms were particularly significant in the research:

| Opcode | Observed periodicity | Related information |
|---|---|---|
| `203B` | Approximately 5 minutes | Presence advertisement for the communication endpoint |
| `2038` | Approximately 30-minute timescale | Repeated publication of structural, family, and instance information |

`203B` telegrams identify the participant's communication endpoint and recur approximately every five minutes in the local system.

`2038` records contain information associated with the system's logical structure and also recur during normal operation.

The two-byte value `07 08` observed in `2038` records, interpreted as big-endian, is:

**`0x0708 = 1800`**

This corresponds to exactly 30 minutes.

In the virtual Z5 experiment, the successfully established three-participant configuration reverted to the two-real-participant state after approximately 1800 seconds.

**`HYPOTHESIS`:** The `0708` field may represent an 1800-second timer or grace period related to maintaining the system's participant state.

The approximately five-minute recurrence of `203B` and the hypothesized 30-minute timing mechanism associated with `2038` may therefore indicate two system-supervision processes operating on different timescales.
