I’m an engineer, and in my free time I enjoy writing software, tinkering, and consuming sci-fi. That combination led me to spend the last couple of years building out the Argus Cybernetics stack, a neural interface system that goes from acquisition to decoded command:

## Argus Cybernetics

A neural acquisition and decoding pipeline, end to end, on real hardware.
Recorded motor-cortex data → simulated Intan headstage chips → a spike-feature
codec in Zynq fabric → UDP → ROS 2 → a decoder → `/cmd_vel`, twenty times a
second.

[![Argus Cybernetics v1.0: live run](https://asciinema.org/a/1266932.svg)](https://asciinema.org/a/1266932)

- The codec is **bit-exact against its Python model on silicon**:
  139,200 / 139,200 (bin, channel) pairs, counts and spike-band power.
- The decoder, trained on the fabric's own feature set, scores **53.5 %**
  four-way intent accuracy (5-fold CV) against **49.9 %** for the lab's
  spike-sorted units on the same session.
- Replay into the fabric at real time, zero underruns; fabric timing closed
  at 125 MHz; ~14,500 frames on the wire without an error.
- One command brings the stack up, one command tests it on the board.

**Start here → [argus_bringup](https://github.com/Max-Gabriel-Susman/argus_bringup)**:
the overview, the launch, the hardware test harness, and the full results table.

The stack, eight repositories, Apache-2.0:

| | |
| --- | --- |
| [argus-neural-codec](https://github.com/Max-Gabriel-Susman/argus-neural-codec) | the fabric: SPI master, chip models, the codec, AXI register block (VHDL, GHDL benches) |
| [argus_safety_controller](https://github.com/Max-Gabriel-Susman/argus_safety_controller) | bare-metal Zynq firmware: replay client, feature reads, UDP telemetry; headless build and program tools |
| [argus_core](https://github.com/Max-Gabriel-Susman/argus_core) | the wire contract, shared by firmware and ROS, enforced by CI |
| [argus_sensors](https://github.com/Max-Gabriel-Susman/argus_sensors) | UDP receiver and telemetry bridge into the ROS graph |
| [argus_inference](https://github.com/Max-Gabriel-Susman/argus_inference) | the decoder node |
| [argus_sim](https://github.com/Max-Gabriel-Susman/argus_sim) | dataset relay, the bit-exact feature model, decode validation, on-silicon comparison |
| [argus_data](https://github.com/Max-Gabriel-Susman/argus_data) | dataset provenance and derivation scripts |
| [argus_bringup](https://github.com/Max-Gabriel-Susman/argus_bringup) | the launch, the harness, the overview |

Hardware: Digilent Arty Z7-20 (Zynq XC7Z020). Data: O'Doherty, Cardoso, Makin
& Sabes, macaque M1, 96-channel Utah array (Zenodo, CC-BY-4.0).

## argus_governor

A site controller for distributed energy resources, in Rust: a bare-metal node on an Intel Atom box, a Linux gateway, and a PLC on a DIN rail. It began as the Argus stack's edge node, and the decoder's four intents are now one of its operator inputs.

![argus_governor's DIN rail with the trip running: the Arduino Opta, a relay standing in for the contactor, and the green lamp lit for the battery's enable](images/argus-governor-rail.jpg)

- Commands arrive as leases that expire. Without a valid lease the output only falls, ramping to 0 W, and property tests hold the core to that across 2,000 random event sequences on every run.
- Telemetry stays in SQLite until the host acknowledges it. An outage drill in CI stops and freezes the host and restarts and kills the gateway, then accounts for every sample exactly once, over JSON lines and over Sparkplug B with TLS.
- One `no_std` core, shared by the Linux gateway and a bare-metal node that boots on the box from UEFI with no operating system. Site control on the node, Ed25519-signed kernels with A/B fallback, TPM attestation and a driver for the box's I210 network chips are built and checked in QEMU, not yet run on the box.
- A fail-safe trip in IEC 61131-3 Structured Text, running on the Arduino Opta in the photo and checked in CI on the compiled program through every row of its state table.
- Modbus, MQTT 3.1.1 and Sparkplug B codecs written by hand and fuzzed every week on GitHub, and a DNP3 outstation built from public descriptions of IEEE 1815 and checked in CI against opendnp3's master.

**[argus_governor](https://github.com/Max-Gabriel-Susman/argus_governor)**: the design, what's built and what's planned, and how each claim is checked.
