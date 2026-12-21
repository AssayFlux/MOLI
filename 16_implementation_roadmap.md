# 16. Detailed Implementation Roadmap

I reordered your phases: a thin **vertical slice comes early**, and translation comes after equivalence. Month numbers assume 4–6 researchers from month 12. Phases overlap. Durations are estimates.

```mermaid
flowchart LR
 P0-->P1-->P2-->P3
 P3-->P4-->P7
 P3-->P5-->P7
 P3-->P6-->P8
 P6-->P9
 P7-->P9
 P7-->P10
 P8-->P11
 P9-->P11
 P10-->P11-->P12
```

## P0. Foundation (months 0–3)
- **Research / engineering goals:** know prior work / reproducible tool setup.
- **Tasks:** systematic review; run each tool once; define MOLI-0.
- **Prerequisites, dependencies:** none.
- **Tools:** ngspice, Yosys, Verilator, Spike, Z3.
- **Deliverables:** review, container, E1.
- **Testing:** clean-machine rebuild.
- **Accept:** E1 reproduces; review protocol and results logged.
- **Resources:** 1–2 people.
- **Risk:** endless reading. **Exit:** MOLI-0 specification frozen.

## P1. Vertical slice MOLI-0 (months 3–9)
- **Goals:** test the thesis / end-to-end prototype.
- **Tasks:** E2–E5; adder bridges to netlist, RV32I and four languages; mutants.
- **Prerequisite/dependency:** P0.
- **Tools:** Python, Z3, Clang, rustc, JDK.
- **Deliverables:** prototype, benchmark, workshop paper draft.
- **Testing:** exhaustive 4-bit, SMT for wider logic, mutation.
- **Accept:** all four levels linked; all mutants rejected; overflow differences reported.
- **Resources:** 1–3 people.
- **Risk:** hand-written bridges hide the difficulty (record manual lines). **Exit:** pass, or redesign the bridge model.

## P2. Formal specification and MOLI-IR v1 (months 6–15)
- **Goals:** semantics of core and bridges / parser, checker.
- **Tasks:** write semantics; mechanise composition; language decision gate.
- **Depends on:** P1.
- **Tools:** Lean or Rocq, Rust.
- **Deliverables:** spec 1.0, library.
- **Testing:** round-trip, property tests.
- **Accept:** composition theorem mechanised for the sequential core.
- **Resources:** 2–3 incl. a formal methods specialist.
- **Risk:** spec grows too large. **Exit:** spec frozen for P3.

## P3. State and execution engine (months 12–21)
- **Goals:** reference semantics / interpreter, trace store.
- **Tasks:** memory, control flow, replay, database, obligation generator.
- **Depends on:** P2.
- **Tools:** Rust, SMT, Parquet.
- **Deliverables:** virtual engine.
- **Testing:** differential against native and Spike.
- **Accept:** zero unexplained differences on the suite.
- **Resources:** 2–3.
- **Risk:** performance distractions. **Exit:** loops and memory programs run.

## P4. Languages (months 18–33)
- **Goals:** test H2 / front ends.
- **Tasks:** C, assembly, Rust, then Python and Java subsets.
- **Depends on:** P3.
- **Tools:** LLVM, CPython, JVM.
- **Deliverables:** feature matrices, E11–E12.
- **Testing:** differential, random programs (e.g. Csmith).
- **Accept:** no mismatch within declared subsets.
- **Resources:** 2.
- **Risk:** semantic sprawl. **Exit:** subsets published.

## P5. Processor independence (months 18–30)
- **Goals:** ISA-neutral core / adapters.
- **Tasks:** RV64, AArch64, x86-64 subset, litmus tests.
- **Depends on:** P3.
- **Tools:** Sail, QEMU.
- **Deliverables:** adapter SDK, E10, E13.
- **Testing:** conformance kit.
- **Accept:** second ISA added without core change.
- **Resources:** 1–2.
- **Risk:** x86 size. **Exit:** two ISAs validated.

## P6. Circuit reconstruction (months 18–36)
- **Goals:** test H3 / netlist lifter.
- **Tasks:** E6–E9; register and operator recovery.
- **Depends on:** P3.
- **Tools:** Yosys, HAL, SymbiYosys.
- **Deliverables:** blind benchmark, paper.
- **Testing:** held-out designs and synthesis settings.
- **Accept:** H3 evaluated.
- **Resources:** 2 incl. digital design.
- **Risk:** optimisation destroys structure. **Exit:** simple CPU analysed.

## P7. Equivalence and semantics (months 24–40)
- **Goals:** sound comparison / layered checker.
- **Tasks:** e-graphs, invariant search, specification library.
- **Depends on:** P4 or P5.
- **Tools:** egg, SMT, Alive2.
- **Deliverables:** engine, paper.
- **Testing:** mutant suite.
- **Accept:** zero false proofs; unknown rate reported.
- **Resources:** 2.
- **Risk:** loops. **Exit:** benchmark published.

## P8. Physical observation (months 30–48)
- **Goals:** test H6 / acquisition pipeline.
- **Tasks:** FPGA with ground truth, then microcontroller power traces.
- **Depends on:** P6; lab.
- **Tools:** oscilloscope, logic analyzer, side-channel board.
- **Deliverables:** dataset.
- **Testing:** second-board validation.
- **Accept:** H6 answered, positive or negative.
- **Resources:** 1–2 incl. electronics.
- **Risk:** noise. **Exit:** limits documented.

## P9. Discovery and ML (months 30–48)
- **Goals:** test H4, H5 / planner and rankers.
- **Tasks:** automata learning, synthesis, GNN ranking; E14.
- **Depends on:** P6, P7.
- **Tools:** PyTorch.
- **Deliverables:** models with cards.
- **Testing:** ablations and baselines.
- **Accept:** hypotheses evaluated; verdicts unchanged by ML.
- **Resources:** 2.
- **Risk:** leakage. **Exit:** keep only methods that beat baselines.

## P10. Translation and native execution (months 36–54)
- **Goals:** validated translation / code generator.
- **Tasks:** LLVM back end, shims, validation.
- **Depends on:** P7.
- **Tools:** LLVM, Alive2.
- **Deliverables:** translator for subsets.
- **Testing:** differential and bounded.
- **Accept:** every output labelled with its grade.
- **Resources:** 2.
- **Risk:** concurrency. **Exit:** RV64 ↔ AArch64 demonstration.

## P11. Integration (months 48–60)
- **Goals:** one system / stable APIs.
- **Tasks:** unify database, UI, provenance.
- **Depends on:** P8–P10.
- **Tools:** all above.
- **Deliverables:** release 1.0.
- **Testing:** end-to-end suite.
- **Accept:** one case study crosses all supported levels.
- **Resources:** 4–6.
- **Risk:** integration debt. **Exit:** external user completes a tutorial.

## P12. Validation and expansion (months 60–72)
- **Goals:** independent evidence / optimisation.
- **Tasks:** external replication, profiling, new targets.
- **Depends on:** P11.
- **Tools:** benchmark harness.
- **Deliverables:** evaluation paper.
- **Testing:** third-party reproduction.
- **Accept:** headline results reproduced outside the team.
- **Resources:** 3–6.
- **Risk:** funding. **Exit:** decide next programme.
