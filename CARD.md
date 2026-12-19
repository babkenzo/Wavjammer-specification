# Card interface • F005 playback profile

All addresses, offsets, register values and masks in this document are hexadecimal. Sizes, rates and IRQ numbers are decimal unless marked. Refer to the [evidence classes](EVIDENCE.md). The target is a 16-bit PC Card with separate memory and I/O address spaces. The minimum useful profile has two host windows, one IRQ and CPU-fed playback. Neither ISA DMA nor a stream of timer-driven DAC commands is required for this path **[H, S]**.

## Enumeration and configuration

See the [full CIS decode](CIS.md) and [machine-readable fields](cis-f005.json) for field boundaries, inherited features, the [DMA profiles selected by the DOS client](DMA.md) and the repeated capture region. The table below summarizes the playback profile.

**[C]** The captured card identifies as New Media Corporation .WAVjammer. Parse tuples at logical byte positions. In a conventional even-byte attribute mapping, logical byte n is at host window offset 2n. The configuration register address is already an attribute address. **Do not double it.** Reads in the configuration register area can overlap the address span of a long tuple. Respect tuple lengths and skip unused payload.

| Logical offset | Tuple | Decoded facts |
| --- | --- | --- |
| 00 | DEVICE | size terminator, no usable common-memory size |
| 04 | VERS_1 | version fields 4 and 1, vendor and product text as above |
| 2A | MANFID | manufacturer 0057, product F005, little-endian |
| 31 | FUNCID | function 00 |
| 36 | CONFIG | base 0100, first presence mask 01, last-index field 07 |
| 3E | CFTABLE_ENTRY | index 22, default, I/O interface, single range 380–38F, explicit IRQ mask FFC0 |
| 4C | CFTABLE_ENTRY | index 20, 388–38B plus 16 ports with base 0000 |
| 59 | CFTABLE_ENTRY | index 21, 388–38B plus 530–53F |
| 66 | CFTABLE_ENTRY | index 01, 16 ports with base 0000 |
| 70, 90, 9F, AE | additional entries | indices 26, 24, 25, 05 respectively. Outside this profile |
| BA, BC | NO_LINK, END | end of the captured primary chain |

All eight I/O descriptors have value CA. Their low five bits indicate ten address lines and the 16-bit transfer capability is set. Range lengths are encoded as size minus one. The zero base is interpreted as relocatable by the tested enabler **[S, H]**. The last-index field and actual entries disagree. An index bound of 07 would discard both working split layouts. Match complete entries by their low six index bits, verify descriptors and constrain reads to a bounded mapping. Treat truncation, overflow, loops and conflicting entries as errors. See the [PCMCIA CIS field guide](https://pcmcia-cs.sourceforge.net/ftp/doc/PCMCIA-PROG-4.html) **[R]**.

### Resource choices

| Index | Digital base B | FM range | Host IRQ | Scope |
| --- | --- | --- | --- | --- |
| 20 | 390 | 388–38B | 5 | **H** recommended start |
| 21 | 530 | 388–38B | 5 | **H** alternative for fixed port menus |
| 01 | 390 | none | 5 | **H** configuration only |
| 22 | 380 | 388–38B within the same range | 7 | **C, S** combined, no physical test |

**IRQ caveat.** The explicit mask at 22 excludes IRQ 5. Entries 20, 21 and 01 contain no local IRQ descriptor. Under the [standard inheritance rule](CIS.md#irq-declaration-and-inheritance), these entries inherit the same mask. A generic allocator may reject IRQ 5. The IRQ 5 rows describe direct-controller results on the tested systems, not general allocation authority. Never override another owner's reservation. **[S]** Relocated 320, 340, 640, E80 and F40 passed software tests only. Ten-line decoding makes aliases a concern. Check both host decoding and actual bus behavior.

**[S]** A possible earlier product 0057:E005 uses a proposed data offset 08 instead of 00. Only a modified fixture was tested. Do not identify it as F005, enable the combined layout or assume its CIS matches. No other product is covered.

## Port map

**[S, H]** The applications worked with these base and offset selections. The [560 experiments](HARDWARE-560.md) directly tested the ports below. Use byte accesses except where specified. Claim all 16 digital ports. Leave undocumented locations alone.

| Offset | At B=390 / B=530 | Direction | Purpose |
| --- | --- | --- | --- |
| 00 | 390 / 530 | R/W | F005 banked PCM storage. Byte and word access verified. Repeated 16-bit writes to **the same port**. No increment of the port number |
| 04 | 394 / 534 | R/W | indexed codec address and mode. Bit 7 busy, bit 6 mode change, low nibble register number **[R, S]** |
| 05 | 395 / 535 | R/W | selected codec register |
| 06 | 396 / 536 | R/W | bit 0 was set at IRQ entry. Write 00 to acknowledge codec status |
| 0E | 39E / 53E | R/W | card buffer status on read, commands on write |

**Three independent address spaces matter.** Attribute 0100 configures the card. Direct port B+0E controls the buffer. Codec register 0E is selected through B+04 and accessed through B+05. A write to the wrong 0E changes a different subsystem.

### Buffer protocol [H]

[Measured on the 560](HARDWARE-560.md#bank-addressing). The F005 exposed two independent banks of 16,384 bytes at the same data port. Each bank wrapped after 8,192 words. Sequential reads and writes used the same host position. Consecutive bytes in a word were low then high. Preserve untouched bytes on partial byte writes.

| Transaction at B+0E | Observed behavior |
| --- | --- |
| read AND 40 | nonzero at every timed playback IRQ. Cleared after zero to B+06 |
| read AND 80 | indicates host-visible bank. Alternated at serviced IRQs with codec interrupt output enabled |
| write 00 | used at enable. Did not rewind or force phase zero in the stopped cursor test |
| write 02 | phase and cursor unchanged in the stopped test. Used for alignment when phase already zero |
| write 03 | toggled phase including on repeated writes while stopped, preserving the observed cursor |
| write 04 | rewind the visible bank to its beginning. Phase unchanged. Repeat writes here before each new burst |

Treat read and write fields separately. Verify phase after changing it. A 04 command alone cannot be relied on to enqueue another bank. After an odd number of events, phase 80 survived stopping. A normal clear preserved phase. The bank audible at startup remains unconfirmed. With codec interrupt output disabled the codec still reported periodic bit 0, while card status remained 00 at all six sampled events.

### Indexed codec [S, R]

The accepted identity byte at index 0C is 8A **[H, S]**. This alone does not identify the silicon. The [AD1848K register reference, pp. 12–20 and 24](https://www.analog.com/media/en/technical-documentation/obsolete-data-sheets/1692269ad1848k.pdf) provides a useful behavioral model **[R]**. Do not substitute that part's ISA DMA or direct codec PIO path for the PC Card buffer protocol.

| Index | Function | Values relevant to playback |
| --- | --- | --- |
| 02, 03 | auxiliary pair 1 | 80, 80 in tested enabler model |
| 04, 05 | auxiliary pair 2 | 0B, 0B in same model. Physical routing unconfirmed |
| 06, 07 | left and right output | 80 mutes, 0C is an example attenuated setting |
| 08 | clock and encoding | see below, write under mode change |
| 09 | interface | 08 during calibration setup, 01 observed to start playback. Bit 0 is playback enable |
| 0A | pin control | bit 1 enables interrupt output |
| 0B | initialization | bit 5 indicates calibration in progress in reference model |
| 0C | identification | select and read 8A |
| 0F then 0E | playback interval | low byte first, high byte last. Value is frames per block minus one |

The format byte for this subset combines a rate code, 10 for stereo and 40 for 16-bit linear samples. Software selected 03, 07 and 0B for 11,025, 22,050 and 44,100 Hz respectively **[S]**. [Hardware IRQ intervals](irq560.csv) support those rate selections, including 5B for 44,100 Hz signed stereo. These are relative timer measurements. Audio frequency and fidelity still need independent measurement.

| 11,025 Hz | Format byte | Bytes per frame | Proposed stream order [R, P] | Silence per frame |
| --- | --- | --- | --- | --- |
| unsigned 8-bit mono | 03 | 1 | sample | 80 |
| unsigned 8-bit stereo | 13 | 2 | left, right | 80 80 |
| signed 16-bit mono | 43 | 2 | low, high | 00 00 |
| signed 16-bit stereo | 53 | 4 | left low, left high, right low, right high | 00 00 00 00 |

### FM [H, R]

Reserve 388–38B when FM is enabled. Target the standard Ad Lib pair with index write/status read at 388 and data write at 389. Maintain an independent index latch and support timer/status probing as well as audible synthesis. Follow [YM3812 bus timing](https://www.ardent-tool.com/datasheets/Yamaha_YM3812.pdf) and the [Ad Lib compatible host port convention](https://dosdays.co.uk/media/mediavision/Thunder%20Board/Thunder%20Board%20Programmers%20Reference.pdf#page=50). The second pair 38A–38B is reserved here. At 530 digital base, the FM timer responded with status 00, C0, 00 during a reset, timer 1 overflow and reset test **[H]**. Extended synthesis modes and the precise chip identity are unverified. A game playing Ad Lib music proves nothing about its PCM configuration.
