# Hey, I'm Varun K B 👋

### ECE Undergraduate | Aspiring RTL Design & Verification Engineer

I'm an Electronics and Communication Engineering student at **Atria Institute of Technology, Bengaluru**, passionate about digital hardware design, RTL development, design verification, FPGA-based acceleration, and ASIC design.

I enjoy designing digital hardware in Verilog and SystemVerilog, building self-checking verification environments, implementing designs on FPGA platforms, and exploring the journey from RTL to physical silicon.

- 🔬 Interested in RTL Design, Design Verification, FPGA and ASIC Design
- 🧪 Building self-checking SystemVerilog testbenches with scoreboards, protocol checkers, functional coverage and CI regressions
- 🧠 Exploring parameterized hardware architectures and CNN acceleration
- 🚀 Developing Tiny Tapeout designs and enhancing a systolic-array accelerator
- 📐 Learning synthesis, Static Timing Analysis (STA), and physical-design fundamentals
- 🎯 Working toward a career in semiconductor engineering

---

## 🛠️ Technical Skills

### 💻 Hardware Description Languages & Programming
- Verilog HDL
- SystemVerilog (design and testbenches)
- RV32I pipeline design (hazards, forwarding, branch handling)
- C
- Python

### 🔌 Digital Design & Computer Architecture
- Combinational and Sequential Logic
- Finite State Machines (FSMs)
- Multiplexers, Encoders, Decoders and Comparators
- Adders, Subtractors and Carry Look-Ahead Adders
- ALUs, Counters, Shift Registers and Flip-Flops
- Setup Time, Hold Time and Metastability
- Clock Domain Crossing: Gray-coded pointers, 2-flop synchronizers, asynchronous FIFOs
- Systolic Arrays and Multiply-Accumulate (MAC) Units
- FP32 multiplier/adder pipelines
- Buffering, Address Generation and Datapath Design
- Protocols: I²C, APB, UART, AXI4-Lite

### 🧪 RTL Simulation & Verification
- Self-checking Testbenches with Reference-Model Scoreboards
- Protocol and Assertion-style Checkers (procedural)
- Directed and Constrained-Random Testing, Seeded Regressions
- Hand-written Functional Coverage (event and cross bins)
- Waveform Analysis (GTKWave), RTL Debugging
- cocotb
- Icarus Verilog
- Riviera-PRO
- GitHub Actions CI for RTL regressions

### ⚙️ FPGA Development
- Xilinx Vivado
- RTL Synthesis and Implementation
- FPGA Design and Bitstream Generation
- FPGA Hardware Testing on PYNQ-Z2 (Zynq-7020)
- Performance Evaluation Using Cycle Counts and Latency Measurements
- Timing, Utilization and Power Reports

### 🏭 ASIC & VLSI Design
- Cadence Virtuoso — Custom IC Design Exploration
- Tiny Tapeout Design Flow (SKY130, LibreLane)
- RTL-to-Silicon Design Concepts
- CMOS Logic and MOSFET Fundamentals
- Static Timing Analysis Fundamentals
- Synthesis, Area, Timing and Power Concepts
- Physical Design Flow Exploration

---

## 🚀 Featured Projects

### 1. 5-Stage Pipelined RV32I Core — Golden-Model Verification

A 5-stage in-order RV32I processor in Verilog (IF, ID, EX, MEM, WB) with a verification environment that checks every retired instruction against an independent Python instruction-set simulator.

**Highlights**
- EX/MEM and MEM/WB data forwarding, WB-to-ID register-file bypass, one-cycle load-use stall, branch/jump flush
- Trace-comparing self-checking testbench, invariant checkers, and 51 hand-written coverage bins
- Python assembler, golden model, and seeded random program generator
- **CI results:** 47 / 47 tests pass (7 directed + 40 random), 51 / 51 coverage bins, 11 / 11 deliberately injected bugs caught

**Limitations:** single-issue, no caches, no CSRs or interrupts, procedural checkers (no SVA/UVM/formal yet); official RISC-V compliance suite not yet run.

🔗 [View Repository](https://github.com/VarunKB06/rv32i-pipelined-core)

---

### 2. FP32 MNIST CNN Accelerator on PYNQ-Z2

An FP32 MNIST convolutional neural network accelerated on a **PYNQ-Z2 (Zynq-7020)** using a **4×4 systolic array (16 PEs)**. Larger matrix products are tiled onto the physical array, which is controlled from the ARM processor over AXI4-Lite, with Python handling preprocessing and orchestration. Academic major project.

**Highlights**
- Custom FP32 multiplier/adder pipelines, PE, 4×4 array, controller FSM, address generator, buffers and performance monitor
- AXI4-Lite wrapper with control, status and performance-counter registers
- **Board validation:** 197/200 MNIST images correct (98.5%); 200/200 predictions match the PyTorch reference
- **Vivado:** timing met at 94.1 MHz (setup WNS +0.179 ns), 10,366 LUTs, 8,184 FFs, 32 DSPs, 0 BRAM
- **RTL verification:** self-checking AXI4-Lite testbench, 17/17 tests passing across seeds 1, 2, 3 in GitHub Actions, with 26/26 event and 30/30 cross coverage bins

**Notes:** physical array is 4×4 only (16×16 operations are tiled); results use a 200-image subset; power is a Vivado estimate, not a measurement.

🔗 [View Repository](https://github.com/VarunKB06/FP32_MNIST_CNN_Accelerator)

---

### 3. APB UART with Asynchronous FIFOs — RTL + Verification

An APB-controlled UART peripheral in Verilog with asynchronous TX/RX FIFOs, configurable framing (baud divisor, parity, 1 or 2 stop bits), loopback, status/error registers and interrupt generation, across separate PCLK and UCLK domains.

**Highlights**
- 8-register APB map, 16-entry async FIFOs, reset synchronizers
- Seven-stage verification flow: T1–T30 directed and pseudo-random tests, plus a procedural APB protocol checker
- Recorded regression results: 45 checks (Stage 1), 88 checker checks (Stage 2), 199 checks with 18/18 selected event bins (Stage 7), all passing
- Icarus Verilog scripts, GTKWave evidence and a GitHub Actions workflow

**Scope:** simulation-based verification only. No FPGA, formal, CDC sign-off or silicon claims.

🔗 [View Repository](https://github.com/VarunKB06/APB_UART_FIFO)

---

### 4. Parameterizable Asynchronous FIFO (CDC) with SystemVerilog Verification

A dual-clock FIFO with Gray-coded pointers and 2-flop synchronizers, verified with an independent reference-queue scoreboard, pointer/protocol checkers, directed and randomized tests, functional coverage and a scripted regression.

**Highlights**
- 41 tests (basic, boundary, clock-ratio/CDC, reset, random) passing for seeds 1, 2, 3 in GitHub Actions
- Functional coverage: 39/39 event bins and 29/29 reachable cross bins (3 unreachable bins excluded and documented)
- Scoreboard never reads DUT pointers; includes flag-correctness and synchronizer-latency checks
- GTKWave captures of pointers, Gray code, memory datapath and full/empty flags

**Limitations:** procedural checkers rather than native SVA, no static CDC or formal analysis, no UVM yet.

🔗 [View Repository](https://github.com/VarunKB06/async-fifo-cdc-verification)

---

### 5. I²C Master–Slave Controller with Self-Checking Verification

A SystemVerilog I²C master and slave (7-bit addressing, ACK/NACK, repeated START, clock stretching, timeout) with a slave register bank, an open-drain bus model with pull-ups, an independent bus monitor, a reference-model scoreboard, a protocol/timing checker and functional coverage.

**Highlights**
- 32 tests passing for seeds 1, 2, 3 in GitHub Actions
- Functional coverage: 25/25 event bins, 14/14 cross bins
- Standard Mode (100 kHz) timing checked: tLOW, tHIGH, START/STOP setup and hold, bus-free time
- Clock stretching, timeout, address NACK and reset-during-transaction tests

**Limitations:** Standard Mode only, single master, 7-bit addressing, no bus-clear recovery.

🔗 [View Repository](https://github.com/VarunKB06/I2C_Master_Slave_Verification)

---

### 6. Resource-Shared 4×4 INT4 Matrix Multiplier — Tiny Tapeout

A Tiny Tapeout / SKY130 design computing `C = A × B` for signed INT4 matrices using four reusable PEs in a registered partial-sum chain, time-multiplexed across output elements. Weight-stationary protocol with a byte-wise result-read interface.

**Highlights**
- Signed INT4 inputs with 10-bit accumulation and output
- Tiny Tapeout command interface (IDLE / LOAD / START / READ)
- Six cocotb tests against a Python reference model, including reset recovery, repeated transactions and seeded random matrices
- Automated LibreLane SKY130 flow through GitHub Actions

**Status:** RTL and cocotb tests complete (team project with [rahular2005](https://github.com/rahular2005)). GDS results for the current matrix RTL are still to be confirmed, and fabrication is pending. This is a resource-shared dot-product datapath, not a full CNN pipeline.

🔗 [View Repository](https://github.com/VarunKB06/cnn-tiny-tapeout)

---

### 7. PwrGov-X: Telemetry-Driven Power Governor — Tiny Tapeout

A digital power-management controller in Verilog-2001: it monitors activity and temperature inputs, classifies workload (low/medium/high), tracks workload trends, and drives an FSM that selects the operating mode with thermal throttling and hysteresis.

**Highlights**
- Eight RTL modules behind a standard Tiny Tapeout wrapper
- 16-cycle activity window, workload classifier and trend predictor
- cocotb integration test and gate-level test
- Reported flow results: GDS generation, Tiny Tapeout precheck, gate-level test and viewer deployment all passed

**Status:** four-member team project ([Shreyas C N](https://github.com/ShreyasCN-19), [Thejas Gowda KR](https://github.com/thejasgowda-05), Varun K B, [Rahul A R](https://github.com/rahular2005)). Shuttle acceptance and fabrication are not confirmed. Educational design: no real voltage or frequency scaling.

🔗 [View Repository](https://github.com/VarunKB06/power_governer_tiny_tapeout)

---

## 📚 Currently Learning

- UVM and native SystemVerilog Assertions (SVA)
- Static CDC and formal checks
- Timing Constraints and Static Timing Analysis
- RTL Synthesis and Hardware Optimization
- ASIC Physical Design Fundamentals
- Area, Power and Performance Trade-offs
- Semiconductor Design Flows

---

## 🎯 Career Interests

I'm working toward opportunities in:

- RTL Design Engineering
- Design Verification Engineering
- FPGA Engineering
- ASIC Design and Physical Design

My goal is to develop strong hardware-design fundamentals and build reliable, well-verified digital systems.

---

## 🤝 Connect With Me

<p align="left">
  <a href="https://github.com/VarunKB06">
    <img src="https://img.shields.io/badge/GitHub-VarunKB06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile" />
  </a>
  <a href="https://www.linkedin.com/in/varun-kb-2741b2328/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect%20with%20me-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Profile" />
  </a>
</p>

---

*Building digital hardware, learning from every design, and turning ideas into silicon.*
