# Complete F005 Card Information Structure decode

**Scope [C]** · New Media .WAVjammer, manufacturer 0057h, product F005h, one ThinkPad 760 capture. The [structured decode](cis-f005.json) gives all 15 top-level tuples in encounter order, including the eight configuration entries. The primary chain occupies **189 logical bytes** of the 2,048-byte capture. The [evidence record](EVIDENCE.md) identifies the private source by SHA-256. This is an interface description for independent development. No ROM image or raw capture is supplied.

**For drivers.** The tested split configurations are index 20h at digital base 390h and index 21h at 530h, both with FM at 388h and IRQ 5. The CIS also contains four entries selected by the [original DMA client](DMA.md). No test established a DMA transfer. Continue using the [verified CPU transfer path](DRIVER.md) for these two tested configurations.

## How to read the tables

Offsets, addresses, tuple codes, indices, bit masks and register values are hexadecimal. Byte counts, IRQ numbers and bit positions are decimal. Logical offset L corresponds to physical attribute offset 2 × L in this capture. Read little-endian integers from consecutive **logical** bytes. The configuration register address stored in CONFIG is already an attribute address.

The observations marked **[C]** come from the capture. The decoding rules marked **[R]** use the [PC Card Standard, Release 7.0, Volume 4, Metaformat Specification](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf). Its definitions postdate the revision indicated on this card. Inferences about older hardware are marked separately.

## Tuple directory [C]

The byte count excludes the code and link. END is a single code without a link. The link of NO_LINK is present and zero. A normal tuple starting at L advances to L + 2 + payload length. Attribute addresses below are relative to card attribute space.

| Logical span | Attribute start | Code | Payload bytes | Tuple | Key result |
| --- | --- | --- | ---: | --- | --- |
| 00–03 | 0000 | 01 | 2 | DEVICE | Function-specific type followed by size terminator |
| 04–29 | 0008 | 15 | 36 | VERS_1 | Version fields 4 and 1, two strings |
| 2A–30 | 0054 | 20 | 5 | MANFID | 0057 / F005 |
| 31–35 | 0062 | 21 | 3 | FUNCID | Vendor-managed multifunction, initialization flags zero |
| 36–3D | 006C | 1A | 6 | CONFIG | COR at attribute 0100 |
| 3E–4B | 007C | 1B | 12 | CFTABLE_ENTRY | 22, default |
| 4C–58 | 0098 | 1B | 11 | CFTABLE_ENTRY | 20 |
| 59–65 | 00B2 | 1B | 11 | CFTABLE_ENTRY | 21 |
| 66–6F | 00CC | 1B | 8 | CFTABLE_ENTRY | 01 |
| 70–8F | 00E0 | 1B | 30 | CFTABLE_ENTRY | 26, includes register overlap |
| 90–9E | 0120 | 1B | 13 | CFTABLE_ENTRY | 24 |
| 9F–AD | 013E | 1B | 13 | CFTABLE_ENTRY | 25 |
| AE–B9 | 015C | 1B | 10 | CFTABLE_ENTRY | 05 |
| BA–BB | 0174 | 14 | 0 | NO_LINK | Suppresses implicit continuation in common memory |
| BC | 0178 | FF | — | END | End of primary chain |

No explicit long link, separate function-chain pointer, checksum tuple, or function extension tuple occurs in this chain. Do not follow the repeated capture region as another function.

## Identity and configuration fields [C, R]

### DEVICE at 00

At 02 the descriptor D1 has type D (function-specific range), write-protect-switch bit 0 and speed code 1 (nominal 250 ns). At 03 the size position contains FF. Under [§3.2.2.1.2](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=41) this ends the device list and the preceding descriptor is ignored for allocating memory. **No usable common-memory size follows.** The [32 KiB of banked I/O storage](HARDWARE-560.md#bank-addressing) was established separately by readback. The speed code does not determine streaming throughput.

### VERS_1 at 04

- 06–07 contain major 4 and minor 1. The [version mapping](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=85) assigns this pair to both PCMCIA 2.0 / JEIDA 4.1 and PCMCIA 2.1 / JEIDA 4.2. It cannot distinguish them or identify a firmware version.
- 08–1C contain the manufacturer string `New Media Corporation`, terminated at 1D.
- 1E–27 contain the product string `.WAVjammer`, including the leading period, terminated at 28.
- 29 ends the string list with FF. No extra strings are present.

### MANFID at 2A and FUNCID at 31

| Logical bytes | Field | Decode |
| --- | --- | --- |
| 2C–2D | manufacturer | 0057 |
| 2E–2F | manufacturer-defined product | F005 |
| 30 | surplus byte | FF, outside the two defined ID words |
| 33 | function | 00, vendor-managed multiple functions under [§3.2.7](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=80) |
| 34 | system initialization | 00. Bit 0 POST and bit 1 expansion ROM are clear. Reserved bits 7–2 are zero |
| 35 | surplus byte | FF, outside the two defined function fields |

The trailing bytes are inside their tuples. Neither ends the outer chain. This card exposes one shared configuration description. No per-function secondary CIS is identified here.

### CONFIG at 36

| Logical bytes | Field | Decode |
| --- | --- | --- |
| 38 | TPCC_SZ = 01 | Bits 1–0 encode two address bytes, bits 5–2 one mask byte, bits 7–6 no reserved bytes |
| 39 | TPCC_LAST = 07 | Low six bits give 07, upper bits clear |
| 3A–3B | TPCC_RADR | 0100 in attribute space, corresponding to logical position 80 |
| 3C | TPCC_RMSK | 01. Only register 0, the configuration option register (COR), is declared |
| 3D | subtuple end | FF, no configuration subtuples |

**Last-index inconsistency.** [§3.3.4.2](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=110) describes the index of the final entry encountered. The recorded field is 07, the last actual index is 05 and no entry has index 07. Eight entries happen to have a zero-based final ordinal of seven. That coincidence does not establish the manufacturer's intent. Use bounded links to reach END. Do not reject the working 20 and 21 indices based on this field.

## Eight configuration entries [C, R]

Read the low six bits of TPCE_INDX as the configuration index. Bit 6 establishes defaults. Bit 7 adds a local interface byte. Only entry 22 sets either flag. The table lists the ranges in **card order**, which can differ from the host controller's window numbering. Range ends are inclusive.

| Offset | INDX → index | Local IF | Features | Range descriptor | First range | Second range | Local IRQ | Local misc | Subtuple end |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 3E | E2 → 22 | 01 | 18 | 60 | 0380–038F | — | FFC0 | — | 4B |
| 4C | 20 → 20 | — | 08 | 61 | 0388–038B | 0000–000F | — | — | 58 |
| 59 | 21 → 21 | — | 08 | 61 | 0388–038B | 0530–053F | — | — | 65 |
| 66 | 01 → 01 | — | 08 | 60 | 0000–000F | — | — | — | 6F |
| 70 | 26 → 26 | — | 88 | 60 | 0380–038F | — | — | extended | 7B |
| 90 | 24 → 24 | — | 88 | 61 | 0388–038B | 0000–000F | — | extended | 9E |
| 9F | 25 → 25 | — | 88 | 61 | 0388–038B | 0530–053F | — | extended | AD |
| AE | 05 → 05 | — | 88 | 60 | 0000–000F | — | — | extended | B9 |

All eight use TPCE_IO = CA. All have an FF subtuple-list end at the indicated logical offset. Each list is empty. Entry 26 alone has more bytes after that terminator.

### Interface and feature selection

- **TPCE_IF = 01** selects the memory-and-I/O interface. The BVD, write-protect-active, ready-active and memory-wait-required flags are all clear. Later entries use the default interface.
- **TPCE_FS** bits 1–0 give zero local power descriptors, bit 2 supplies no timing block, bit 3 supplies I/O, bits 6–5 supply no memory window. Bit 4 adds the IRQ field only in 18. Bit 7 adds miscellaneous features only in 88. The capture provides no explicit voltage or programming-power figures here.
- **TPCE_IO = CA** sets the explicit-range bit, bus code binary 10 in bits 6–5 and ten address lines in bits 4–0. [§3.3.2.6](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=95) describes width-specific accesses on a 16-bit host. The [successful byte and word tests](HARDWARE-560.md#bank-addressing) at the F005 data port are additional hardware evidence, without implying that all registers allow both widths.
- **Range descriptors 60 and 61** use a two-byte starting address and a one-byte length-minus-one. Low nibble 0 gives one range and 1 gives two. Encoded lengths 03 and 0F therefore mean 4 and 16 ports. An explicit zero start is present in four entries. The tested enabler mapped the zero-based digital range to 390h under index 20. The tuple alone does not grant arbitrary relocation. Check host decoding and aliases.

### IRQ declaration and inheritance

At 48 the default entry's IRQ selector is 30. Mask mode and level capability are set. Pulse and sharing flags are clear. NMI, IOCK, BERR and vendor-specific destinations are clear. The two mask bytes at 49–4A yield FFC0, selecting IRQs 6 through 15. This describes the card's declaration rather than the electrical mode measured at the host.

The other seven entries have no local IRQ bytes. Under the [feature inheritance rules](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=91) they inherit the default's IRQ requirement. **IRQ 5 falls outside that mask.** It nevertheless worked on the tested direct-controller systems with indices 20 and 21 **[H]**. Preserve that discrepancy in diagnostics. A resource manager may enforce the declared restriction.

### Miscellaneous extension and the DMA question

The extension appears at 79–7A, 9C–9D, AB–AC and B7–B8. The four extended indices 26, 24, 25 and 05 match the I/O layouts of 22, 20, 21 and 01 respectively. In each pair the added index bit is 04. No extended index has been tested on hardware.

| Field | Literal decode | Interpretation under [Release 7.0 §3.3.2.9](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=101) |
| --- | --- | --- |
| First byte 80 | Extension set, all seven lower bits zero | No additional identical cards, speaker waveform flag clear, read-only and power-down flags clear, reserved bit clear |
| Second byte 04 | Extension clear, bits 3–2 = 1, bit 4 = 0, remaining bits zero | [DMA request on SPKR# with 8-bit transfers](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=102). No thermal-rating bytes follow |

**Software corroboration [S].** The [DOS DMA investigation](DMA.md) independently connects all four indices with `/COMP=DMA`, an AF3Ah channel request and an AF30h configuration request with DMA enabled. The DOS helper's request attributes agree with the later decode.

**Interpretation limit.** This is a later standard's reading of two observed fields. The older version pair, absence of electrical measurements and lack of a tested DMA-capable socket configuration leave actual support unresolved. The speaker waveform flag concerns the PC Card pin, independent of analog audio output. Do not infer an ISA DMA channel, Sound Blaster support or a working DMA driver from this extension. A future experiment would need independent confirmation of card and socket signaling. No such experiment was performed for this decode.

## Register overlap, end of chain and capture repeat

- Entry 26's internal terminator is at 7B. Its declared length still carries the outer parser to 90. The 20 positions 7C–8F are outside its subtuple list. They read as FF except at logical 80, where the read was 40. This is exactly attribute 0100, the declared COR location. Treat it as a possible live register overlay. Do not require a constant 40 or interpret it as another feature.
- NO_LINK at BA suppresses the implicit link to common memory. END at BC completes the primary CIS. Logical BD–3FF contain no further linked records. A 40 was also observed at 280. Its cause is unverified.
- Logical 400–7FF matched 000–3FF byte for byte. That repeats the observations at 080 and 280 at 480 and 680. This establishes a repeat in this capture, without establishing ROM capacity or the hardware address mask.
- No raw image is needed for an independent parser. Test varying the live value at 80, preserving the link across 7C–8F, and rejecting truncated fields before any configuration writes. New products should use their own assigned IDs and original strings.

## Acceptance checks

A parser of the original capture should find 15 top-level tuples including END, eight entries, four two-range layouts, four miscellaneous extensions, one explicit IRQ mask and one default. The next logical position after END is BD. Test the captured field values separately from the [working playback profiles](CARD.md#resource-choices). The [JSON](cis-f005.json) represents absent local fields as null. Resolve inheritance explicitly before comparing effective configurations.
