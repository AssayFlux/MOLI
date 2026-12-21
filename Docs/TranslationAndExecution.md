# 13. Translation and Execution Specification

## A. Interpretation
The reference meaning of MOLI-IR. Deterministic given a choice oracle for `nondet`, scheduling and I/O. Favours clarity over speed.

## B. Translation
| Kind | Plan |
|---|---|
|IR to IR|Rewrite plus per-run validation|
|Cross-architecture|MOLI-IR → LLVM IR → target back end|
|Binary to another ISA|Lift with ISA model, restricted subset|
|Source to source|Late; readable code is a separate goal from correct code|

**Contract:** Beh_Π(Target) ⊆ Beh_Π(Source), under P and Env.

## C. Execution
Virtual (interpreter or emulator) or native (compiled, sandboxed), with shims for allocation, system calls and devices.

## Compatibility obligations
| Topic | Requirement |
|---|---|
|Runtime|List every runtime service needed; refuse if missing|
|Memory model|Moving from x86 (TSO) to Arm or RISC-V needs fences or a proof they are unnecessary|
|Numerics|Specify rounding, NaN payloads, contraction into fused multiply-add|
|Concurrency|Bounded model checking; grade stays B or lower|
|External effects|Compare ordered event traces; record and replay the environment|
|Timing|Not preserved unless stated and measured|

## Verification levels
1. Differential testing (T).
2. Bounded translation validation (B), for example Alive2 for LLVM IR passes.
3. Proof for small fragments (P).

Alive2 checks LLVM IR transformations. It does **not** validate lifting or machine code generation, which need separate checks.
