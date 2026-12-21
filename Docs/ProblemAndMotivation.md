# 03. Problem Statement and Motivation

## Problem
The same computation exists as voltages, gate values, register updates, instructions and source expressions. Each view has its own tools. Moving between them loses information, and the loss is rarely recorded.

**Problem statement:** Given partial observations of a computation at one or more levels, determine which higher-level behaviours are consistent with them, how strongly each is supported, and whether two such behaviours are equivalent for a stated purpose.

## Where information is lost
| Step | Typically lost |
|---|---|
|Source → IR|Names, types, abstractions|
|IR → machine code|Loop shape, variables, dead code|
|RTL → gates|Module boundaries, state encodings|
|Gates → silicon|Logical names; timing becomes physical|
|Silicon → measurements|Most internal nodes, noise added|

Going downward is a design activity. Going upward is **inference**, and often has many answers.

## Motivation
- Checking ports between architectures.
- Understanding legacy or undocumented devices you are entitled to study.
- Hardware assurance, such as detecting unexpected logic.
- Teaching how computation crosses levels.
- A testbed for judging whether analysis methods produce real understanding. Jonas and Kording (2017) showed that popular neuroscience methods applied to a 6502 microprocessor found structure but did not meaningfully describe its processing hierarchy. MOLI should be scored against ground truth for the same reason.
