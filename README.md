# gamebub-arm

A standalone, synthesizable **ARM7TDMI-S** CPU core, written in
[Chisel](https://github.com/chipsalliance/chisel) and packaged so it can be
re-used in other designs as generated SystemVerilog.

The core was extracted from the [Game Bub](https://www.crowdsupply.com/second-bedroom/game-bub)
FPGA project (`fpga/src/main/scala/gba/cpu`), where it powers the Game Boy
Advance emulation core. This repository contains only the CPU-relevant Chisel
source, a generator that emits Verilog, and the CPU test suite — nothing
GBA- or FPGA-platform-specific.

## What's here

```
src/main/scala/
  gba/cpu/          ARM7TDMI core (top module + Control, Decoder, Alu, Shifter, Multiplier)
  gba/mem/          BusInterface (the memory bus the core exposes)
  lib/log/          No-op Logger stub (keeps the core's API, emits no Verilog printfs)
  lib/util/         EphemeralSimulator (Verilator-backed test harness)
  Generator.scala   Emits readable SystemVerilog, one file per module
src/test/scala/     ARM7TDMISpec — behavioral tests for the core
src/test/resources/ cpu_tests/*.s — reference ARM/Thumb assembly programs
```

## Requirements

- JDK 8+ and [sbt](https://www.scala-sbt.org/download.html) — to compile and
  generate Verilog.
- [Verilator](https://www.veripool.org/verilator/) — additionally required to
  run the test suite.

A *consumer* of the generated `ARM7TDMI.sv` needs none of the above — only the
(re)generation step does.

## Generate Verilog

```sh
sbt "runMain Generator --target-dir generated"
```

This produces one `.sv` file per module in `generated/` — `ARM7TDMI.sv` (the top
module) plus `Control.sv`, `Decoder.sv`, `Alu.sv`, `Shifter.sv`, and
`Multiplier.sv` — along with a `filelist.f` manifest listing them in dependency
order. Point your synthesis/simulation tool at `filelist.f` (e.g.
`verilator -f generated/filelist.f`) to pick up all the sources.

The output is tuned for readability: no register-randomization macro preamble
(`--disable-all-randomization`), no per-line `// src/...scala` source-location
comments (`--strip-debug-info`), and source signal names are preserved where
possible (`--preserve-values=named`). The no-op logger means it also contains no
`$fwrite`/printf debug blocks.

## Run the tests

```sh
sbt test
```

> **Verilator compatibility note.** The test harness (`EphemeralSimulator`) uses
> Chisel 6.5.0's `svsim` backend, which speaks a fixed handshake protocol to the
> Verilator-built simulation binary. Very recent Verilator releases (e.g. 5.048)
> break that handshake and the tests abort with
> `java.lang.Exception: Unexpected message: Ready` at the first `clock.step()`.
> This is a toolchain version mismatch, **not** a CPU bug — the upstream Game Bub
> repo exhibits the exact same failure with the same Verilator. To run the suite,
> use a Verilator version compatible with Chisel 6.5.0 / `svsim` (an earlier 5.0x
> release), or bump Chisel to a version whose `svsim` supports newer Verilator.
> Verilog generation does not use `svsim` and is unaffected.

## The CPU interface

The core exposes the ARM7TDMI's native memory bus (see
`src/main/scala/gba/mem/BusInterface.scala`), excluding `CLK`/`nRESET`
(handled by Chisel's implicit clock/reset):

| Signal | Dir | Description |
| --- | --- | --- |
| `CLKEN` | in | Wait-state control — drive low to stall the CPU for a cycle |
| `ADDR[31:0]` | out | Address bus |
| `WRITE` | out | High for write, low for read |
| `SIZE` | out | Access width: Byte / Halfword / Word |
| `PROT` | out | Privileged/user and code/data flags |
| `LOCK` | out | Locked (atomic) transaction |
| `MREQ` | out | Memory access requested |
| `SEQ` | out | Access is sequential |
| `WDATA[31:0]` | out | Write data |
| `RDATA[31:0]` | in | Read data |
| `ABORT` | in | Bus abort / memory fault |

Additional top-level ports: `enable` (global enable), `IRQ` and `FIQ`
(active-high interrupt requests), and a `debug` output exposing the 16 visible
registers and the CPSR.

To use the core, attach a memory controller that speaks this protocol.

## Save / restore (state snapshots)

The core can snapshot and restore its **complete machine state** — all
architectural registers (banked R0–R15, CPSR, the SPSR banks) *and* the
microarchitectural state (prefetch pipeline, control FSM, multiplier, shifter,
and memory latches) — over a simple indexed 32-bit port, so execution can be
frozen and resumed bit-exactly.

| Signal | Dir | Description |
| --- | --- | --- |
| `saveReq` | in | Request a halt at the next safe point |
| `safe` | out | High (held) once frozen at a safe point |
| `state.address[5:0]` | in | Selects one of the 56 state words |
| `state.readData[31:0]` | out | The addressed word (combinational) |
| `state.writeData[31:0]` | in | Word to write |
| `state.writeEnable` | in | Write `writeData` into the addressed word |

Protocol:

1. **Halt** — assert `saveReq`. The core runs to the next instruction boundary
   (where no multi-cycle access is in flight), freezes itself, and asserts `safe`.
2. **Save** — while `safe` is high, read all 56 words by driving `state.address`
   and sampling `state.readData`.
3. **Restore** — while `safe` is high, write each word with `state.address` +
   `state.writeData` + `state.writeEnable` (one clock per word).
4. **Resume** — deassert `saveReq`; the core continues from the (restored) state.

The host is responsible for snapshotting external memory alongside the CPU: the
core freezes at a fresh instruction prefetch, which must re-present identically on
resume.

## License

GPL-3.0-only. This core is a derivative of the Game Bub FPGA source, which is
licensed under GPLv3, and therefore inherits that license. See `LICENSE`.

Original project: Game Bub by Eli Lipsitz — <https://eli.lipsitz.net/posts/introducing-gamebub/>
