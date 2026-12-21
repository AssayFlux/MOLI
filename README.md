# MOLI
**Multilevel Observational Language Intelligence**

An intelligent framework for universal computational observation, reconstruction, interpretation, and translation of arbitrary codes.

MOLI investigates how computational behaviour can be observed and related across abstraction levels—from physical circuits and digital logic to processor architectures, executable programs, and higher-level semantics. Its central research mechanism is a set of explicit, assumption-aware bridges between level-specific models, supported by traceable evidence and machine-checkable verification.

> **Project status — research and planning (v0.1).** MOLI is currently a research proposal and technical plan. No implementation or experimental result is claimed by this repository yet. Roadmap dates, performance figures, and success thresholds are targets unless explicitly reported as measured results.

## Research principles

- **Observe before inferring.** Preserve raw observations, metadata, calibration, and provenance.
- **Model each level appropriately.** Physical, circuit, architectural, language, and semantic layers need distinct models.
- **Connect levels with explicit bridges.** State assumptions, preconditions, invariants, abstraction mappings, and limitations.
- **Separate hypotheses from verified facts.** Statistical and AI methods may propose explanations; independent checkers determine the evidence grade.
- **Report uncertainty honestly.** Distinguish proof, bounded proof, testing, statistical confidence, hypothesis, and refutation.
- **Respect fundamental limits.** Observationally indistinguishable systems cannot always be uniquely reconstructed; arbitrary source recovery and universal semantic equivalence are not promised.

## Start here

1. [Project overview](Docs/ProjectOverview.md) — documentation map, conventions, and reading paths.
2. [Executive masterplan](Docs/ExecutiveMasterplan.md) — research vision, scope, limitations, and the smallest meaningful prototype.
3. [Research proposal](Docs/ResearchProposal.md) — research questions and intended contributions.
4. [Mathematical foundation](Docs/MathematicalFoundation.md) — state models, observations, bridges, equivalence, and evidence grades.
5. [System architecture](Docs/SystemArchitecture.md) — subsystem design and data flow.
6. [MOLI-IR specification](Docs/RepresentationSpecification.md) — proposed multi-dialect computational representation.
7. [Experimental programme](Docs/ExperimentalProgramme.md) — staged experiments and validation criteria.
8. [Implementation roadmap](Docs/ImplementationRoadmap.md) — phased engineering plan.

## Documentation

All research and planning documents are in [Docs/](Docs/).

| Topic | Document |
|---|---|
| Executive plan | [ExecutiveMasterplan](Docs/ExecutiveMasterplan.md) |
| Research proposal | [ResearchProposal](Docs/ResearchProposal.md) |
| Problem and motivation | [ProblemAndMotivation](Docs/ProblemAndMotivation.md) |
| Questions and hypotheses | [QuestionsAndHypotheses](Docs/QuestionsAndHypotheses.md) |
| Literature review | [LiteratureReview](Docs/LiteratureReview.md) |
| Mathematical foundation | [MathematicalFoundation](Docs/MathematicalFoundation.md) |
| System architecture | [SystemArchitecture](Docs/SystemArchitecture.md) |
| Representation / MOLI-IR | [RepresentationSpecification](Docs/RepresentationSpecification.md) |
| Hardware observation | [HardwareObservation](Docs/HardwareObservation.md) |
| Language independence | [LanguageIndependence](Docs/LanguageIndependence.md) |
| Intelligence and learning | [IntelligenceArchitecture](Docs/IntelligenceArchitecture.md) |
| Semantic interpretation | [SemanticInterpretation](Docs/SemanticInterpretation.md) |
| Translation and execution | [TranslationAndExecution](Docs/TranslationAndExecution.md) |
| Experimental programme | [ExperimentalProgramme](Docs/ExperimentalProgramme.md) |
| Technology selection | [TechnologySelection](Docs/TechnologySelection.md) |
| Implementation roadmap | [ImplementationRoadmap](Docs/ImplementationRoadmap.md) |
| Repository architecture | [RepositoryArchitecture](Docs/RepositoryArchitecture.md) |
| Testing and benchmarking | [TestingAndBenchmarking](Docs/TestingAndBenchmarking.md) |
| Risk and feasibility | [RiskAndFeasibility](Docs/RiskAndFeasibility.md) |
| Resources and planning | [ResourcesAndPlanning](Docs/ResourcesAndPlanning.md) |
| First 90 days | [First90Days](Docs/First90Days.md) |
| Long-term research and publications | [LongTermAndPublications](Docs/LongTermAndPublications.md) |
| References | [References](Docs/References.md) |

## Proposed first research milestone: MOLI-0

The initial vertical slice is the **Adder Ladder**: follow a small addition operation across selected levels, connect those representations with explicit bridges, verify the relationships, and reject deliberately faulty variants. The intended progression includes circuit simulation, gate-level representation, an instruction-level trace, and selected programming-language implementations. Language-specific differences—such as integer overflow—must be represented rather than hidden.

## Scope and limitations

MOLI aims for an extensible framework that can support many computational domains through adapters and declared models. This is not a claim that every internal state is observable, every black box is identifiable, every program's meaning is decidable, or every source program can be recovered uniquely. Results must always be scoped to the available observations, model class, assumptions, environment, and tested features.

Only study hardware, software, and systems that you own or are authorised to examine. Physical measurement and hardware experiments must follow electrical, laboratory, and legal safety requirements.

## Contributing and research integrity

At this stage, the repository contains research documentation rather than a working codebase. Contributions should preserve the distinction between established results and MOLI proposals. New claims should include assumptions, reproducible methods, evidence, counterexamples where applicable, and references. Do not describe targets as achieved results.

## Repository

- **Project:** AssayFlux / MOLI
- **Primary branch:** main
- **Documentation version:** v0.1
- **Current implementation status:** not yet implemented

See [ProjectOverview](Docs/ProjectOverview.md) for the full reading guide and [References](Docs/References.md) for the current bibliography.