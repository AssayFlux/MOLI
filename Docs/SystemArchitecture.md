# 07. System Architecture

## Overview
```mermaid
flowchart TB
  T[Targets: sim, emulator, FPGA, board, program] --> A[Hardware and Language Adapters]
  A --> O[Universal Observation Interface]
  O --> DB[(Observation and Knowledge DB)]
  DB --> R[State Reconstruction]
  R --> IR[MOLI-IR Engine]
  IR <--> S[Semantic / Equivalence]
  S <--> V[Verification]
  D[Discovery / ML] -->|candidates only| V
  D -->|next experiment| O
  IR --> X[Translation / Virtual / Native execution]
  V --> DB
```

## Data flow
```mermaid
flowchart LR
  Raw[Raw trace + metadata] --> Ev[Typed events] --> St[States] --> H[Candidate behaviours] --> Chk{Checker}
  Chk -->|pass| Cl[Graded claim]
  Chk -->|fail| Cx[Counterexample] --> H
```

**Trust rule [MOLI]:** ML components can propose, but only checkers can raise an evidence grade to P or B.

## Common interfaces
- `Adapter`: describe(), capabilities(), reset(), stimulate(), run(n), observe(probes)
- `Artifact`: content hash, type, parents, tool versions
- `Claim`: subject, relation, assumptions, grade, evidence refs

## Subsystems

### 7.1 Universal Observation Interface
- **Purpose:** one schema for all observations.
- **Internals:** schema registry, clock alignment, unit handling.
- **In → Out:** adapter streams → typed event log.
- **Data/algorithms:** (time, probe, value, uncertainty); interval timestamps; stream merging.
- **Depends on:** versioned event schemas and the artifact-storage interface; persistence is provided by 7.19.
- **Challenges:** different time bases.
- **Test/accept:** round-trip is lossless; misaligned clocks are flagged, never silently merged.

### 7.2 Physical Observation Engine
- **Purpose:** acquire analog measurements.
- **Internals:** instrument drivers, calibration, denoising with raw data retained.
- **In → Out:** probe plan → waveforms with metadata.
- **Algorithms:** averaging, triggering, alignment.
- **Depends on:** 7.1, lab equipment.
- **Challenges:** noise, probe loading, drift.
- **Test/accept:** known reference signals measured within instrument specification.

### 7.3 Transistor and Circuit Analysis Engine
- **Purpose:** link waveforms and SPICE netlists to logic.
- **Internals:** ngspice runner, thresholding, timing extraction, cell recognition.
- **In → Out:** netlist or waveforms → logic values, delays, X intervals.
- **Data/algorithms:** device graph; channel-connected component analysis; subgraph matching.
- **Depends on:** PDK models.
- **Challenges:** analog behaviour that is not digital; cost.
- **Test/accept:** INV, NAND, NOR, XOR truth tables correct at all tested corners; violations reported as X.

### 7.4 Hardware Abstraction Layer
- **Purpose:** hide platform differences without hiding limits.
- **Internals:** platform descriptors, capability model.
- **In → Out:** generic requests → platform commands.
- **Data:** state inventory with visibility: direct, derived, inferred, hidden.
- **Depends on:** adapters.
- **Challenges:** lowest-common-denominator design.
- **Test/accept:** a new platform is added without changing the core.

### 7.5 Processor Observation Engine
- **Purpose:** architectural state from simulators and debug ports.
- **Internals:** QEMU/Spike/gem5 plugins, GDB and JTAG clients.
- **In → Out:** program and inputs → register and memory deltas.
- **Algorithms:** checkpoint plus delta encoding.
- **Depends on:** 7.4, ISA model.
- **Challenges:** observer effect, interrupts, multicore ordering.
- **Test/accept:** RV32I traces agree with the Sail-based reference on the architectural test suite.

### 7.6 Execution Trace Collector
- **Purpose:** scalable capture of instructions, calls and system calls.
- **Internals:** instrumentation, filtering, compression.
- **In → Out:** running program → indexed trace.
- **Data:** columnar chunks; basic-block dictionary.
- **Challenges:** volume; nondeterminism.
- **Test/accept:** replay reproduces final state for deterministic cases; dropped events are always reported.

### 7.7 State Reconstruction Engine
- **Purpose:** infer unobserved state.
- **Internals:** constraint builder, propagator, filter for noisy data.
- **In → Out:** partial observations and model → state sets.
- **Algorithms:** SAT/SMT, symbolic execution, Bayesian filtering.
- **Challenges:** ambiguity, path explosion.
- **Test/accept:** true hidden state is inside the returned set in 100% of noiseless tests with a correct model.

### 7.8 MOLI-IR Engine
- **Purpose:** store, validate, interpret and transform representations (see 08).
- **Internals:** parser, type checker, interpreter, bridge store.
- **In → Out:** dialect modules → validated modules and results.
- **Challenges:** keeping semantics and implementation identical.
- **Test/accept:** parse/print round-trip; differential tests against references.

### 7.9 Semantic Interpretation Engine
- **Purpose:** name behaviour ("32-bit modular add", "sorting").
- **Internals:** specification library, matchers, checkers.
- **In → Out:** IR region → ranked, graded hypotheses.
- **Depends on:** 7.11, 7.12.
- **Challenges:** meaning depends on context.
- **Test/accept:** no label above H without a passing check.

### 7.10 Language Analysis Engine
- **Purpose:** bring source and bytecode into MOLI-IR (see 10).
- **Internals:** Clang/LLVM, rustc MIR, CPython and JVM bytecode front ends.
- **In → Out:** code → IR plus source map.
- **Challenges:** undefined behaviour, runtimes, unstable internal formats.
- **Test/accept:** differential tests pass; unsupported features are rejected loudly.

### 7.11 Behavioural Equivalence Engine
- **Purpose:** decide or bound equivalence and refinement.
- **Internals:** normaliser → e-graph → SMT → bounded check → fuzzing.
- **In → Out:** two regions, Π, P → verdict: proven, bounded, unknown or different (with counterexample).
- **Challenges:** loops, memory, floating point.
- **Test/accept:** zero false "proven" on the mutant suite.

### 7.12 Formal Verification Engine
- **Purpose:** discharge proof obligations.
- **Internals:** obligation generator, solver portfolio, certificate checker.
- **In → Out:** bridge or claim → proof, counterexample or unknown.
- **Challenges:** solver timeouts; trusted base.
- **Test/accept:** counterexamples replay in the interpreter; timeouts never count as success.

### 7.13 ML and Discovery Engine
- **Purpose:** propose structures, invariants and experiments (see 11).
- **In → Out:** graphs and traces → candidates with scores.
- **Challenges:** data leakage, distribution shift.
- **Test/accept:** held-out design families; removing ML changes speed, not verdicts.

### 7.14 Cross-Architecture Translation Engine
- **Purpose:** generate target code (see 13).
- **In → Out:** MOLI-IR → LLVM IR or target code plus obligations.
- **Challenges:** memory models, floating point, I/O.
- **Test/accept:** every output is validated or marked unvalidated.

### 7.15 Virtual Execution Engine
- **Purpose:** reference interpreter and replay.
- **Internals:** small-step evaluator, snapshot store, device models.
- **In → Out:** module, inputs, choice oracle → behaviour trace.
- **Test/accept:** deterministic given the same oracle.

### 7.16 Native Execution Engine
- **Purpose:** fast execution of compiled modules.
- **Internals:** LLVM back end, sandbox, runtime shims.
- **Challenges:** matching interpreter semantics.
- **Test/accept:** results match 7.15 on the whole suite.

### 7.17 Hardware Adapter Framework
- **Purpose:** plugins for targets.
- **Internals:** versioned protocol, out-of-process drivers, conformance kit.
- **In → Out:** descriptor and driver → `Adapter`.
- **Test/accept:** conformance kit passes; false capability claims are caught.

### 7.18 Experimental Validation Framework
- **Purpose:** run reproducible experiments.
- **Internals:** manifests, seeds, containers, blind-split manager.
- **In → Out:** manifest → results and report.
- **Test/accept:** a clean machine reproduces simulated results exactly.

### 7.19 Knowledge and Observation Database
- **Purpose:** immutable observations and revisable claims.
- **Internals:** content-addressed files, Parquet traces, SQLite index at first.
- **In → Out:** artifacts → queries and provenance graphs.
- **Algorithms:** dependency invalidation when a tool or model has a bug.
- **Test/accept:** every claim traces to raw data; revoking one input marks all dependants stale.
