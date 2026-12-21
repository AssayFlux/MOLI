# 19. Risk and Feasibility Report

## Fundamental limits
| Limit | Consequence |
|---|---|
|Rice's theorem, halting|No complete general equivalence or meaning decider|
|Non-injective observation|Ambiguity cannot be computed away|
|Unbounded or huge state|Testing cannot exclude hidden behaviour|
|Measurement noise and bandwidth|Internal signals may be unrecoverable|
|Lost design information|Original names and intent are not recoverable|

## Project risks
| Risk | Likelihood | Impact | Response |
|---|---|---|---|
|Scope too large|High|High|Vertical slice; phase gates|
|Manual bridges do not scale|High|High|Measure annotation effort from day one|
|Solver blow-up|High|Medium|Decomposition, bounds, honest "unknown"|
|Wrong models|Medium|High|Differential testing, independent references|
|Limited hardware access|High|Medium|Open designs and boards|
|Not novel|Medium|High|Systematic review; talk to experts early|
|ML overclaims|Medium|High|Checker-only promotion|
|Key person or funding|Medium|High|Publishable increments|
|Translation correctness|High|High|Restricted subsets, per-run validation|

## Security and legal
- Reverse engineering and side-channel work are dual-use. Limit work to owned or authorised targets.
- Law and licence terms vary by country. Get legal advice before studying third-party products.
- Run untrusted binaries and netlists in sandboxes.
- Follow responsible disclosure if a vulnerability is found.

## Reuse or invent
**Reuse:** simulators, compilers, solvers, ISA models.
**Research:** composable evidence, scalable bridge inference, ambiguity reporting.

## Overall judgement
A scoped research system is feasible. A universal observer and interpreter of all computation is not. The largest uncertainty is whether bridges can be inferred with little manual work. **Test that first.**
