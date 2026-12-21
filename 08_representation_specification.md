# 08. Universal Computational Representation: MOLI-IR (draft 0.1) [MOLI]

## Decision
**One small core, several dialects, explicit bridges.** A single flat IR would either discard physical detail or force it on software. A pure graph lacks execution meaning. MOLI-IR is therefore a typed graph that is also executable.

| Dialect | Holds | Execution |
|---|---|---|
|`phys`|Devices, continuous variables|Delegated to a circuit solver|
|`circ`|Gates, registers, clocks, delays|Event or cycle semantics|
|`arch`|Registers, instructions, traps|ISA model|
|`lang`|Objects, exceptions, runtime effects|Core plus runtime rules|
|`sem`|Specifications, algorithms|Executable or declarative|
|`obs`|Events and traces (data only)|Not executed|
|`bridge`|α, P, I, evidence|Checked, not executed|

## Data model
- **Module**: symbols, resources, functions or processes.
- **Resource**: named state (register, memory space, net, device).
- **Region → Block → Operation**: SSA values with block arguments.
- **Edges**: data, control, effect order, timing. Effects use explicit tokens.
- **Every node**: stable ID, provenance, confidence, source map.
- **Types**: `bv<N>`, `fp<fmt>`, `bool`, `logic4`, `ptr<space>`, `tuple`, `token`, `real<unit>`.

## Grammar (core, EBNF)
```
module   = "module" id "{" { resource | func } "}" ;
resource = "resource" id ":" kind "<" type ">" ;
func     = "func" id "(" [ params ] ")" "->" type
           [ "requires" expr ] "{" block { block } "}" ;
block    = label [ "(" params ")" ] ":" { op } term ;
op       = [ value "=" ] dialect "." name [ operands ]
           [ attrs ] ":" type ;
term     = "br" target | "cbr" value "," target "," target
         | "ret" value | "trap" string ;
```

Example:
```
func @add8(%a: bv<8>, %b: bv<8>) -> bv<8> {
entry:
  %r = core.add %a, %b {overflow = wrap} : bv<8>
  ret %r
}
```

## Core instruction set
| Group | Operations |
|---|---|
|Integer|const, add, sub, mul, udiv, sdiv, urem, srem, and, or, xor, shl, lshr, ashr, cmp, select, zext, sext, trunc, concat, extract|
|Floating point|fadd, fsub, fmul, fdiv, fma, fsqrt, fcmp, convert (rounding mode explicit)|
|Memory|alloc, free, load, store, atomic_rmw, cmpxchg, fence|
|Control|br, cbr, call, ret, trap, throw, landing|
|Concurrency|spawn, join, and memory-order attributes|
|Effects|io.read, io.write, clock.read|
|Uncertainty|nondet, poison, ub, assume, assert, opaque|

## Execution semantics
Configuration ⟨threads, frames, memory, resources, env⟩. Each step applies one rule and may emit an observable event.

- Division by zero, overflow and shift range are **explicit attributes or checks**. No silent default.
- `ub` allows any behaviour, so refinement proofs need it excluded by P.
- `opaque` has unknown effects. Claims crossing it cannot exceed grade H, unless a contract is stated and recorded as an assumption.
- Memory model is a module parameter: sequential consistency first, then TSO and weaker models.
- Timing is an annotation in most dialects and semantic in `circ` and `phys`.
- Physical constraints (voltage, frequency, temperature) live in bridge preconditions.

## Moving between levels
- **Lowering:** known transformation, then validate.
- **Lifting:** candidate high-level module, a bridge, then check.
Original modules are never overwritten. Both sides are kept and linked.

## Serialization
- Text `.moli` for people.
- Binary `.molib`: canonical CBOR, SHA-256 content IDs, version header.
- Traces in Parquet, referenced by hash.

## Extension mechanism
A new dialect must provide: type rules, operational semantics, interpreter, lowering or bridge to core, tests, and (for grades above T) a solver encoding.

## Open questions
Continuous-time semantics across the `phys` bridge, weak memory in lifting, and whether MLIR should host the dialects (see 15).
