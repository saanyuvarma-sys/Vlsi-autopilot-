# ⚙️ VLSI AutoPilot — 4-bit ALU Automation Flow ✨🌸

![Verilog](https://img.shields.io/badge/Verilog-F472B6?style=for-the-badge&logo=systemverilog&logoColor=white)
![Python](https://img.shields.io/badge/Python-C084FC?style=for-the-badge&logo=python&logoColor=white)
![Yosys](https://img.shields.io/badge/Yosys-FB7185?style=for-the-badge)

> *"1,024 out of 1,024 ALU combinations PASSED & netlist synthesized cleanly—pure serotonin!"* 💖⚡✨

<p align="center">
  <img src="https://api.memegen.link/images/buzz/1024_ALU_test_vectors/All_passed_on_VLSI_AutoPilot.png" width="260" alt="VLSI AutoPilot 4-bit ALU meme" />
</p>

---

## 🌸 About This Project

**VLSI AutoPilot (4-bit ALU Flow)** is a complete EDA automation pipeline using **Icarus Verilog (`iverilog` / `vvp`)**, **Yosys**, and **Python**. It verifies all **1,024 input/operation combinations** of a 4-bit ALU, synthesizes the design into `alu4_netlist.v`, and saves logs, JSON metrics, and a project report.

## 📁 Files Inside

- `alu4_tb.v` — 4-bit ALU testbench (1,024 combinations)
- `alu4_netlist.v` — Synthesized gate-level Verilog netlist
- `run_flow.sh` — End-to-end simulation & Yosys synthesis script
- `synthesis_agent.py` — Python automation helper
- `config.json` & `results.json` — Flow config and metrics
- `simulation.log` & `yosys_synthesis.log` — Run logs
- `VLSI_AutoPilot_Project_Report.pdf` — Project report

## ▶️ Run the Flow

```bash
bash run_flow.sh
```