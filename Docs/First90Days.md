# 21. First 90-Day Action Plan (4 January to 3 April 2027)

Assumes one person at about full time. Part-time, double it.

| Week | Work | Done when |
|---|---|---|
|1|Repository, container, decision log|Builds on a clean machine|
|2|Review protocol; read CompCert, Alive2, Sail|Notes for each|
|3|Read netlist and automata-learning work|Gap table draft|
|4|E1 inverter in ngspice with SKY130|One command makes plots and report|
|5|E2 NAND/NOR, thresholding to 0/1/X|Truth tables auto-checked|
|6|E3 XOR; first mutant|Mutant rejected|
|7|E4–E5 adders in SPICE|4-bit: 512 static vectors pass|
|8|Verilog adder, Yosys netlist, Z3 proof|8-bit proof; mutant counterexample|
|9|Minimal IR and interpreter in Python|`add8` runs|
|10|RV32I trace via Spike; lift `add`|Trace bridge checked|
|11|C, Rust, Java, Python adders|Overflow table produced automatically|
|12|Compose bridges; evidence ledger|One query shows source-to-transistor chain|
|13|Write up; measure manual effort; go/no-go|Report and demo|

Week 8 check: 8-bit inputs with carry give 131,072 combinations, so also compare exhaustively against the SMT result.

## Go/no-go at day 90
**Go** if all are true:

- four levels are linked,
- every seeded fault is rejected,
- each claim lists its assumptions,
- hand-written bridge code is measured and there is a credible way to reduce it.

Otherwise redesign the bridge model before writing more infrastructure.

Note: this is faster than the month 9 target for MOLI-0, which includes hardening and timing analysis. Slippage is likely in weeks 4–7.

## Week 1 checklist
- [ ] Initialize the MOLI implementation workspace in the existing repository; record the toolchain and decision log.
- [ ] Install ngspice, Yosys, Verilator, Z3.
- [ ] Obtain the SKY130 PDK.
- [ ] Write the first decision record: what MOLI-0 will **not** do.
