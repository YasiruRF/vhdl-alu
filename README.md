# 4-Bit Arithmetic Logic Unit (ALU) — VHDL & Quartus

> **Academic Integrity Notice:** This is university coursework (CMPE2001 Laboratory Design Assignment, 2025 S1). Do not copy or submit any part of it. You may view it and reference it with proper attribution to Yasiru Fernando.

A modular Arithmetic Logic Unit (ALU) designed in **VHDL** and **Intel Quartus Prime** block schematics (`.bdf` / `.bsf`), verified with vector waveform simulations (`.vwf`).

---

## Implemented Operations & Modules

- **Arithmetic**: Addition/subtraction, multiplication (`AmultiplyB.vhd`), arithmetic right shift (`ArithmaticRightShift.vhd`).
- **Logic & Bitwise**: `AND`, `OR`, `XOR`, `XNOR` (`AndOrXorXnor.bdf`), bitwise `NOT` (`BitwiseNot.vhd` / `.bdf`), and comparator (`Compare.bdf`).
- **Top-Level Integration & Simulation**: `Assigment.qpf` / `.qsf` Quartus project with test waveforms (`ALUTestMainWaveform.vwf`, `AmultiplyB.vwf`, `AndOrXorXnor.vwf`, `ArithmaticRightShift.vwf`).

---

## Tech Stack

- **HDL**: VHDL
- **EDA Tool**: Intel Quartus Prime (Schematic `.bdf` + VHDL `.vhd` + Vector Waveform `.vwf`)

---

## How to Run

1. Open `Assigment.qpf` in **Intel Quartus Prime**.
2. Compile the project (`Processing -> Start Compilation`).
3. Open any `.vwf` file (e.g. `ALUTestMainWaveform.vwf`) in the Simulation Waveform Editor and run a functional simulation.

---

## What I Built & Learned

- Combined structural schematic capture (`.bdf`) with behavioral VHDL modules into a unified ALU datapath.
- Verified arithmetic, logic, shift, and comparison edge cases using Quartus vector waveform simulations.

---

## License

All Rights Reserved — see [LICENSE](LICENSE).
