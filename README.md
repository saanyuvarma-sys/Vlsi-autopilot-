# ⚙️ VLSI AutoPilot — 4-bit ALU Automation Flow

**Automated RTL simulation and Yosys synthesis flow for a 4-bit ALU using Verilog, Icarus Verilog, Yosys, and Python.**

---

## 🚀 Overview

This repository implements an end-to-end EDA automation flow for a 4-bit ALU, running exhaustive simulation (1,024 input/operation combinations) with `iverilog`/`vvp`, synthesizing with `yosys`, and generating structured logs, JSON results, and a project report.

## 📁 Repository Contents

- `alu4_tb.v` — 4-bit ALU Verilog testbench
- `alu4_netlist.v` — Synthesized gate-level Verilog netlist
- `run_flow.sh` — Automated simulation and Yosys synthesis script
- `synthesis_agent.py` — Python automation/synthesis helper
- `config.json` & `results.json` — Flow configuration and output metrics
- `simulation.log` & `yosys_synthesis.log` — Execution logs
- `VLSI_AutoPilot_Project_Report.pdf` — Project documentation

## ▶️ Run the Flow

```bash
bash run_flow.sh
```