# Rahul R (`rahul-6266`)

**B.E. Electronics & Communication Engineering (VLSI Specialization, May 2027)**  
**Sri Venkateshwara College of Engineering, Sriperumbudur**

Aspiring **ASIC Design Verification (DV)**, **RTL Design**, and **SoC Verification Engineer**. Currently enrolled in **Maven Silicon Advanced VLSI Design & Verification** training *(in progress)*, building reproducible, CI-verified Verilog/SystemVerilog projects and Python EDA automation tools.

---

## Career Focus & Technical Interests

- **Primary Career Direction:** Entry-level ASIC Design Verification (DV), RTL Design, and SoC Verification
- **Technical Interests:** Digital design, functional verification (self-checking testbenches, drivers, monitors, golden reference models, scoreboards, assertions, mutation testing), SoC interconnects, CDC fundamentals, DFT & March C- MBIST, memory controllers, and open-source ASIC design flows

---

## Featured VLSI Portfolio ([`advanced-vlsi-portfolio`](https://github.com/rahul-6266/advanced-vlsi-portfolio))

All 10 projects below are lint-checked with **Verilator 5.032 (`--lint-only -Wall`, 0 warnings)** and simulated with **Icarus Verilog (`-g2012 -Wall`)** in GitHub Actions CI:

| Project | Technical Summary | Technologies | Verified CI Evidence |
| :--- | :--- | :--- | :--- |
| [**`axi4-verification-platform`**](https://github.com/rahul-6266/axi4-verification-platform) | AMBA AXI4-Lite slave + scoped AXI4-Full burst extension with driver, monitor, scoreboard, SVA & formal wrapper | Verilog, SystemVerilog, Python | 133 AXI4-Lite txns + AXI4 bursts (`DECERR`/`SLVERR`) + 3/3 mutation kills |
| [**`riscv32i-pipelined-core`**](https://github.com/rahul-6266/riscv32i-pipelined-core) | 5-stage pipelined RV32I processor with forwarding, load-use stalling & branch/jump flushing | Verilog, SystemVerilog | 51 retired instructions verified vs. Golden ISS |
| [**`async-fifo-cdc-verification`**](https://github.com/rahul-6266/async-fifo-cdc-verification) | Dual-clock asynchronous FIFO with Gray-code pointers, 2-FF CDC & reset synchronizers | Verilog, SystemVerilog | 240 cross-domain transfers across 3 clock regimes |
| [**`sram-controller-mbist`**](https://github.com/rahul-6266/sram-controller-mbist) | Parameterized SRAM controller with March C- MBIST engine & fault-injection wrapper | Verilog, SystemVerilog | Fault-free pass + SA0, SA1 & 0→1 TF detection |
| [**`rtl-to-gdsii-asic-flow`**](https://github.com/rahul-6266/rtl-to-gdsii-asic-flow) | Reproducible ASIC flow targeting `alu32` with Yosys synthesis & OpenLane/Sky130 config | Verilog, Yosys, OpenLane, SDC | Verilator 0 warn + RTL sim + Yosys 0.52 (1,580 cells) |
| [**`noc-router-4port`**](https://github.com/rahul-6266/noc-router-4port) | 4-port (N/E/S/W) NoC router with 2 VCs, XY routing & round-robin arbitration | Verilog, SystemVerilog | 120/120 packets routed in 67 cycles |
| [**`multi-channel-dma-controller`**](https://github.com/rahul-6266/multi-channel-dma-controller) | 4-channel programmable DMA with priority arbitration, wait-states & W1C IRQ | Verilog, SystemVerilog | Concurrent priority transfers & error IRQ passed |
| [**`low-power-rtl-design`**](https://github.com/rahul-6266/low-power-rtl-design) | Glitch-free ICG clock-gating abstraction & idle-detection power-state FSM | Verilog, SystemVerilog | Gated/ungated equivalence (29 vs 53 clk edges) |
| [**`systolic-array-accelerator`**](https://github.com/rahul-6266/systolic-array-accelerator) | Parameterized 4×4 output-stationary signed fixed-point MAC systolic array | Verilog, SystemVerilog, Python | 20 Python ref checks + 11 signed 4×4 matmuls |
| [**`ddr3-memory-controller`**](https://github.com/rahul-6266/ddr3-memory-controller) | Scoped DDR3 SDRAM controller model with init FSM, open-row tracking & auto-refresh | Verilog, SystemVerilog | 24 multi-bank R/W + 15 auto-refreshes passed |

---

## Developer & EDA Automation Tools

- [**`repopilot`**](https://github.com/rahul-6266/repopilot) — Cross-platform Python CLI for repository onboarding, OSS readiness, and CI/security hygiene audits (`v0.1.0`, CI 6/6 matrix pass).
- [**`vtestgen`**](https://github.com/rahul-6266/vtestgen) — Python CLI that parses ANSI-style Verilog modules and generates ready-to-simulate testbench skeletons (`v0.1.0`, CI 6/6 matrix pass).
- [**`human-diagram-mcp`**](https://github.com/rahul-6266/human-diagram-mcp) — Zero-dependency MCP AI plugin generating clean Mermaid and Unicode/ASCII block & sequence diagrams (CI 6/6 pass).
- [**`prompt-guard-mcp`**](https://github.com/rahul-6266/prompt-guard-mcp) — Zero-dependency MCP AI plugin for secret redaction and prompt token estimation (CI 6/6 pass).

---

## Earlier Hardware & RTL Projects

- [**`aes128-project`**](https://github.com/rahul-6266/aes128-project) — Synthesizable AES-128 encryption/decryption core (Basys3 target, 8/8 Icarus Verilog testbenches + Python reference model).
- Foundational parameterized Verilog IP cores (all Icarus Verilog CI-verified): [**`verilog-uart`**](https://github.com/rahul-6266/verilog-uart) · [**`verilog-spi-master`**](https://github.com/rahul-6266/verilog-spi-master) · [**`verilog-fifo`**](https://github.com/rahul-6266/verilog-fifo) · [**`verilog-alu-risc`**](https://github.com/rahul-6266/verilog-alu-risc) · [**`verilog-pwm-timer`**](https://github.com/rahul-6266/verilog-pwm-timer)

---

## Technical Skills & EDA Environments

- **Languages:** Verilog HDL, SystemVerilog (testbenches & assertions), Python, HTML
- **EDA & Simulation (CI-Verified):** Icarus Verilog, Verilator (`5.032`), Yosys (`0.52`)
- **EDA & FPGA Tools (Local / Configured):** AMD Vivado (`2025.1`), GTKWave, OpenLane / Sky130 *(config only)*
- **Development:** Git, GitHub, GitHub Actions, VS Code, Linux

---

## Education & Training

- **B.E. in Electronics and Communication Engineering (VLSI Specialization)** — Sri Venkateshwara College of Engineering, Sriperumbudur *(Expected May 2027)*
- **Advanced VLSI Design & Verification Training** — Maven Silicon *(Currently Enrolled — In Progress)*

---

## Contact

- **GitHub:** [github.com/rahul-6266](https://github.com/rahul-6266)
- **LinkedIn:** *(Add your LinkedIn profile URL)*
- **Email:** *(Add your professional email)*
