# 17. Repository Architecture

```text
moli/
├── specs/          normative definitions, versioned
│   ├── math/
│   ├── ir/
│   ├── bridges/
│   └── adapters/
├── proofs/         mechanised meta-theory
├── core/           IR, interpreter, evidence ledger
├── verify/         equivalence, solver interface
├── frontends/      c, rust, python, jvm, asm, netlist, spice
├── adapters/       target plugins and conformance kit
├── backends/       translation and native execution
├── discovery/      synthesis, learning, models
├── hardware/       RTL, SPICE decks, board files
├── experiments/    one folder per experiment with manifest
├── benchmarks/     tasks, mutants, held-out splits
├── datasets/       manifests and hashes only
├── tests/          unit, differential, golden, end-to-end
├── docs/           guides, tutorials, decisions (ADRs)
├── papers/         references.bib, notes, drafts
├── tools/          scripts, containers
└── .github/        CI workflows
```

**Separation:** `specs/` never depends on code. Code cites a spec version. A change to meaning changes the spec first.

## Policies
- **Modules:** `core` depends on no front end or adapter.
- **API specifications:** adapter protocol and claim schema in `specs/adapters/`, versioned.
- **Versioning:** semantic versioning for software; separate version for IR and claim formats; migrations required.
- **Releases:** tagged, reproducible, about quarterly after month 9, with evaluation report.
- **Contribution:** review required; semantics changes need a written proposal and tests; sign-off (DCO).
- **Coding:** formatters and linters enforced; no unsafe Rust without a justification.
- **CI:** per commit, build and unit tests; nightly, fuzzing and differential tests; weekly, full benchmarks.
- **Data:** large files in object storage or a research archive.
- **Licence (proposal):** Apache-2.0 for code, CC BY 4.0 for documents; decide before publishing. Keep GPL tools as separate processes and check the obligations.
- **Held-out sets:** stored separately so developers cannot tune on them.
