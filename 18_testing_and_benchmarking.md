# 18. Testing, Performance and Benchmarking

## Metrics and targets
| Metric | Definition | Initial target |
|---|---|---|
|Observation accuracy|Events matching ground truth|100% simulation; measured for physical|
|State reconstruction|True state inside returned set; also set size|100% noiseless|
|Transition reconstruction|Precision and recall of transitions|≥ 0.95 small designs|
|Semantic interpretation|Precision of labels at each grade; coverage|1.0 precision for P/B|
|Equivalence accuracy|Correct verdicts; unknown rate reported|No wrong P|
|False equivalence rate|Different pairs declared equivalent|0 on mutants|
|Translation correctness|Outputs validated; differential failures|0 failures|
|Hardware coverage|Supported state and instructions / total|Published per adapter|
|Confidence calibration|Expected calibration error|≤ 0.05|
|Runtime overhead|Instrumented / native time|Measure first, then set|
|Memory|Peak use; bytes per traced instruction|Measure first|
|Scalability|Time against gates, bits, trace length|Curves, with timeouts|

## Benchmarks
| Set | Contents |
|---|---|
|Ladder|Small computations with all levels known|
|Mutants|Stuck-at, wrong operator, off-by-one, overflow, ordering|
|Netlists|Own designs plus ISCAS'85/'89 and EPFL circuits|
|Programs|Small kernels, random programs, RISC-V architectural tests|
|Blind|Designs written by someone else|

## Baselines
- Plain SAT/SMT equivalence checking.
- ABC-style combinational checking.
- Ghidra decompilation plus differential testing.
- HAL for netlist recovery.
- Random input selection.
- A language-model-only decompiler, scored by the same checkers.

## Procedure
Fix metrics and splits before running; record hardware, versions, seeds and timeouts; report medians and spread; publish failures.

## Test layers
Unit → property → differential → mutation → fuzzing → end-to-end → blind.
