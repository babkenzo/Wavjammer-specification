# ThinkPad 560 • F005 hardware observations

This report documents one specimen under real DOS. **[H]** denotes direct measurements and listening results. The experiment design used the previous interface hypotheses. No existing game or diagnostic program supplied the PCM stream. The socket was configured by a compatibility enabler. No external bus analyzer, oscilloscope or calibrated frequency counter was attached.

## Main correction to draft 0.1

**A write of 04h to B+0Eh rewinds the host transfer position in the selected bank. Two such writes with data after each can overwrite the same bank.** A stopped-card 03h write toggled bit 7 and selected the other storage. A pair of sequential bursts preceded only by 04h is a useful legacy software test, but is insufficient to guarantee two distinct blocks. Use [the revised priming procedure](DRIVER.md#3-start-without-a-race).

## Bench and reset context

The ISA-compatible socket controller responded at 03E0h, socket 0. IRQ 5 was initially masked. FM was at 0388h. The DOS service was WJGO 0.3 (CRC32 B7B2C48A) at multiplex ID E0h. Queries 01h and 0Ah agreed on flags 13h, IRQ 5, digital base, control displacement 0Eh and data displacement 00h. Port values and byte sequences below are hexadecimal. Counts, lengths and times are decimal.

| Snapshot | B=390 | B=530 |
| --- | --- | --- |
| Socket registers 00–07 | 82 FF 90 65 00 00 C0 02 | 82 FF 90 65 00 00 C0 02 |
| Socket registers 08–0F | 90 03 9F 03 88 03 8B 03 | 30 05 3F 05 88 03 8B 03 |
| Card B+0E / codec B+06 after enable | 00 / CC | 00 / CC |
| Indexed codec 00–07 after settling | 00 00 80 80 0B 0B 0C 0C | 00 00 80 80 0B 0B 0C 0C |
| Indexed codec 08–0F after settling | 00 08 00 00 8A 00 00 00 | 00 08 00 00 8A 00 00 00 |

These are post-enabler states. They do not specify silicon power-on defaults. Successful activation also implies the enabler's checks passed for COR C0h after writing 80h and 60h / 61h after writing 20h / 21h **[H, S]**. These COR results are inferred from the specific enabler's acceptance checks. No independent timing or readback trace of COR was taken.

## Bank addressing

Call the host-accessible storage with bit 7 clear **bank 0** and with it set **bank 1**. The names indicate externally observable selection. The physical organization could differ.

| Experiment with playback off | Result |
| --- | --- |
| At 530h, stream 32,768 increasing words into one bank. Rewind and sample every 256th word over 32,768 reads. Repeat on the other bank | With seeds 1000h and 9000h, first readback was 7000h and F000h respectively. The sequence repeated after 8,192 words in each bank. The last quarter of the written sequence survived |
| At both bases, write 8,192 words starting at 2000h in one bank and 8,192 starting at 5000h in the other. Compare every word | Zero mismatches in both banks. Two independent 16,384-byte regions, 32,768 bytes total visible. A second seed pair at 530h also passed |
| Read 8,192 words, then read four more or write a marker without rewinding | Next read began at word zero. A 7777h marker replaced word zero only among the initial four words inspected. The other bank still passed a complete comparison |
| Overwrite the start of the 5000h sequence with three byte writes 5A 69 78 | Rewound byte and word reads both gave bytes 5A 69 78 50 02 50 03 50. The fourth byte was retained |
| Read four words, send 02h, read four, send 03h and read four | 02h kept the selected bank and position in this test. 03h toggled the bank and reads continued from word index 8 there. This is consistent with a shared host cursor |
| Send 04h after a partial transfer | Next access started at offset zero in the same bank. A single 00h in a separate stopped test left the observed cursor and phase unchanged |

No evidence here establishes the number of SRAM chips, other address spaces, or the meaning of every bit combination. Tests used only volatile audio storage, with the DAC muted. Do not perform readback experiments on live user audio.

## From stopped banks to IRQ service

At 530h, with 1,024-byte unsigned mono blocks and playback stopped, bank 1 was filled with repeated 807Ah words. Bank 0 then received 807Bh followed by 807Ch, each with its own 04h rewind. The pre-start read of bank 0 returned 807Ch. The first word read after acknowledgement and rewind, followed by the replacement word verified after another rewind, was as follows.

| IRQ | B+0E first read | B+0E after clear | Old word | Replacement |
| ---: | --- | --- | --- | --- |
| 1 | C0 | 80 | 807A | 807D |
| 2 | 40 | 00 | 807C | 807E |
| 3 | C0 | 80 | 807D | 807F |
| 4 | 40 | 00 | 807E | 8080 |
| 5 | C0 | 80 | 807F | 8081 |
| 6 | 40 | 00 | 8080 | 8082 |
| 7 | C0 | 80 | 8081 | 8083 |

The eighth interrupt stopped the test. In the control run the two different bursts were separated by 03h and followed by another 03h, ending at phase zero. The initial bank 0 word was 807Bh. Seven IRQ reads with no replacement data alternated 807Ch, 807Bh, ending on 807Ch. Thus the bytes from a given bank return two IRQs later. The control run continued generating IRQs without refills.

After 103 acknowledged events, phase 80h survived playback disable, clearing status and re-entering setup. Writing 03h returned it to zero. Runs stopped after 102 events ended in phase zero. Always inspect the current phase when restarting.

## Which bank is audible first?

**Unresolved.** All listening checks used 390h, 11,025 Hz U8 mono, an initial host phase of zero and IRQ acknowledgement without new data. No output recording was taken. The status and marker results above describe the host side only.

| Stimulus | Outcome |
| --- | --- |
| Short alternating 330 and 880 Hz tones, then longer pairs | Sound audible. Starting pitch uncertain |
| Five 4,096-frame periods, one short beep in bank 1, silence in bank 0 | Two beeps reported on repeat |
| Beep moved to bank 0, with lead-in silence and a longer settling delay | One beep reported. This did not give the complementary count |
| Stop on the first IRQ after 12,288 frames. Two separated beeps in bank 0, three evenly spaced in bank 1 | Two separated beeps reported |
| Same first-IRQ test with the two patterns exchanged | One beep reported, matching neither complete pattern |

Both single-interval tests reached C0h on the first IRQ, at 1,328,261 and 1,328,205 PIT ticks. A clocked completion does not establish which payload was audible. Next, capture line output synchronized with playback enable and the IRQ, using a separate recording device. Include a reference run with identical banks, then change one bank only. Compare waveform markers and first-sample delay. Do not bake an assumed DAC-to-host phase relation into hardware yet.

## Interrupt and timing observations

The [timing table](irq560.csv) contains **1,421 IRQ 5 entries in 18 runs**. The initial 12-event pilot, marker experiments, delayed acknowledgement, polling and listening checks are separate. There were no unqualified IRQ 5 entries in the 18 runs. Each row contains one initial latency and one fewer steady intervals than IRQs. No game code participated in the measurement.

| At IRQ entry | After zero to B+06 | Interpretation for a host |
| --- | --- | --- |
| B+0E = C0, C0 on two consecutive reads | 80 | bank 1 visible |
| B+0E = 40, 40 on two consecutive reads | 00 | bank 0 visible |
| B+06 = CD in mono | CC | bit 0 cleared |
| B+06 = 89 in stereo | 88 | bit 0 cleared |

These pairs held throughout the table. In particular, do not compare the whole codec byte to CDh to qualify every interrupt. Two card reads and the codec read did not acknowledge the event. Bit 6 was already clear on the next card read after the codec clear, **before PIC completion**. Neither 04h nor the following refill changed the observed bank. When the codec interrupt enable was set, the observed bank alternated even with no refill.

| Test | Observation |
| --- | --- |
| Delay acknowledgement past the second expected expiry at 530h, 1,024 U8 frames | At tick 109,149 the first IRQ read C0h. Host sent PIC completion and masked IRQ 5 while leaving codec status pending. Polls of B+0E saw no change up to approximately tick 280,000. Card and codec still read C0h and CDh. One clear gave 80h. After unmasking, next IRQ at tick 330,812 read 40h. Subsequent intervals returned to normal |
| Disable codec interrupt output, mask IRQ 5 and poll B+06 bit 0 | Six CDh to CCh cycles at about 92.89 ms each. B+0E stayed 00h on every sampled read, including before each clear. Polling the codec alone did not reproduce the card phase changes |
| FM timer test at 388h while digital base was 530h | Status 00h initially and after clearing timers. Timer 1 preload FFh and control 21h produced C0h at all 256 sampled reads after the write delay. Stop/reset restored 00h. This confirms timer response only |

Treat pending as an indication, not a count of elapsed intervals. The delayed test does not say whether the DAC stalled or repeated data internally. The polling result is a reason to keep codec interrupt output enabled for the bank-switching playback design.

### Cadence

| Format | Burst bytes | Frames per IRQ | Measured mean at 390h | Measured mean at 530h |
| --- | ---: | ---: | ---: | ---: |
| 03, U8 mono | 1,024 | 1,024 | 92.88742 ms | 92.88745 ms |
| 13, U8 stereo | 1,024 | 512 | 46.44373 ms | 46.44373 ms |
| 43, S16 mono | 1,024 | 512 | 46.44371 ms | 46.44373 ms |
| 53, S16 stereo | 1,024 | 256 | 23.22185 ms | 23.22186 ms |

- **A–D** used legacy two-burst priming while muted. The second burst could replace the first. These are timing tests only. Each run has at least 101 steady intervals. The 12-event pilot at 390h had the same phase and clear pattern, with 110,831–110,832 ticks between events.
- **E** used distinct bank selection between muted fills and returned to phase zero. Each run has 17 steady intervals. **E1 and E2 deliberately mismatch burst length and count. Do not use them as playback settings.** A 1,024-byte burst with 512 frames produced 46.44 ms, while 512 bytes with 1,024 frames produced 92.89 ms. Interrupt cadence followed the programmed count. E3–E5 exercised 4,096, 8,192 and 16,384-byte bursts. The last used format 5Bh, stereo 16-bit at nominal 44,100 Hz. Completion does not verify data fidelity.
- For the 1,024-frame U8 cases at 390h, requested 11,025, 22,050 and 44,100 Hz gave 92.88742, 46.44370 and 23.22186 ms. Inferred rates relative to the host clock were about 11,024.1, 22,048.2 and 44,096.4 frames/s. Keep the nominal rates in drivers. The host timer was not calibrated against an external standard.
- The first IRQ was earlier than a complete steady interval. For A1 the difference was about 1.41 ms. Keep first latency separate from recurring cadence.

### How the data was collected

The probe latched the existing channel 0 PIT count and mode 3 output phase and combined them with BIOS ticks. Conversion assumes 1,193,182 ticks/s and a 65,536-tick cycle. It did not reprogram the timer. Time zero was immediately before setting playback enable. IRQ timestamps are from software entry, including dispatch latency. Measurements include I/O overhead. A timer rollover before the BIOS updates its counter can skew a stamp. The steady intervals showed no cycle-size outliers. In-handler duration estimates were discarded because masked timer rollover and a packing defect in the first batch made them unreliable. The entry stamps were stored separately.

The last timing columns begin just after the format write and just after clearing mode change, respectively. Every run observed index busy at some point and bit 5 of codec register 0Bh during settling. Total setup from format write to observed ready was roughly 13 ms at 11,025 Hz, 6.8 ms at 22,050 Hz and 3.7 ms at 44,100 Hz. A short first segment sometimes left a longer second segment. Avoid using either as a fixed hardware delay.

In A2 and B1, playback and IRQ shutdown completed but the fixed-delay restoration check did not complete the remaining mixer/count restore. The probe left outputs muted. The controller was unloaded and enabled again, and later probes polled calibration with a deadline. Runs C–E completed the restoration path. One later warm snapshot after repeating the volatile bank test returned 88h on 02h–05h, 80h on 06h–07h and 20h on 0Bh. These transient values are another reason to verify readiness before relying on mixer state. The CSV flag records reaching the restore path's end, not independent verification of every register.

## Remaining limits

These observations apply to a single F005 unit, direct controller configuration, socket 0 and IRQ 5. No test established E005 behavior, precise electrical reset or IRQ timing, analog channel order, recording, full duplex, hot removal, alternate IRQs, or compatibility with every game. External capture is the next priority. The packet includes reduced numerical results only.
