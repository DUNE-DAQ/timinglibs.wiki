## Overview
In PD-II/DUNE, external electrical signals will be timestamped using one or more hardware signals interfaces (`HSI`). A `HSI` is a fully fledged timing endpoint. It receives clock and timing data from the timing master. It maintains a synchronised 64 bit timestamp counter.

The timing system `HSI` implementation detects leading or failing or both (configurable) edges on incoming electrical signal wires. If an edge detected on one or more signal wires, an “event” is stored in a buffer containing a bitfield of which signals had an edge and the current timestamp. The `HSI` event buffer is read out by a DUNE DAQ module, `HSIReadout`. The module periodically reads out the stored data from the firmware and sends a `HSIEvent` message to the DUNE trigger. 

## Configurations
The timing system `HSI` implementation can exist in two different hardware configurations described below.

### Timing master and HSI in one physical device
Timing master and HSI can live inside the same hardware. HSI receives timing datastream internally (inside FPGA). This configuration is supported by the timing system `TLU`, where an electrical signal can be fed in via a LEMO-00 50-Ohm ground terminated input.

![timing master and HSI in one](https://raw.githubusercontent.com/DUNE-DAQ/timinglibs/develop/docs/hsi_in_timing_hw.png)

### Timing master and HSI in separate physical devices
The `HSI` firmware block can also exist in its own dedicated timing hardware. Timing datastream received from timing master over optical fibre. This configuration can be realised using a timing FMC as the separate physical `HSI` device. An electrical signal can be fed into the FMC via a U.FL high impedance input.

![timing master and HSI in two](https://raw.githubusercontent.com/DUNE-DAQ/timinglibs/develop/docs/hsi_in_external_hw.png)

## `HSIEvent` software message

The events read out from the `HSI` firmware are formatted into a `HSIEvent` software message. The format of the message is outlined below.

|Field label|Field Size [bits]|Field description|
|-|-|-|
|Header|32|Contains ID of the `HSI` hardware device|
|Signal bitfield|32|Bitfield map of which signals had an edge detected on them|
|Timestamp|64|Timestamp of when the signal(s) edge(s) were detected|
|Counter|32|Sequence counter of how many events have been generated so far|

## HSI at NP04
`NP04` currently uses a `TLU` as its main timing master. Therefore a `HSI` in the main timing system can be realised using the integrated timing master+`HSI` configuration.

The `COLDBOX` setup at `NP04` uses a separate non-`TLU` timing master for its timing system. Therefore to run a `HSI` with the `COLDBOX`, a separate physical `HSI` physical device is required.