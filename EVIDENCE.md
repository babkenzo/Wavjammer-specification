# Evidence and separation of roles

This repository is the specification side of an interoperability project. **A new implementation should begin in a separate, empty workspace.** The analyst had access to earlier research involving existing software. The resulting observations have mixed provenance. No claim of a historically isolated analyst, independent legal review, or guaranteed clearance is made.

## What may cross the boundary

| Class | Source and scope |
| --- | --- |
| **C** | Configuration facts decoded from a 2,048-byte logical attribute-space capture from a ThinkPad 760, card 0057:F005. SHA-256 of the private capture is `6e6bb6d19fbd7fe2c43b5b0b91ff892459f1060ee35b7fe1659d588ec1c74b11`. The [complete tuple decode](CIS.md) and [structured field values](cis-f005.json) are published. The raw capture remains private. Later-standard interpretations are identified separately. |
| **H** | Tests with the physical card under DOS, including [direct register, storage and IRQ measurements](HARDWARE-560.md), setup reports and listening by the operator. The measurement plan was informed by prior software observations. A successful run establishes that combination. It is neither an instrumented bus trace nor a measurement of analog fidelity. |
| **S** | Software interface observations. The [DMA study](DMA.md) includes private inspection of the original DOS software and isolated execution with simulated service replies. Vendor package documentation and Windows configuration defaults are identified separately there. Includes DOS interrupt responses and port transactions obtained with synthetic register values, simulated interrupt service and test buffers. Some observations come from earlier compatibility research that included inspection of third-party programs and tests with modified clients. These are requirements a host can impose, not proof the card implements a particular circuit. |
| **R** | Public interface documentation, cited where used. Related codec and synthesizer documentation provides design guidance only. |
| **P** | Engineering proposal, derived expectation or open hypothesis. Validate independently before promoting to a hardware requirement. |

The observations were reduced to numeric interface facts, test outcomes and original descriptions. No vendor or game binary, driver listing, code excerpt, patch, firmware, artwork, full CIS image, sample recording or proprietary manual is included. Names identify interoperability targets. The source material and the implementation workspace should remain separate.

## Procedure for the project owner

1. Have an independent reviewer check the packet against your source-use rules. If the project allows only direct hardware measurements, **exclude S and all mixed or dependent claims** until remeasured. This will leave a smaller specification.
2. Freeze an approved revision by commit hash. Supply only the reviewed files, with their classifications intact, to a fresh agent or team. Disable shared history, memories and access to research folders. Use a separate repository with no prior implementations or game installs.
3. The implementer should record inputs, authorship, dependencies, design rationale, original test generation and commit history. Use original text, logic, schematics, identifiers and assets. Review third-party components and standards on their own terms.
4. A separate tester may operate lawfully available hardware and software. Return only reviewable interface observations, synthetic stimuli and discrepancies. Keep raw materials private. For each change record who measured it, hardware revision, conditions and uncertainty.
5. Before distribution, review intended countries, applicable agreements, identifier assignments, trademarks, patent claims and third-party licenses with qualified counsel. No permission to reuse another vendor's IDs, branding, software or circuitry is implied. The project owner should choose documentation licensing explicitly.

For context in the US, the [Copyright Office's computer program guidance](https://www.copyright.gov/register/tx-programs.html) distinguishes protected expression from functional ideas. [USPTO patent guidance](https://www.uspto.gov/patents/basics/patent-process-overview) describes separate rights over making and using inventions. Independent authorship alone does not answer patent questions. This project has made no patent-expiration or freedom-to-operate determination.
