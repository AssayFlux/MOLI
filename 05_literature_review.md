# 05. Literature Review

This is a scoping review, not a systematic one. Full entries and verification status are in `23_references.md`.

## Semantics and verified translation [EXISTING]
- **Abstract interpretation** (Cousot & Cousot, 1977) gives sound approximation between concrete and abstract behaviour.
- **Bisimulation** (Park, 1981; Milner, 1989) compares transition systems by behaviour.
- **CompCert** (Leroy, 2009) proves semantic preservation for a large C subset compiled to assembly.
- **Translation validation** (Pnueli et al., 1998; Necula, 2000) checks each translation instead of the translator.
- **Alive2** (Lopes et al., 2021) does bounded translation validation for LLVM IR. Its bounds mean some bugs can be missed.

## ISA semantics [EXISTING]
- **Sail** (Armstrong et al., 2019) provides executable and prover-ready models for Armv8-A, RISC-V and others.
- **Stratified synthesis** (Heule et al., 2016) learned formal semantics for many x86-64 instruction variants by building on a known base set. This is a strong precedent for MOLI's discovery goal.

## Representations [EXISTING]
- **LLVM** (Lattner & Adve, 2004) and **MLIR** (Lattner et al., 2021) show reusable and multi-level IR design.
- **Program dependence graphs** (Ferrante et al., 1987) and **SSA** (Cytron et al., 1991).
- **E-graphs**: egg (Willsey et al., 2021) makes equality saturation fast and extensible.

## Hardware reverse engineering [EXISTING]
- **WordRev** (Li et al., 2013) finds word-level structures in gate netlists.
- **HAL** (Fyrbiak et al.; see also Speith et al.) is an open netlist analysis framework.
- A recent systematization (Karadağ et al., 2026 preprint) surveys 187 publications from silicon to netlist and beyond.

## Learning behaviour [EXISTING]
- Moore (1956) and Angluin (1987) underpin state identification and automata learning. Vaandrager (2017) surveys model learning.
- **LLM4Decompile** (Tan et al., 2024) applies language models to decompilation. Re-executability is measured, but is not a proof of equivalence.
- **Side-channel disassembly** (Eisenbarth et al., 2010) recovered much of the program on an embedded processor from leakage.

## Gap analysis [MOLI, provisional]
Strong tools exist for individual level pairs. I did not find, in this limited review, a framework that composes physical, gate, ISA and language claims with a shared evidence model. **That is not proof of novelty.** A systematic review is a Phase 0 deliverable.

## Reuse or build
- **Reuse:** simulators, SMT solvers, ISA models, compilers, netlist tools.
- **Build:** bridge format, evidence ledger, adapters, ambiguity reporting, vertical benchmark.
