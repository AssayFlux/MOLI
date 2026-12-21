# 02. Research Proposal

## Title
MOLI: evidence-carrying reconstruction and comparison of computation across abstraction levels.

## Summary
Tools for circuits, binaries, compilers and languages mostly use separate representations and separate notions of correctness. This project studies whether they can be joined by composable bridges that keep assumptions, uncertainty and provenance.

## Aims
1. Define a layered semantics and a composition rule for cross-level bridges.
2. Build a representation that can be executed, serialized and checked.
3. Reconstruct higher-level behaviour from netlists and traces, reporting ambiguity explicitly.
4. Measure how much evidence survives across several levels.
5. Publish an open benchmark with known ground truth.

## Proposed original contributions [MOLI, novelty to be confirmed]
- **C1. Evidence-carrying bridges:** abstraction relations that compose while tracking preconditions and evidence grade.
- **C2. Ambiguity as output:** reconstruction returns a set of consistent explanations plus the experiment that best separates them.
- **C3. A vertical benchmark:** the same behaviours from transistor simulation to source, with labelled faults.
- **C4. Negative results:** where information loss makes a claim impossible.

## Method
Simulation first, because ground truth is known. Then FPGA and microcontroller experiments. Reconstruction is always scored **blind**: the reconstructor never sees the design names or source.

## Success at three years
- Bridges across at least four levels for a benchmark of 50 or more small computations.
- Zero known false "proven equivalent" verdicts on the seeded-fault suite.
- At least one peer-reviewed publication and a public reproducible artifact.

## What would disprove the approach
- Bridges need so much hand-written annotation that they amount to redoing the design.
- Composed preconditions become too restrictive to be useful.
- Solver cost grows too fast beyond trivial circuits, even with decomposition.

## Ethics
Study only owned, open or licensed targets. No circumvention of access controls. Physical measurement work stays on test devices and test secrets.
