# Writing a driver from scratch

Start with the [F005 interface](CARD.md) and the [evidence boundary](EVIDENCE.md). This is a proposed engineering procedure **[P]** using the documented **[C, H, S, R]** interface. A first milestone is one quiet, repeatable, 11,025 Hz mono stream at 390h with IRQ 5, followed by concurrent FM. Use a disposable test session with external volume at minimum.

## 1. Acquire resources once

Choose one owner. With a PC Card stack, request configuration and resources through it. In standalone DOS, use a supported socket controller directly only when no services or other driver own it. If a compatible provider is already active, consume its [DOS queries](DOS.md) instead of reprogramming the socket.

1. Identify the controller and socket. Confirm presence, supported card voltage and board compatibility before power. The historical test setup treated this as a 5 V card. A CIS read comes too late to justify unsafe power. Never guess supply or apply programming voltage.
2. Reserve the IRQ, all I/O ranges and a temporary attribute mapping. Check peer sockets, legacy aliases, onboard FM and any upper-memory manager. An all-ones read alone is insufficient evidence of vacancy. Save all controller state that will change, including index selection.
3. Follow the controller's specified power, reset, stabilization and ready sequence with deadlines and removal checks. Map one available 4 KiB attribute page to card offset zero. Parse and validate the [CIS](CARD.md) before any configuration writes.
4. Prepare disabled I/O windows with inclusive end addresses, correct transfer widths and no unintended translation. Check limits by readback. In the tested model the COR at attribute 0100h receives 80h for reset and then the chosen index with reset released **[S]**. Respect reset timing. Verify the low six index bits. Log upper bits separately. The model allowed bit 6 to read high and did not determine physical IRQ signaling.
5. Route the IRQ to the selected socket in I/O mode. Enable the required windows and release the temporary memory mapping. Write zero to the card control port, wait for codec readiness and read index 0Ch. An unexpected ID is a failed probe. Apply conservative mixer settings from [CARD.md](CARD.md) with outputs initially muted.
6. Publish configuration only after these checks. On failure, undo owned changes in reverse order. If removal is detected, stop all card accesses and use the controller's recovery path.

### ExCA example [S]

The following **socket-relative register values** describe one modeled, already configured endpoint. They are useful for a test fixture, not a power-up script. The historical ISA index/data pairs were 3E0h/3E1h or 3E2h/3E3h, slot stride 40h. A PCI controller can have a relocated I/O BAR. The tested software recognized ExCA IDs 82h and 83h and modeled a Cirrus 1013:1100 PCI path. Controller and bridge documentation governs all board-specific choices.

| Relative register | 390h plus FM | 530h plus FM | Purpose |
| --- | --- | --- | --- |
| 03 | 65 | 65 | socket in I/O mode, IRQ 5 |
| 06 | C0 | C0 | both I/O windows enabled, temporary memory window off |
| 07 | 02 | 02 | I/O window control |
| 08–0B | 90 03 9F 03 | 30 05 3F 05 | digital start and end |
| 0C–0F | 88 03 8B 03 | 88 03 8B 03 | FM start and end |

All table cells are hexadecimal. For digital only, the model enables just window 0 with register 06h equal to 40h. A different controller can implement the same external resources with different values.

## 2. Size the stream

Let N be **bytes per block**, R be sample frames per second, C be channels, W be bytes per channel sample. Compute with sufficiently wide integers.

- Bytes per frame = C × W. Require N positive, divisible by this size and even for word output.
- F = N / (C × W). Require 1 ≤ F ≤ 65,536 for the codec count and an independently supported block size. The count field does not establish storage capacity.
- Program F − 1. Transfer N bytes, or N / 2 word writes, **per block**. Prime 2N bytes in two transactions.
- Nominal service interval = F / R seconds. Budget for interrupt latency, mixing and transfer time well inside that interval. Shorter blocks reduce latency at the expense of more interrupts.

| Format at 11,025 Hz | N | F | Count hex | Words per refill | Nominal ms |
| --- | ---: | ---: | --- | ---: | ---: |
| U8 mono | 1024 | 1024 | 03FF | 512 | 92.880 |
| U8 stereo | 1024 | 512 | 01FF | 512 | 46.440 |
| S16 mono | 1024 | 512 | 01FF | 512 | 46.440 |
| S16 stereo | 1024 | 256 | 00FF | 512 | 23.220 |

## 3. Start without a race

1. Allocate/export stable buffers and install an interrupt handler while the source is quiescent. Save masks and previous handler. Protect index/data pairs against concurrent access. Keep audio output muted. Avoid enabling an unhandled interrupt even briefly.
2. With playback disabled, prepare the count low then high. Set mode change at the codec address, select interface 09h with mode change set (49h) and request calibration with 08h. Select format 08h with mode change set (48h), then supply the format byte. Clear mode change by selecting 0Bh. Check index busy before register operations. Allow for calibration to begin and finish, with a bounded wait for readiness and calibration clear. Recheck settings. Abort on timeout. This follows the related [codec model](CARD.md#indexed-codec-s-r) and observed host requests.
3. Read B+0Eh. Request alignment with 02h when bit 7 is zero, 03h otherwise. For each of two prepared blocks send 04h to B+0Eh and N / 2 successive words to B+00h. Use the same address for every word. Start with two blocks of silence or distinct quiet synthetic markers.
4. With the handler ready, clear stale owned status, enable interrupt output through codec 0Ah bit 1 and allow the assigned IRQ. Start playback through codec 09h bit 0. The observed final value is 01h. Unmute at high attenuation. Check cadence and page observations before increasing volume. The exact order of interrupt enabling relative to format programming is a driver choice to validate. One client enabled it earlier while still stopped.

## 4. Refill, stop and recover

**[S]** One servicing pattern tests B+0Eh bit 6. If clear, it performs no refill or sound acknowledgement. If set, it writes zero to B+06h, issues the host interrupt-controller completion, writes 04h to B+0Eh and streams one full block. Other software observes bit 7 to track page changes. The model supplied the status bits. Physical assertion, deassertion and acknowledgement timing remain open.

**[P]** Use the platform's proper interrupt chaining and completion rules. For conventional DOS IRQ 5 the real-mode vector is 0Dh and a primary PIC completion uses 20h at port 20h. Keep the handler non-reentrant across a refill, particularly when completing early. Chain an unowned request without sending a second completion. Do not allocate, call DOS, print or busy-wait for another block in the handler. Keep a prefilled silence block for producer starvation.

Track submitted, completed and producer positions separately. Advance the host sequence **once per accepted interval**. Do not treat every poll of a high bit as a new event. Count late, duplicated and missing events. Bound the wait for the first interrupt and every subsequent one. Stop on an interrupt storm, timeout or impossible phase. Mute, disable playback and owned interrupt enables, clear pending status if present, drain in-flight service and restore the vector and masks. Re-prime both blocks before restarting. Never free an active buffer.

At final detach, close discovery and restore only resources still owned. Leave other sockets untouched. The direct DOS profile assumes no hot swap and no suspend. Power down before removing hardware. Validate with the [test plan](TESTS.md).
