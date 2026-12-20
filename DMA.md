# WavJammer DMA on the F005

**The DOS software implements DMA resource negotiation. Physical DMA audio remains unverified.** The four extended [CIS entries](CIS.md#miscellaneous-extension-and-the-dma-question) are the exact list selected by the original client in DMA mode. A second program requests a channel from Card Services. Neither step moves an audio sample.

| Question | Result | Evidence |
| --- | --- | --- |
| Did New Media intend a DMA path? | Yes. The December 1995 release 2.00 README.NMC §2.2.2 describes the switch and reports no suitable shipping systems at the time. | Vendor documentation supplied with the card software |
| Which profiles? | 26h, 24h, 25h, 05h, in that order for the default F0 selection. | Physical CIS **[C]** and software tests **[S]** |
| Which signal? | The fields select an 8-bit transfer with DREQ# on SPKR# under the later published interface. | **[C, S, R]** |
| Which ISA channel? | The normal request accepts a mask of FFFFh. Card Services supplies the channel. | **[S]** |
| Can we play by DMA on the tested 560? | No documented route on the expected PD6729. Keep the CPU-fed driver. | [Host assessment](#host-assessment) **[R, P]** |
| Has the card itself been seen requesting DMA? | No bus capture, successful physical allocation or DMA audio test yet. | [Validation plan](#validation-plan) **[P]** |

See [evidence classes](EVIDENCE.md). Hexadecimal values carry an h suffix or appear in columns labelled hex. All modeled assignments below are synthetic. The only physical evidence used for the DMA profiles is the card's declaration.

## Trying the historical DOS path

On a host with a documented, wired **16-bit PC Card DMA** route and a compatible DOS Socket Services and Card Services stack, use a clean session and one owner of the socket. Check whether the New Media helper is already resident. From the vendor directory, load it once if absent, then request DMA on the initial client load **[S]**.

```dos
NMCUTIL.EXE
WAVJAMMR.EXE /COMP=DMA /VERBOSE
```

This is a candidate initialization procedure, untested on a capable host. The short form is `/C=DMA`. There is no channel number in that option. Record the helper, services and client versions, allocation status and chosen profile. A helper error, unsupported service, incompatible card or denied request is a stop condition. A successful load still requires a playback driver that can use the assignment.

- Do not run the direct enabler WJGO or the Socket Services-only WJSSENAB alongside this client. The latter contains a DMA option and related index handling, but we have no verified channel binding for that route.
- `/COMP=GAMES` is a separate compatibility option. This investigation establishes no combination of the two options, automatic game conversion, Sound Blaster emulation or transparent ISA DMA interception.
- The verified [CPU playback procedure](DRIVER.md) works independently. Return to a clean session for that path. Do not switch the configuration under an active stream.

## What changes on the card

| Ordinary index (hex) | DMA index (hex) | Logical offset of misc (hex) | I/O layout | Example B (hex) | Ordinary → DMA flags (hex) |
| --- | --- | --- | --- | --- | --- |
| 22 | 26 | 79 | One 380h–38Fh window with FM at 388h | 380 | 13 → 1B |
| 20 | 24 | 9C | FM 388h–38Bh plus relocatable 16-port digital window | 390 | 13 → 1B |
| 21 | 25 | AB | FM 388h–38Bh plus 530h–53Fh digital | 530 | 13 → 1B |
| 01 | 05 | B7 | Relocatable 16-port digital window only | 390 | 11 → 19 |

**[C]** Each pair has the same ranges. In these pairs the index gains 04h. The four DMA entries carry feature selection 88h and miscellaneous bytes 80h, 04h. The latter byte encodes request source 01 binary in bits 3–2 and width 0 in bit 4. The speaker waveform flag is clear. [PC Card Metaformat §3.3.2.9](https://0x04.net/~mwk/doc/pcmcia/volumes/04-me-70.pdf#page=102) gives the SPKR# and 8-bit interpretation. The card's older version fields alone cannot establish compliance with that later specification.

**[C, S]** The configuration option register is at attribute address 0100h. The index is one field of a configuration. The bit difference of 04h, the miscellaneous byte 04h, the service attribute 04h and the [PIO cursor command](HARDWARE-560.md#bank-addressing) 04h belong to separate interfaces. Never send the cursor command to enable DMA. Never treat a service attribute as the value to write to the card.

The default IRQ descriptor specifies level capability, no sharing flag and mask FFC0h, inherited by these entries. The working direct-controller IRQ 5 lies outside that mask. The DMA experiment should use an IRQ actually assigned by the stack. The 8-bit DMA width describes the bus transfer unit. It does not determine PCM bit depth, channel count or sample rate.

## DOS negotiation

### Discovery and selection [S]

1. The 2.00.B client scans INT 2Fh with AH from E0h through FFh and AL = 00h. It looks for AL = FFh and compares the first 17 bytes at ES:DI with the ASCII token `New Media CHIMP95`. The comparison stops after the final digit. The bundled NMCUTIL descriptor has a space next. This interface is separate from [NMCAUDIO](DOS.md).
2. The descriptor supplies a far service pointer at +19h and a capability word at +21h. With DMA requested, bit 0008h must be set. With no matching helper the client fails discovery. A matched helper with that bit clear passes the ordinary check and fails the DMA check.
3. **Important limitation** — the inspected NMCUTIL 2.30 initialization path ORs in 0008h unconditionally at that step. This is an advertisement by the helper. It cannot certify the socket, wiring or underlying services. The next test is the actual resource call.
4. With the DMA option selected, the client's E0h product-byte case rejects the request. The F0h case selects the four extended indices above. These are software branches. The physical card examined here reports product F005h. No E0 card was tested.

### Card Services boundary [S, R]

The bundled helper issues INT 1Ah with AH = AFh, the function in AL, a client handle in DX, packet length in CX and a packet at ES:BX. Carry clear indicates success on the path examined. The following is a description of this DOS binding. Other environments can use different structures.

| Operation | AX (hex) | Packet bytes | Key observation |
| --- | --- | --- | --- |
| RequestIO | AF1F | 11 | I/O range or pair from the selected candidate |
| RequestIRQ | AF20 | 8 | Default mask FFC0h in these runs |
| RequestDMA | AF3A | 6 | DMA profiles only, before committing the configuration |
| RequestConfiguration | AF30 | 17 | Attributes 0042h with DMA, 0002h without. Selected index at +0Fh, register presence 01h at +10h |
| ReleaseConfiguration | AF1E | 2 | Successful configuration is released first after the stream is stopped |
| ReleaseDMA | AF3B | 6 | Uses the granted channel |
| ReleaseIRQ, ReleaseIO | AF1C, AF1B | 5, 11 | Return remaining allocations |

The [RequestDMA reference](https://uw714doc.sco.com/en/man/html.D3pccard/RequestDMA.D3pccard.html) describes the required ordering. [RequestConfiguration attributes](https://uw714doc.sco.com/en/man/html.D4pccard/RequestConfiguration.D4pccard.html) identify bit 1 as IRQ steering and bit 6 as DMA enable. Those references describe another binding. Packet lengths and offsets above come from the DOS model.

#### Six-byte DMA packet

| Offset (hex) | Bytes | Meaning in the observed request |
| --- | --- | --- |
| 00 | 2 | Logical socket, little endian |
| 02 | 2 | Acceptable channel mask, little endian. FFFFh for automatic selection in this client |
| 04 | 1 | Attributes 04h, consistent with SPKR# and 8-bit transfers |
| 05 | 1 | Returned binary channel number on success. Used again at release |

The [channel and attribute definitions](https://uw714doc.sco.com/en/man/html.D4pccard/RelReqDMA.D4pccard.html) distinguish the input mask from the returned number. For example, a mask restricted to channel 3 would be 0008h. A grant of channel 3 returns 03h. The helper also has a single-channel mask path. No such restriction was needed in the modeled F005 default request.

The helper places the returned channel at +0Fh of its **internal resource result** and the configuration index at +10h. These offsets do not refer to the public audio table. A new driver owning the allocation should preserve the actual grant and release it on failure or shutdown. A diagnostic can observe the AF3Ah return on a test system with a debugger.

### What an application sees [S]

At the client's profile-to-table stage, bit 08h in the low flags byte at +04h marks the extended indices. The table above assumes a fresh flags field and no other options. The digital base, control offset 000Eh, data offset 0000h, FM field and IRQ at +12h follow the same layout as the [DOS table](DOS.md#packed-table-s). At this stage the public word at +10h is FFFFh even on a DMA profile. There is no demonstrated public channel lookup in that word. A set mode bit alone cannot establish a grant or a flowing stream.

A Windows installation file, WJNMC.INF, lists DMA 1, IRQ 7, 530h–537h and 388h–38Bh under PNPB007_Device.FactDef. Its digital range is only eight ports. This is a separate default, insufficient evidence to prescribe channel 1 for DOS. The Windows components also have playback and capture DMA settings. Their operation on this card remains unverified.

## Host assessment

### ThinkPad 360CE and 760LD

**Practical result [S, R, P].** Both archived IBM DOS Card Services builds reject the DMA calls used by this client. No documented PC Card DMA path has been established for either controller. The physical routing on both boards remains unverified.

| System | Controller evidence | DOS Card Services examined |
| --- | --- | --- |
| [360CE](https://macdat.net/files/pdf/ibm/psref/thinkpad_360cse_360ce.pdf#page=1) | Ricoh RF5C366, one dual-socket controller. IBM service tip DEDN-3EUM8P lists the 360 family together. | IBMDOSCS.SYS 2.21, Card Services 2.10 |
| [760LD](https://www.infania.net/misc/psref/twbook.pdf#page=65) | Owner reports two Ricoh RF5C266 single-socket controllers in the machine under study. Board revision and IC markings have not been independently checked. | IBMDOSCS.SYS 3.15 |

The [secondary controller list](https://ardent-tool.com/misc/pcmcia_thinkpads.html) agrees on the 360 but groups the 760LD with IBM Zipang. The IBM service tip above only identifies the 760 E series in its controller table. The owner's report is the working identification for this LD. Check the individual board before generalizing to other 760s.

IBM specifies PCMCIA 2.1 for both models. [PC Card DMA was added in 1995](https://www.edn.com/edn-access-06-08-95-ics-and-reference-designs-speed-pc-card-developmen/). A 2.1 rating does not establish support for that extension. The [Ricoh data sheet](https://datasheet4u.com/pdf/346610/RF5C296.pdf#page=5) advertises DMA on the later RF5C296/396 family. The [Sycard PCCtest manual, §2.6](https://manualzilla.com/doc/5941717/user-s-manual---sycard-technology) lists that family for DMA testing and covers the RF5C266/366 separately for ordinary tests. Neither source establishes DMA on the earlier pair. No definitive original RF5C266/366 DMA register description or board-level schematic was located.

**Offline check [S].** In isolated 16-bit emulation, enter each archived driver's Card Services dispatcher with AF3Ah and AF3Bh separately, CX = 6 and a synthetic DMA packet. Both calls reach the unsupported-function result [15h](https://www.edm2.com/index.php/Input/Output_Device_Driver_Reference/PCMCIA_Architecture) in both builds. As positive controls, AF20h and AF30h each reach recognized handlers. The test stops at dispatch or error return, before any hardware operation. It establishes a limitation of these specific builds. It cannot measure the controller or identify the driver currently loaded on any laptop.

| Archived build | SHA-256 |
| --- | --- |
| 2.21 | `ea5ee4d04c046d9b8d99db8d9aee25ca0e6c82c0c34cbdab8e8dcad6bc5bad69` |
| 3.15 | `ae6a1ba9304f829c07b5711e6651f50e68360a7da0b7db0d040095168926c745` |

**Wiring check still needed [P].** Identify the planar and controller markings. For each socket, trace [pin 62 (SPKR#) and pin 61 (REG#)](https://www.edn.com/pcmcia-card-pc-card-pin-designations-i-o-mode/) to the controller. Establish whether that controller can interpret SPKR# as DREQ# and return a DMA acknowledge cycle. Then check the host-side DRQ, DACK# and terminal-count path at the ISA interface using the correct pinout and board schematic or unpowered continuity measurements. A connected speaker pin or a working IRQ alone cannot establish any of those functions. Direct controller programming could bypass the IBM software limitation only if the necessary hardware exists.

### ThinkPad X60s and Ricoh CardBus

**The bridge family has the right request input. The standard legacy DMA route ends at the Intel chipset.** A [published X60s PCI inventory](https://math.dartmouth.edu/~sarunas/x60_etch.html) shows an RL5C476 II function alongside Ricoh FireWire and SD functions and an Intel ICH7-M. This is a reference system. No measurements were made on the owner's X60s.

- **Socket side [R].** Ricoh's [R5C476II feature list](https://pcmcia-cs.sourceforge.net/specs/AP476IIE10.pdf#page=4) includes distributed DMA for 16-bit PC Cards. [Misc Control 2](https://pcmcia-cs.sourceforge.net/specs/AP476IIE10.pdf#page=32) at A0h–A1h provides a DREQ selector in bits 12–11. Binary 11 selects BVD2/SPKR#, the WavJammer's declared source. Reset value 00 disables the input. These fields alone do not configure a transfer.
- **Identity [R, P].** The PCI name can also appear on a multifunction device. For example, the [R5C841](https://www.thinkwiki.org/wiki/Ricoh_R5C841) presents a 476-II-compatible CardBus function. Verify the exact IC and revision before applying a register description. The socket pin 62 connection on this board remains unverified.
- **Host side [R].** [Intel's legacy DMA analysis, §§2.1.1.1–2](https://www.intel.com/Assets/PDF/whitepaper/318244.pdf#page=7) excludes distributed DMA on the ICH family and documents removal of the separate PC/PCI request and grant signals starting with ICH6. Ordinary PCI bus mastering does not forward legacy ISA DMA programming. Even with pin 62 connected, there is no documented transparent ISA DMA path through ICH7-M.
- **Open experiment [P].** First inventory the PCI functions, revisions and subsystem IDs read-only. Check the exact chip documentation for an independently programmable DMA engine and its register map. Such a path would require a dedicated driver. No direct engine programming, working DOS channel or DMA playback is established here.

### Other hosts

**Original ThinkPad 560 and 560E.** The [ThinkPad controller list](https://ardent-tool.com/misc/pcmcia_thinkpads.html) identifies a Cirrus Logic CL-PD6729. Its [Device Capability Byte A, page 69](https://pcmcia-cs.sourceforge.net/specs/pd6729db.pdf#page=69) has Slave DMA fixed at zero (extended index 36h, byte bit 3, overall bit 19). Its [pin description, page 13](https://pcmcia-cs.sourceforge.net/specs/pd6729db.pdf#page=13) provides no documented DREQ# route on the speaker input. There is no supported route identified for this combination. The model lookup is provisional until the particular machine's controller and board revision are checked. ExCA identification alone cannot verify the wiring. The 560X/Z and different 760 variants require separate checks.

**Useful comparison for a bench host.** A [PD6722 with the connections in Figure 16](https://0x04.net/~mwk/doc/intel/24936901.pdf#page=98) documents the relevant feature. Its IRQ10 and IRQ9 pins can become ISA DRQ and DACK# lines, with terminal count through the VPP_VALID# pin. The board must actually connect them. See [Extension Control 1](https://0x04.net/~mwk/doc/intel/24936901.pdf#page=79) and [§15.4](https://0x04.net/~mwk/doc/intel/24936901.pdf#page=99). On **this controller** the SPKR# selector is 11 binary in bits 7–6, whereas the CIS uses 01 binary in bits 3–2. The socket must be in I/O mode, conflicting speaker/LED functions disabled and DMA routing enabled. Do not copy this controller's register settings to a PD6729 or a different bridge. A chip name alone is insufficient to recommend a particular laptop or adapter.

### Expected electrical cycle [R, P]

1. The [16-bit PC Card electrical interface §4.5.1](https://ptacts.uspto.gov/ptacts/public-informations/petitions/1523400/download-documents?artifactId=LWBPSmYnLXFykZhmUgERs-hX1woOtlxJD-LYOGZg1FIG-E0sF4z4R8E#page=46) defines an active-low card request held until acknowledgment. Look on BVD2/SPKR# in this profile. Reusing this signal does not mean sound samples travel on the speaker pin. The analog output is separate.
2. In the [PD6722 example](https://0x04.net/~mwk/doc/intel/24936901.pdf#page=98), the bridge translates the request into a host DMA handshake. The socket presents REG# **high** during the DMA I/O cycle, distinguishing it from ordinary I/O with REG# low. The card sees acknowledgment in the cycle itself.
3. For playback, expect a write **to the card** with IOWR# and data on D7–D0. On this bridge WE# marks the last cycle when host terminal count is passed through. In the opposite direction the corresponding pair is IORD# and OE#. These expectations are for a logic analyzer. No F005 signal timing, request threshold or capture capability has been measured.

### What a driver still needs [P]

The enabler allocates resources. A playback driver must also set up a supported host transfer engine and arm the card. Start with a bounded memory-to-device transfer from a dedicated buffer that obeys the specific controller's address, alignment and boundary rules. Keep transfers disabled until the card's playback setup is understood. Use the actual grant, a timeout and an explicit stop path. Monitor residual count and errors.

The central unknown is what the F005 does with an acknowledged byte. It might feed the codec directly or feed an intermediate buffer. We have no verified DMA-specific codec setup, start/stop sequence, FIFO threshold, bank selection, auto-initialization, block interrupt behavior or transfer endpoint. The card's [two 16 KiB banks](HARDWARE-560.md) and B+0 data port were measured for CPU access. Do not assume that a DMA cycle is an addressed write to B+0, or that a codec frame count is a host DMA byte count. No new endpoint should advertise working DMA on this evidence alone.

## Validation plan

1. **Qualify the host.** Record model, board revision, controller ID, wiring evidence and DOS service versions. Check 16-bit PC Card DMA, SPKR# routing and an available 8-bit channel. Stop if any prerequisite is missing.
2. **Verify the allocation.** Record the AF3Ah result, granted channel, AF30h result, index, IRQ and windows. Check the committed socket configuration and actual COR with the owning service. A synthetic grant or an 08h software flag does not pass this test.
3. **Separate signaling from playback.** With volume at minimum, use a suitable interposer and monitor SPKR#, REG#, IOWR#, WE#, IRQ and the data lines. Compare the ordinary and extended profiles for the same window. Establish the card's arm sequence before enabling host transfers. If no request appears, distinguish missing initialization from absent hardware support.
4. **Prove the data path.** Use a short distinctive low-amplitude mono pattern and guard bytes. Correlate card requests, acknowledged writes, byte order, host count change, terminal count and the analog recording. Exclude port-copy fallback. Repeat with a second length and a silence control. An IRQ alone is inconclusive.
5. **Verify recovery.** Stop the source and transfer engine, quiesce requests, release resources and confirm the prior CPU path still plays. Test failed allocations separately. Record results by card revision, socket and software version. Never leave an armed DMA channel pointing at released memory.

## Reproducibility and limits

The [test cases](dma-vectors.json) describe isolated 16-bit emulation with synthetic services. The analyst inspected the two DOS clients privately. The model exercised the helper descriptor, client capability gate, product check, profile and table handling, and the helper's allocation and release routines. The default client resource structure was passed to the helper with the chosen profile list. INT 1Ah replies were supplied by the test harness. The tests did not execute a full DOS boot, simulate the socket electronics or play audio.

- Discovery failed when the helper was absent. With a matching helper, capability 0000h blocked only the DMA choice and 0008h allowed both choices past that check. In a separate isolated helper initialization the baseline flags changed from 0003h to 000Bh when the DMA capability was added.
- Socket 1, IRQ 7 and channel 3 were test inputs. With zero to three preceding DMA refusals, the next candidate succeeded. Each unsuccessful candidate released its IRQ and I/O. The successful release sequence included the same channel 3. With four refusals returning status 20h, the routine returned 3A20h and never reached RequestConfiguration. No implicit ordinary profile followed in that routine.
- The eight application flag cases were tested separately with synthetic resource results. The comparison covers the profile-dependent fields at table construction. It does not establish the final state of every multiplex call or optional mode.

| Private source | SHA-256 |
| --- | --- |
| WAVJAMMR.EXE 2.00.B | `080af36dc6dc6d2bcd3a118fb8fcc5bfea52999adccc3391a60e158087fe3fd4` |
| NMCUTIL.EXE 2.30 | `9e9c604b0b4f8b1c7029e1246963516b255686d659a6fd2d95ef24d954fc4d04` |

Only interface observations and derived tests are published. Apply the [project's review procedure](EVIDENCE.md) before passing these findings to an independent implementer.
