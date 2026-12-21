# 14. Experimental Research Programme

No experiment has been run. "Expected" means predicted.

## Common protocol (applies to every experiment)
- **Data collection:** scripted runs write raw output, a manifest (tool versions, seeds, parameters) and hashes.
- **Reproducibility:** pinned container; one command reruns; physical work also records instrument, settings, board and temperature.
- **Validation:** compare with an independent reference, then run the fault-injected variant, which **must** be rejected.
- **Software:** Python harness plus the tools listed. **Equipment:** a workstation unless stated.

## E1. CMOS inverter
- **Objective:** first physical → logic bridge.
- **Tools:** ngspice, SKY130 PDK.
- **Method:** DC sweep; transient across load, voltage, temperature, corners.
- **Data:** v(in), v(out), supply current.
- **Expected:** steep transfer curve; delay grows with load.
- **Analysis:** V_IL, V_IH at slope −1; t_p; ∫V·i dt.
- **Validation:** NOT truth table; compare delay with 0.69RC estimate as a sanity check only.
- **Success:** correct logic at all tested valid points; ambiguous samples marked X.

## E2. NAND and NOR
- **Objective:** multi-input abstraction and internal nodes.
- **Method:** all 4 input vectors and all 12 transitions.
- **Data:** node waveforms.
- **Expected:** input-order-dependent delay; charge effects on internal nodes.
- **Analysis:** per-arc timing.
- **Validation:** truth table.
- **Success:** 100% logic match; timing arcs extracted.

## E3. XOR
- **Objective:** recognise one function across different transistor topologies.
- **Method:** two or more XOR designs.
- **Data:** netlists, waveforms.
- **Expected:** same Boolean function, different delay and energy.
- **Analysis:** channel-connected components; BDD or SAT equivalence.
- **Validation:** exhaustive vectors.
- **Success:** topologies proven logically equal; mutant rejected.

## E4. Half adder
- **Objective:** first composition of bridges.
- **Method:** compose XOR and AND cells.
- **Data:** waveforms, netlist.
- **Expected:** sum = a⊕b, carry = a∧b.
- **Analysis:** composed preconditions, including timing.
- **Validation:** exhaustive.
- **Success:** composed bridge checked automatically.

## E5. Full adder
- **Objective:** hierarchical recognition.
- **Method:** e.g. a 28-transistor mirror adder, then a 4-bit ripple adder.
- **Data:** 8 vectors per adder; 512 for 4-bit.
- **Expected:** carry delay grows with chain length.
- **Analysis:** a + b + c_in = s + 2·c_out.
- **Validation:** exhaustive; blind recognition with names removed.
- **Success:** word-level add recovered; carry fault found with counterexample.

## E6. Flip-flop
- **Objective:** state and time.
- **Method:** sweep data arrival around the clock edge.
- **Data:** clock, data, output waveforms.
- **Expected:** capture window; slow or unresolved output near it.
- **Analysis:** setup, hold, clock-to-Q.
- **Validation:** RTL D-register semantics.
- **Success:** register abstraction valid only under stated timing; violations flagged.

## E7. Register
- **Objective:** word-level state.
- **Method:** 8-bit register with enable and reset.
- **Data:** cycle traces.
- **Expected:** hold or load behaviour.
- **Analysis:** transition relation; induction.
- **Validation:** SymbiYosys against specification.
- **Success:** proof for all states; grouping recovered from anonymous netlist.

## E8. ALU
- **Objective:** distinguish operations sharing hardware.
- **Method:** synthesize an 8 and 32-bit ALU; hide opcode meanings.
- **Data:** netlist, simulation traces.
- **Expected:** shared adder; mux selection.
- **Analysis:** case split on control bits; SMT.
- **Validation:** golden RTL (hidden from reconstructor).
- **Success:** F1 ≥ 0.85 for operator identification over held-out designs.

## E9. Simple processor
- **Objective:** gates → instruction semantics.
- **Method:** own single-cycle 8-bit CPU.
- **Data:** netlist, cycle traces.
- **Expected:** fetch-decode-execute state machine.
- **Analysis:** refinement with stuttering.
- **Validation:** its written ISA; mutated CPU.
- **Success:** every instruction proven or bounded-proven.

## E10. RISC-V execution
- **Objective:** use a real ISA.
- **Tools:** Spike, QEMU, Sail RISC-V, an open RV32I core in Verilator.
- **Method:** run architectural tests and random programs in lockstep.
- **Data:** retired-instruction traces.
- **Expected:** agreement, apart from permitted implementation choices.
- **Analysis:** first divergence localisation.
- **Validation:** Sail as reference.
- **Success:** zero unexplained divergences.

## E11. C program execution
- **Objective:** source → binary → trace bridge.
- **Method:** gcd, CRC, sort at several optimisation levels.
- **Data:** IR, binary, trace.
- **Expected:** very different instructions, same observables when UB-free.
- **Analysis:** simulation relation with loop invariants.
- **Validation:** sanitizers, differential tests.
- **Success:** all agree on tests; straight-line parts proven; loop grade reported.

## E12. Cross-language comparison
- **Objective:** equivalence with preconditions.
- **Method:** same tasks in C, Rust, Python, Java, with deliberate overflow cases.
- **Data:** outputs, exceptions.
- **Expected:** equal in safe range, different outside.
- **Analysis:** refinement relative to Π.
- **Validation:** boundary tests.
- **Success:** every seeded difference detected; no false "equivalent".

## E13. Cross-architecture execution
- **Objective:** preserve behaviour across ISAs.
- **Method:** RV64 and AArch64 builds under QEMU, later on boards; concurrency litmus tests.
- **Data:** event traces.
- **Expected:** sequential match; weak-memory differences in racy tests.
- **Analysis:** observable trace refinement.
- **Validation:** herd-style memory model results.
- **Success:** all differences explained by stated semantics.

## E14. Unknown hardware reconstruction
- **Objective:** blind reconstruction.
- **Equipment:** FPGA board, logic analyzer; a second person writes hidden designs.
- **Method:** first use resettable deterministic Mealy machines with controllable inputs, observable outputs, and a declared maximum of 8 state bits (at most 256 abstract states). State the reset, input-alphabet, output-alphabet, and query-budget assumptions. Train and evaluate on separate design families; reveal the hidden implementations only after candidate submissions. Treat physical microcontroller work as a separate follow-on experiment with its own noise and repeatability protocol.
- **Data:** reset and input sequences, timestamped I/O traces, candidate machines, query counts, and later physical power traces with calibration metadata.
- **Expected:** small machines may be identified up to observational equivalence; rare triggers and inaccessible states may remain unresolved.
- **Analysis:** report candidate-set size, distinguishing-query count, state-transition coverage, and recovery under state renaming. A design is recoverable only relative to the declared query interface and hypothesis class.
- **Validation:** reveal the design only after submission; compare the candidate against held-out sequences and an independent equivalence check where feasible.
- **Success:** ≥ 80% of the benchmark designs that are identifiable under the declared interface are recovered up to observational equivalence within the fixed query budget. Every non-recovery reports the remaining ambiguity or the failed assumption; do not count an unidentifiable design as a reconstruction failure or report a guessed design as recovered.
