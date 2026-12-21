# 15. Technology Selection

## Core language
| Option | For | Against |
|---|---|---|
|C|Portable, low-level|Weak safety for complex graph code|
|C++|Native MLIR, LLVM, Verilator|Memory-safety risk, complexity|
|Rust|Safety, strong enums for IR, good tooling|MLIR/LLVM through bindings|
|C/C++ hybrid (your suggestion)|Ecosystem reach|Two sets of hazards, little added value from C|

**Recommendation:** Python for the MOLI-0 spike, then a **Rust core**, with C++ plugins only where an ecosystem requires it. This departs from your C/C++ idea.

**Decision gate (month 9):** build the same small IR slice as an MLIR dialect and in Rust. Choose C++/MLIR if reuse of its passes and tooling clearly outweighs safety and iteration speed.

## Tools by subsystem
| Tool | Role | Verdict|
|---|---|---|
|LLVM|C/C++/Rust ingestion, code generation|Adopt|
|MLIR|Possible dialect host|Evaluate at gate|
|QEMU|Fast multi-ISA execution; not cycle-accurate|Adopt|
|Spike, Sail|RISC-V reference and formal semantics|Adopt|
|gem5|Microarchitecture modelling|Later, if timing matters|
|Ghidra|Binary analysis; P-code|Adopt as an input, not as truth|
|ngspice|Transistor simulation|Adopt; Xyce if scale demands|
|SKY130 PDK|Open device models|Adopt|
|Verilator|Fast two-state RTL simulation|Adopt; use another simulator for X behaviour (e.g. Icarus)|
|SystemVerilog|Designs and assertions|Adopt|
|Yosys, SymbiYosys|Synthesis, netlists, formal|Adopt|
|HAL|Netlist analysis|Evaluate and reuse|
|FPGA tools|Open flow for iCE40/ECP5; vendor tools for others|Adopt|
|Z3, cvc5, Bitwuzla|SMT portfolio|Adopt behind one interface|
|Alive2|LLVM translation validation|Adopt|
|Lean 4 or Rocq|Meta-theory of bridges|Choose one in Phase 1|
|egg|Equality saturation|Adopt|
|PyTorch (with PyTorch Geometric)|ML, GNNs|Adopt later|

## Representation choice
Graph only: good for analysis, no meaning. Executable IR only: poor for traces and physics. **Hybrid** (chosen, see 08).

## Execution choice
Both. The interpreter defines meaning; native execution provides speed and must agree with it.

Check licences of every dependency before release, including GPL components.
