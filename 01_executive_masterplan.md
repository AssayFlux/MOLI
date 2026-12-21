# 01. Executive Research Masterplan

## What MOLI is
A framework that records how a computation behaves at several abstraction levels and links those records with **explicit, machine-checkable claims** of the form:

> "Under assumptions A, what was observed at level L implements this behaviour at level H, with evidence grade E."

## The central idea [MOLI]
There is no single magic representation that "understands" all computation. MOLI is:

1. A family of level-specific transition systems (circuit, processor, language, and so on).
2. **Bridges** between them: abstraction maps with stated preconditions.
3. An **evidence ledger** recording how each claim was established and what would refute it.

## Why it is scientifically possible
- Each level already has usable formal or numerical models: circuit equations, Boolean logic, ISA semantics, language semantics.
- Neighbouring levels can already be connected: logic equivalence checking, verified compilation (CompCert), translation validation (Alive2), executable ISA models (Sail).
- The open problem is composing these across many levels, especially starting from observations instead of from the design.

## What it cannot do
- Decide semantic equivalence or meaning for all programs (Rice, 1953).
- Recover unique internal state when different states produce identical observations.
- Recover original source code or programmer intent uniquely.
- See the transistors inside a commercial processor through software.
- Learn an arbitrary black box without assumptions such as a bound on its state count.

## Objective classification
| Objective | Class | Honest scope |
|---|---|---|
|1 Multi-level observation|EF|Full in simulation; partial on real chips|
|2 State reconstruction|EA / FL|Only up to observational equivalence|
|3 Cross-layer relations|TE / EF|Where a design or model exists|
|4 Universal representation|EF|A multi-dialect family, not one flat IR|
|5 Syntax-independent interpretation|EA / FL|Bounded domains and known specifications|
|6 Cross-language comparison|EF|Relative to declared observables|
|7 Equivalent operations|TE for finite; FL in general|SMT, bounded checks|
|8 Cross-platform translation|EF|Supported subsets only|
|9 Executing representations|EF|If all operations have semantics|
|10 Learning unknown hardware|EA small; CI large|Bounded state, controllable inputs|
|11 Pattern discovery|EA|Produces hypotheses, not facts|
|12 Confidence and verification|EF|Graded evidence, not one percentage|

## Smallest meaningful prototype: MOLI-0, "the Adder Ladder"
Take integer addition and follow it through four levels:

- transistor simulation,
- gate netlist,
- RISC-V instruction trace,
- C, Rust, Java and Python source.

MOLI-0 must connect all four with checkable bridges, **reject** deliberately faulty versions, and correctly report that `a + b` differs between these languages at overflow. It is small, but it exercises the whole thesis. Target: month 9.

## Programme shape
| Stage | Months | Outcome |
|---|---|---|
|Foundation and MOLI-0|0–9|First vertical slice|
|Core representation and execution|9–24|Loops, memory, two ISAs|
|Reconstruction from observations|18–42|Netlists, black boxes, physical boards|
|Integration and translation|36–66|Research-grade system|

These durations assume 4–6 full-time researchers after year one. A solo researcher should aim only at MOLI-0 plus one later research line, over about 3–4 years.

## The first decision
Do not begin with AI or physical probing. Begin with the semantics of one small operation and a checker that can say **no**.
