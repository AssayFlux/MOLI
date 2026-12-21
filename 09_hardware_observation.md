# 09. Hardware Observation Specification

## Four very different kinds of access
| Kind | What you see | What you do not see |
|---|---|---|
|Transistor simulation|Every node **of the model**|Effects the model omits|
|RTL or gate simulation|All signals each cycle or event|Analog behaviour|
|Architectural tracing|Registers, memory, instructions|Pipeline and gates, mostly|
|Physical measurement|Pins, rails, emissions, debug ports|Nearly all internal nodes|

Commercial processors do not expose transistor state to users.

## Platform plan
| Platform | Route | Order |
|---|---|---|
|SPICE circuits|ngspice with an open PDK|1|
|Digital IC designs|Verilator, Yosys netlists|1|
|RISC-V|Spike, QEMU, Sail model, open cores|1|
|FPGA|Own designs with debug logic|2|
|Microcontrollers|Debug port, logic analyzer, power|2|
|ARM64|QEMU, debug interfaces|3|
|x86-64|QEMU, instrumentation; subset only|4|
|Custom processors|Via adapter descriptor|Ongoing|

## Adapter descriptor
```yaml
name: rv32i-sim
state:
  - {id: x1..x31, width: 32, visibility: direct}
  - {id: pipeline, visibility: hidden}
control: [reset, step_instruction, load_image]
timing: {model: none}
isa_model: sail-riscv
determinism: true
```

## Learning an unknown device
1. **Safety first:** electrical limits, current limiting, permission to test.
2. **Declare assumptions:** clock, reset exists, maximum state bits.
3. Identify interfaces and input constraints.
4. Separate combinational from state-holding behaviour.
5. Generate candidate models (automata learning, synthesis).
6. Choose the input on which candidates disagree most.
7. Run, discard inconsistent candidates, repeat.
8. Report remaining models and untested regions.

For unknown **processors**: start from a reference instruction subset and synthesize semantics for further instructions, following the stratified synthesis idea.

**Limits:** exhaustive search grows exponentially. A rare trigger (one specific 64-bit value) will almost never be found by black-box testing.

## Physical measurement requirements
Record instrument, bandwidth, sample rate, probe, supply voltage, temperature, board serial and calibration date. Keep raw data. Validate any trained model on a second physical board.
