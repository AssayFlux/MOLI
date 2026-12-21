# 11. Intelligence and Learning Architecture

## Principle
**Propose, check, learn.** Statistics guide the search. Checkers decide.

```mermaid
flowchart LR
  D[Data] --> P[Proposers] --> C[Checkers] -->|graded| K[Knowledge DB]
  C -->|counterexamples| P
  K --> N[Next-experiment planner] --> D
```

## Methods, in adoption order
| Method | Use | Priority |
|---|---|---|
|Symbolic reasoning, SMT|Equivalence, invariants|Core|
|Program analysis|Dependencies, slicing|Core|
|Constraint-based synthesis|Candidate semantics|Core|
|Automata learning|Small state machines|Early|
|Bayesian inference|Noisy observations, experiment choice|Early|
|Classical pattern recognition|Trace classification, baseline|Early|
|Graph neural networks|Netlist and dependence-graph ranking|Middle|
|Other deep learning / LLMs|Naming, candidate source|Middle, untrusted|
|Reinforcement learning|Experiment policy|Late, only if simple heuristics fail|

## Capabilities
- **New patterns:** frequent-subgraph mining, then a specification check.
- **Recurring hardware behaviour:** clustering, then confirmation by simulation.
- **Explanations:** ranked candidates, never a single forced answer.
- **Inconsistencies:** contradictory claims open an automatic investigation.
- **Improvement:** only validated or refuted examples enter training data.

## Evaluation rules
Split by design family, compiler and board, not by random sample. Always report a non-ML baseline. Track calibration. Version data and models together.
