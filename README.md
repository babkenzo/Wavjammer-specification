# WavJammer • PC Card interoperability specification

**Draft 0.4 · New Media 0057:F005 · DOS playback and Ad Lib music**

A host writes blocks of PCM to a fixed I/O port. The card paces playback. A DOS application can discover the assigned resources through INT 2Fh and refill a block on an interrupt. The demonstrated path uses no host ISA DMA. This is a starting point for an independently written driver or a behaviorally compatible device.

**Start with [evidence and implementation separation](EVIDENCE.md).** The specification combines a physical CIS capture, historical hardware tests, software observations and proposed engineering choices. It is not a certification of clean provenance or legal clearance. A reviewer should approve the inputs before a separate implementation team or agent receives them.

| If you are working on… | Read |
| --- | --- |
| Full F005 CIS, all eight configurations and their flags | [Tuple-by-tuple decode](CIS.md) · [Structured fields](cis-f005.json) |
| DMA support, DOS channel requests and compatible hosts | [DMA investigation](DMA.md) · [Software test cases](dma-vectors.json) |
| Identification, resources, I/O ports and codec registers | [Card specification](CARD.md) |
| Compatibility with existing DOS discovery routines | [Multiplex calls and packed table](DOS.md) |
| A new enabler or streaming driver | [Driver re-implementation guide](DRIVER.md) |
| A device model, FPGA or other endpoint | [Device re-implementation guide](DEVICE.md) |
| Verification against software and real hardware | [Test plan and results](TESTS.md) · [Machine-readable vectors](vectors.json) |

## What the CIS adds

The [complete decode](CIS.md) covers the 189-byte primary chain and explains the repeat in the private capture. The original DOS client selects all four extended configurations with `/COMP=DMA`. The [DMA investigation](DMA.md) traces the request through NMCUTIL to DOS Card Services and explains why a channel grant still needs a physical playback test. The verified driver uses CPU transfers.

## Measured on a ThinkPad 560

[Hardware report](HARDWARE-560.md) · [18 timing runs in CSV](irq560.csv)

**Two independently addressable 16 KiB banks were verified.** While stopped, 03h toggles host bank selection and 04h rewinds the cursor. Draft 0.1's two consecutive 04h-prefixed writes can replace the first block. Use the [revised driver guide](DRIVER.md#3-start-without-a-race). The 1,421 timed IRQ entries confirm frame-based pacing. Listening tests did not resolve the DAC's initial bank.

## First target

| Resource | Start here | Alternative |
| --- | --- | --- |
| Configuration index | 20h | 21h |
| Digital window | 390h–39Fh | 530h–53Fh |
| PCM data / card control | 390h / 39Eh | 530h / 53Eh |
| Codec index / data / status | 394h / 395h / 396h | 534h / 535h / 536h |
| FM and interrupt | 388h–38Bh, IRQ 5 | same |

Begin with 11,025 Hz unsigned 8-bit mono. For a 1,024-byte block program 1,023 as the codec count and issue 512 word writes per block. Prime both banks explicitly. For stereo or 16-bit playback, recompute the count in **frames** while continuing to send every **byte**.

The 360, 560 and 760 ThinkPads provide configuration and listening evidence. The precise audible bank order, electrical IRQ timing, capture and extended FM remain open. The [measurement plan](TESTS.md#measurements-needed-on-an-original-card) identifies the next experiments. A new product should use its own identity with an enabler aware of that identity.

## Suggested brief for an independent agent

> Work in a new, isolated project using only this approved specification revision and separately approved public references. Record each input and design decision. Build an original test model and the 390h playback path first. Verify discovery, byte counts and recovery before attempting hardware. Treat proposed behavior as configurable until measured. Report contradictions and missing observations to the reviewer. Do not request or inspect prior source, disassembly, drivers, game files, patches, raw dumps or conversation history.

## Contributors

- [babkenzo](https://github.com/babkenzo) provided the card and test systems, directed the investigation and evaluated playback on the physical hardware.
- **OpenAI Codex (ChatGPT)** assisted with hardware testing, decoded the CIS, and tested DOS DMA requests in an emulator. It also researched controller compatibility and helped write and verify this specification, including the [DMA investigation](DMA.md).
