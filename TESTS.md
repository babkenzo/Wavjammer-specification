# Validation and measurements

Use [vectors.json](vectors.json) as **external input and expected output**, with the [evidence classes](EVIDENCE.md). All JSON numbers are decimal. The packed table and query strings are hexadecimal. There is no executable code or original audio in the fixture. Use independent test generation.

## 560 follow-up [H]

See the [measurement report](HARDWARE-560.md), [timing rows](irq560.csv) and [hardware vectors](hardware-vectors.json) for completed portions of M1–M5. The original [software vectors](vectors.json) retain the legacy two-burst behavior for regression testing. They do not specify correct bank selection.

## What has actually worked [H]

| DOS host | Resources and result | Limits of the evidence |
| --- | --- | --- |
| ThinkPad 760 | F005, 390h and 530h, IRQ 5, FM mapped at 388h. Digital effects and music together at 390h in Warcraft II and Heroes II. Digital playback also reported in Rayman, Abuse and GTA8 at 390h and MDK and SkyNET demo at 530h | Several games required separate client or configuration corrections. This does not certify stock game releases or the exact active format |
| ThinkPad 360 | Configuration at both bases and clear Abuse gameplay at 390h | Setup could stutter or freeze with different clients. Repeat setup and FM remain open |
| ThinkPad 560 | With onboard audio disabled both layouts configured. Two clear digital samples at 530h. Warcraft I music worked after selecting a genuine Ad Lib path alongside working digital audio | No isolated FM measurement or confirmed base for that last game. Onboard audio previously answered at 388h. Digital-only 390h passed configuration |

These are historical outcomes. The tests below are a proposed independent qualification suite. Use a low-volume, controlled output. Prefer an instrumented capture of newly generated stimuli.

## Offline pass criteria

| ID | Stimulus | Expected observation |
| --- | --- | --- |
| C1 | Build a synthetic tuple chain from the decoded fields. Vary tuple order and include an unknown tuple | Both split layouts survive. No reliance on string equality or historical offsets |
| C2 | Truncate a range, remove the selected entry, overlap FM, occupy IRQ 5 or truncate 530h to 130h in controller readback | Refuse the invalid choice, avoid audio writes and roll back owned state |
| C3 | Select 380h with IRQ 5, 530h without FM, or E005 for F005 combined | Reject for this profile |
| D1 | For each discovery case call 00h, 01h, 0Ah and 10h, with zero then nonzero input sentinels | Signature, table and registers match. Check post-return state. Only pointer contents, never fixed pointer addresses, are compared |
| D2 | Unknown multiplex ID or unsupported function. Install a later handler, then request unload | Chain unrelated requests. Refuse unsafe unload. No dangling table pointer |
| P1 | For each audio case, supply two distinct blocks, then two more on two qualified IRQs | Verify format, count low then high, 2N bytes initially in two explicitly selected banks, N per IRQ and exact host payload order. No host DMA writes |
| P2 | Feed each control status independently at startup and again on an IRQ invocation | Compare alignment and two 04h strobes. Bit 6 determines refill in this client model even when bit 7 is unchanged |
| P3 | Supply zero length, partial frame, odd byte count or an overflowing count | Reject before streaming. No silent truncation |
| P4 | Hold busy or calibration indefinitely, suppress IRQs, force continuous IRQ or remove device in a model | Bounded failure and cleanup. No infinite wait, stale DMA ownership or unbounded interrupt loop |
| F1 | Exercise an Ad Lib timer probe and an original quiet test note while starting and stopping PCM | Independent FM and PCM index latches. PCM traffic cannot change FM address selection |

### Legacy client transaction [S, P]

Use B=0390h, 11,025 Hz U8 mono, N=1,024 and synthetic initial status 40h. This is a normalized transaction checklist, not a full bus capture. Complete readiness, muting and interrupt setup as in the [driver guide](DRIVER.md).

1. Expect codec format 03h and count 03FFh, including low FFh and high 03h at the indexed count registers.
2. For this legacy client only, expect control 02h at 039Eh. Write 04h there before the first 512 words to 0390h. Write 04h again before the next 512 words. This can overwrite the same bank. For new drivers insert 03h before the second rewind and another 03h after the second fill. Enable playback.
3. For a qualified IRQ, expect status clear at 0396h, host completion, control 04h at 039Eh, then 512 words to 0390h. Two accepted IRQs bring total payload to 4,096 bytes. For a call with synthetic status 80h, this client emits no sound-port writes.
4. The nominal steady-state period is 92.880 ms. The simulated status inputs cannot establish that the hardware generated an IRQ, its width, or the first interval after start.

For payload comparison in a model, generate byte i of block j as (37i + 53j + 11) modulo 256, starting both indices at zero. Word zero of block zero is 300Bh on little-endian output. **Do not play this pattern through speakers.** For live tests generate short sine bursts at 330, 440, 550 and 660 Hz in A–D order with silence at their boundaries, gentle ramps and at most 3% full-scale amplitude. Start with silence. Repeat alternating left and right with the other channel silent.

## Measurements needed on an original card

Prioritize M1–M3 before freezing a hardware design. Start with F005, 390h, IRQ 5, onboard audio clear, a known working socket and plain DOS. Keep an independent watchdog or manual recovery path. No destructive memory-size probing or unknown command sweeps.

| ID | Change one thing at a time | Record and decide |
| --- | --- | --- |
| M1 | Cold enable, stop/start and warm re-enable. Observe normal software accesses passively first | Capture COR readback, reset delays, ready transitions, 0Ch ID and phase before priming. Determine if extra reads change state |
| M2 | Play four distinct quiet markers. Capture status at prime, block completion, clear and next transfer | Correlate bit 7 with consumed vs writable block. Correlate bit 6 with actual IRQ line assertion and deassertion. Distinguish the 02h/03h and 04h effects |
| M3 | Begin with 1,024-byte blocks. Compare 512 and 2,048 only after baseline passes. Measure at least 100 steady intervals per case | Compare median and jitter with F/R. Establish supported lengths and whether the boundary follows count, strobe or fixed storage. Successful lengths give a lower bound only |
| M4 | Keep bytes fixed, vary the four formats, then rates. Repeat at 530h | Check signedness, word order, left/right separation, rate error and absence of stale tails. Measure mixed FM and PCM levels |
| M5 | In a supervised, muted test after recovery works, delay one refill, then stop and re-prime | Record repeat, silence, loss or IRQ storm and first clean restart. Restore immediately on unexpected behavior |
| M6 | With a qualified bus fixture, observe normal reads/writes, including FM status and word writes | Measure cycle width, byte lanes, I/O wait, alias behavior and interrupt polarity. DOS logs alone cannot establish these |

Record host, controller, card ID, socket, power state, selected layout, IRQ, client revision, clock source and resolution, block number, format, count, timestamps, port, direction, width, value or synthetic block identity, status before and after service, and output observations. Keep unfiltered traces in the research workspace. Publish reviewed numeric results, confidence and counterexamples only.

A pass in a game menu is insufficient. Test isolated and repeated effects, concurrent music, a full exit, unload and a second run. Noise with valid discovery suggests a format, alignment or count mismatch. Repetition suggests stale data or a producer cursor error. Clicking or hangs justify checking the offsets, IRQ selection and acknowledgement before trying a different base. These are diagnostic leads, not unique causes.
