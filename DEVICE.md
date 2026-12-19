# Designing a compatible endpoint

This is an original **proposed** architecture **[P]**. The [560 measurements](HARDWARE-560.md) establish host bank size and IRQ cadence. Internal circuits and electrical timing remain open. Aim first for an observable contract in a software model. Physical PC Card design needs separate electrical qualification.

## Choose a compatibility target

| Target | What must work | What can wait |
| --- | --- | --- |
| Independent driver with a new card | own authorized identity, safe enumeration, 390h PCM layout, native 388h FM, reliable IRQ 5 | historical plug-and-play identity, other ports |
| Existing games with a new enabler | above plus [DOS queries](DOS.md), legacy register and buffer behavior, 530h fallback | original enabler acceptance |
| Existing enablers | card identification policy, CIS selection, controller negotiation and reset/readback behavior must also match | cannot promise this from the present evidence |

Use an assigned identity and original product strings for a new physical product. Teach a new enabler to recognize that identity and expose the required game interface. A historical ID in a capture is an identification fact, not an assignment for new hardware. Existing software that insists on the original ID may decline the device.

## Proposed functional blocks

| Block | Responsibility | First acceptance check |
| --- | --- | --- |
| Attribute responder | serve independently authored tuple data and a writable configuration register at 0100h | enumerate with I/O initially quiet, reset returns to a known state |
| I/O selection | route enabled cycles to FM, codec or stream port | data at B and control at B+0Eh never alias, 388h remains fixed across split layouts |
| Codec register model | index latch, busy and mode transitions, selected data, output controls, count and interrupt enable | return 8Ah at 0Ch, allow bounded calibration and readback |
| Stream storage | accept fixed-port word bursts while a different block is consumed | distinct A and B markers survive explicit bank selection |
| Audio scheduler | consume entire frames at the selected rate, advance interval state | count 03FFh expires after 1,024 frame periods |
| Interrupt logic | expose pending and phase separately, route enabled requests, accept clear | no duplicate refill while one request is outstanding |
| FM path and mixer | independent Ad Lib behavior with timer/status, mix with PCM and controlled gain | FM continues during PCM start, refill and stop |

A programmable logic front end and a digital audio engine are one option. A software model can use the same externally visible tests. Neither requires knowledge of the original component layout. Consider a licensed or independently developed synthesis implementation. Do not import vendor ROMs, instrument assets or bitstreams.

## First behavioral model

Implement the [observed ports](CARD.md) at the boundary. Make uncertain behaviors configurable and label the selected assumptions in test output.

| State | Input | Proposed externally observable result |
| --- | --- | --- |
| Disabled | valid configuration and host mapping | selected ports respond, no playback IRQ |
| Idle | codec format and count accepted | busy and calibration become clear within a documented interval |
| Prepared | alignment command and two block transactions | retain both blocks when the host selected different banks |
| Primed | playback enable | start the selected DAC stream with a configurable phase relationship |
| Running | F frame periods elapsed | when interrupt output is enabled and previous status cleared, toggle phase, set pending and request IRQ |
| Pending | codec status clear | clear the acknowledged request, keep the other block playing |
| Running or pending | 04h and full data burst | rewind and update the currently host-visible bank |
| Any active state | stop or reset | stop consuming and suppress runaway interrupts, define what persists |

Use two independently writable 16,384-byte banks with a shared 14-bit host byte cursor. Map byte and word cycles at B to the selected bank and advance by one or two modulo 16,384. In the stopped state 03h toggles bit 7 and 04h rewinds the cursor. Repeating 04h without a phase change targets the same bank. Verify with [the bank vectors](hardware-vectors.json). Generate the interval from the codec count in frames independently of how many bytes were written.

Distinguish codec status from the external request. With codec interrupt output disabled, model recurring codec bit 0 without automatic phase changes. With output enabled, a still-pending event should be able to mask a subsequent expiry, as in the delayed-acknowledgement experiment. A zero write to B+06h clears codec bit 0 and card bit 6 while leaving bit 7 unchanged. Start with a separate DAC cursor and configurable playback bank relation. The observed host cursor is insufficient to determine either.

Keep the pending latch and phase bit independent. Let counters record event generation, acknowledgement, underrun and overflow. Provide selectable phase polarity, reset phase, interrupted-burst behavior and late-refill policy. For the historical profile, preserve each bank's data across missed refills. Whether it repeats audibly remains unresolved. A protective alternative can mute on starvation. These are protective design decisions. Measure before claiming historical behavior. If acknowledgement and the next expiry coincide, preserve the new event. Test with interrupts masked for a full interval.

## Physical implementation gates

1. Confirm the correct PC Card generation, keying, supply limits, pin assignments, card detect, inrush, reset and sequencing against authorized standards and the actual socket. Verify regulator, translator and connector ratings independently. This packet contains no pinout or safe power schematic.
2. Keep outputs high impedance until the relevant read is selected. Check byte lanes, word order, wait states, address decoding, inactive windows, interrupt electrical form and bus turnaround with a protected fixture. Never drive an unused data lane or power an unpowered host through signal lines.
3. Separate the host bus and sample clock domains. Transfer ownership with a handshake or an asynchronous FIFO, synchronize reset release and latch status coherently. Budget storage for the largest supported transaction and worst-case service delay. At 44,100 Hz stereo 16-bit, payload alone is 176,400 bytes/s. Test bursts and simultaneous FM writes.
4. Verify audio output bias, coupling, level, clipping and channel assignment into a suitable measurement load before attaching a speaker. Provide a muted power-up and stable sample clock. Use a limiter while validating untrusted streams.
5. Run the [differential tests](TESTS.md) before advertising compatibility. Record separate claims for digital playback, FM, discovery, electrical conformance and interoperability with each host. Recording, duplex, input routing, suspend/resume and extended FM remain outside the current profile.
