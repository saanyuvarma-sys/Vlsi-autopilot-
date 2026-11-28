# ⚙️ VLSI AutoPilot — 4-bit ALU Automation Flow 🛸

![Last Commit](https://img.shields.io/github/last-commit/saanyuvarma-sys/=for-the-badge&color=0369A1)
![Repo Size](https://img.shields.io/github/repo-size/saanyuvarma-sys/=for-the-badge&color=1E293B)

![Verilog](https://img.shields.io/badge/Verilog-1E293B?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Yosys](https://img.shields.io/badge/Yosys-0F766E?style=for-the-badge)

An end-to-end EDA automation flow for a 4-bit ALU using **Icarus Verilog**, **Yosys**, and **Python**, covering exhaustive functional verification (1,024 input/operation combinations) and RTL synthesis.

## 📌 Overview

The flow compiles the 4-bit ALU testbench (`alu4_tb.v`), runs exhaustive simulation via `iverilog`/`vvp`, verifies all 1,024 test combinations, synthesizes the design into a gate-level netlist (`alu4_netlist.v`) with `yosys`, and outputs structured logs, JSON metrics, and a project report.

## 📁 Repository Structure

- `alu4_tb.v` — Exhaustive 4-bit ALU Verilog testbench
- `alu4_netlist.v` — Synthesized gate-level Verilog netlist
- `run_flow.sh` — Automated simulation and Yosys synthesis script
- `synthesis_agent.py` — Python automation and synthesis helper
- `config.json` & `results.json` — Flow configuration and output metrics
- `simulation.log` & `yosys_synthesis.log` — Simulation and synthesis logs
- `VLSI_AutoPilot_Project_Report.pdf` — Project documentation

## ▶️ Usage

```bash
bash run_flow.sh
```

---

<p align="center">
  <img src="https://media.giphy.com/media/bAQH7WXKqtIBrPs7sR/giphy.gif" width="240" alt="Vlsi-autopilot- preview" />
</p>
