# 12. Semantic Interpretation Specification

## What "meaning" means here
| Tier | Example | Checkable? |
|---|---|---|
|Operational|These registers change this way|Yes|
|Functional|Output = (a+b) mod 2⁸|Often|
|Algorithmic|This is binary search|Sometimes|
|Intent|Used to find a user record|No; hypothesis only|

## Pipeline
1. Slice the behaviour relevant to chosen outputs.
2. Normalise (e-graph rewrites).
3. Retrieve candidate specifications.
4. Check: proof, bounded check, or tests.
5. Attach labels with grade, preconditions and alternatives.

## Result format
```yaml
claim: "implements unsigned modular addition"
region: netlist/adder#3
assumptions: [inputs stable, period >= T_min]
grade: P
alternatives: []
intent_hypotheses:
  - {text: "address offset computation", grade: H}
```

## Rules
- Functional labels never imply intent.
- Algorithm claims require the specification (for sorting: ordered **and** a permutation).
- "Unknown" is a valid and counted result.
