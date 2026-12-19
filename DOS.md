# DOS discovery interface

This is a **software** service. A PC Card cannot by itself answer an x86 interrupt. A real-mode enabler can configure the socket, then leave a small resident service for DOS clients. A driver that already owns the resource assignment can bypass discovery. The game or playback driver owns the audio IRQ and sample transfers. The discovery service need not mix audio or handle a periodic timer.

## Calls [S]

All numbers here are hexadecimal. Call INT 2F with AH equal to a multiplex ID and AL equal to the function. Existing clients scan from E0 upward. Some stop at FE, others include FF. Choose a genuinely free ID, preferably the first in E0–FE. Probe for an existing provider before installing. Preserve the prior chain for unrecognized calls. Some clients assume the first occupied ID is the right one, so an unrelated earlier resident program can interfere.

The table gives **outputs** of a working compatibility provider. It describes a single configured F005. It is not an exhaustive vendor API. Multi-card enumeration and absent-card replies remain unspecified.

| AL | AX | BX | CX | DX | SI | DI or ES:DI |
| --- | --- | --- | --- | --- | --- | --- |
| 00 | 00FF | 574A | 5353 | 0100 | preserved | ES:DI points to the ASCII discovery token `NMCAUDIO` followed by zero |
| 01 | 01FF | 574A | 5353 | 0100 | preserved | ES:DI points to the packed table below |
| 0A | 0AFF | 0101 | CH flags, CL IRQ | B | 000E | DI = 0000 |
| 10 | 10FF | BH = C0 OR IRQ, BL = 00 | flags zero-extended | B | 000E | DI = 0000, ES = 0000 in model |

For 0A, ES was preserved. Use the signature as a protocol token only. Implement a separate private ownership check for management functions. An external client should verify the signature and success fields before considering offsets, and validate all derived ports against a known resource assignment. Never use the flags byte as an IRQ number.

### Packed table [S]

Only a 19-byte prefix is specified. The offsets below are hexadecimal byte offsets from the returned real-mode pointer. Multibyte integers are unsigned little-endian. The prefix should remain readable while installed. It is read-only to consumers.

| Offset | Bytes | Field or observed value |
| --- | --- | --- |
| 00 | 1 | 01 |
| 01 | 1 | socket number, 00 or 01 |
| 02 | 2 | 0100, meaning unconfirmed |
| 04 | 4 | flags |
| 08 | 2 | digital base B |
| 0A | 2 | control offset 000E |
| 0C | 2 | data offset 0000 |
| 0E | 2 | 0388 when FM enabled, FFFF otherwise |
| 10 | 2 | FFFF, reserved here |
| 12 | 1 | IRQ number |

The tested provider combines 01 for digital, 02 when FM is present and 10 for the F005 path. Treat those bit meanings as a compatibility convention. Report 13 with FM and 11 without. The host computes absolute **control = DX + SI** and **data = DX + DI**. A zero data offset is valid. A zero control offset would collide with that data port.

### Extended profiles

The original client adds flag 08h at table construction for DMA indices. See [DOS negotiation](DMA.md#dos-negotiation) for the separate New Media helper and the difference between the internal channel result and the public table. CPU-only providers should leave this bit clear.

## Worked queries

| Layout | 0A returns AX BX CX DX SI DI | 10 returns AX BX CX DX SI DI |
| --- | --- | --- |
| 390 + FM, IRQ 5 | `0AFF 0101 1305 0390 000E 0000` | `10FF C500 0013 0390 000E 0000` |
| 530 + FM, IRQ 5 | `0AFF 0101 1305 0530 000E 0000` | `10FF C500 0013 0530 000E 0000` |
| 390 digital only, IRQ 5 | `0AFF 0101 1105 0390 000E 0000` | `10FF C500 0011 0390 000E 0000` |

**[H]** Configuration checks at 390 and 530 agreed on the three test laptops. **[S]** The detailed register rows and table fields were checked separately in software. A historical failure returned success in AX while losing the resource outputs on return. Seed the other registers with nonzero sentinels and also run with zeros. Inspect them at the caller after interrupt return. Compare the table and both query results to actual window bounds.

## Service lifetime [P]

Publish only after successful configuration. Store the table in resident memory and serialize updates. Preserve unspecified registers, the caller's stack and direction flag. Do no DOS calls, allocation or hardware probing in discovery. Before unloading, require playback stopped, no outstanding users, unchanged socket ownership and the interrupt vector still pointing to this provider. Otherwise refuse to free resident memory. Unhook before releasing memory. Never remove someone else's handler.
