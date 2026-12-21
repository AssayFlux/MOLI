# 10. Language Independence Specification

## Three different claims
| Claim | Possible? |
|---|---|
|Identify observable behaviour on given inputs|Yes|
|Infer candidate algorithms|Yes, as graded hypotheses|
|Recover the original source or intent uniquely|No, in general|

## Entry routes
| Language | First route | Main difficulty | Order |
|---|---|---|---|
|C|Clang → LLVM IR|Undefined behaviour; optimisation may exploit it|1|
|Assembly|ISA model lifting|Indirect jumps, self-modifying code|1|
|Rust|MIR or LLVM IR|Unsafe aliasing rules still evolving; MIR unstable|2|
|Python|CPython bytecode|Dynamic dispatch, big integers, version-specific bytecode|3|
|Java|JVM bytecode|JVM memory model, exceptions, class loading|3|
|C++|Clang → LLVM IR|Templates, exceptions, large semantics|4|

LLVM IR already reflects compiler choices. Claims from it are about **that compilation**, not all legal behaviours of the source.

## Why `a + b` is not one operation
| Language | Signed 32-bit overflow |
|---|---|
|C|Undefined behaviour|
|Java|Wraps (two's complement)|
|Rust|Panics with overflow checks on; wraps with them off. `wrapping_add` always wraps|
|Python|No overflow; integers are arbitrary precision|
|RISC-V `add`|Wraps to register width|

So the correct verdict is: *equivalent if −2³¹ ≤ a+b ≤ 2³¹−1*, plus a description of what differs outside that range.

## Runtimes and JIT
Model the runtime as contracts first (allocation, GC invisibility, exceptions). For JIT, record the emitted code with its version and guard conditions, and validate per trace. Deoptimisation paths that were not observed remain unknown.

## Admission rule
A front end is "supported" only for a written feature subset with differential tests. Everything else is rejected, not approximated.
