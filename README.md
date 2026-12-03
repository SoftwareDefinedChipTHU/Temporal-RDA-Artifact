# Temporal-RDA-Artifact

Unified toolchain and hardware artifact repository for a control-oriented temporal reconfigurable dataflow architecture (RDA), linking three component repositories via Git submodules:

| Submodule Directory | Linked Repository | Scope and Role |
| --- | --- | --- |
| [`simulator_fpga/`](https://github.com/SoftwareDefinedChipTHU/Ariadne-artifact) | [SoftwareDefinedChipTHU/Ariadne-artifact](https://github.com/SoftwareDefinedChipTHU/Ariadne-artifact) | **Simulator + Vivado/Vitis FPGA Project**: Scala/SBT configuration emitter (`BackendCodeEmitter.scala`), cycle-level temporal CGRA simulator (`wer2.scala`), log parser (`readFile.scala`), Ubuntu/Windows test scripts, and Vivado 2021.1 / Vitis 2021.1 VCU128 FPGA evaluation project (including MicroBlaze ELF and reference ATAX behavioral waveform). |
| [`mapper/`](https://github.com/SoftwareDefinedChipTHU/Multi-backend-Mapper) | [SoftwareDefinedChipTHU/Multi-backend-Mapper](https://github.com/SoftwareDefinedChipTHU/Multi-backend-Mapper) | **Multi-Backend Compiler / Mapper + Benchmarks**: C++17 DFG placement-and-routing mapper supporting both P2P meshes (`--router 0`) and dedicated router arrays (`--router 1`) across **MCTS** (`AriadneMapper/mapperfirst`), **Gurobi ILP** (`--ilp 1`), and **CaDiCaL 3.0.1 SAT** (`SATMapper`), together with the 15 C benchmark sources (`benchmark/`) and 15 lowered whole-program DFG DOT inputs (`benchmark_dot/`). |
| [`chisel_generated_circuit/`](https://github.com/SoftwareDefinedChipTHU/chisel_generated_circuit) | [SoftwareDefinedChipTHU/chisel_generated_circuit](https://github.com/SoftwareDefinedChipTHU/chisel_generated_circuit) | **Synthesizable Verilog Netlists**: Chisel-generated circuit RTL netlists (`RemuArrayCursorV1.v`, `RemuSysCursorV1.v`) for hardware inspection, synthesis, and simulation. |

---

## Repository Structure

```text
Temporal-RDA-Artifact/
├── README.md                              # Umbrella overview and workflow guide (this file)
├── LICENSE                                # Apache License 2.0
├── .gitmodules                            # Submodule definitions (simulator_fpga, mapper, chisel_generated_circuit)
├── simulator_fpga/                        # Submodule -> SoftwareDefinedChipTHU/Ariadne-artifact
│   ├── README.md                          # Detailed simulator and FPGA setup guide
│   ├── simulator/                         # Scala/SBT temporal CGRA simulator & benchmark configs (nested submodule)
│   └── fpga/                              # Vivado/Vitis 2021.1 FPGA project & waveforms (nested submodule)
├── mapper/                                # Submodule -> SoftwareDefinedChipTHU/Multi-backend-Mapper
│   ├── README.md                          # Multi-backend build & run guide (MCTS, ILP, SAT)
│   ├── benchmark/                         # 15 C benchmark sources (7 control-intensive + 8 regular kernels)
│   ├── benchmark_dot/                     # 15 ready-to-map whole-program DFG DOT inputs (matching benchmark/)
│   ├── AriadneMapper/mapperfirst/         # MCTS & Gurobi ILP mapper + Python auditors & regression suite
│   └── SATMapper/                         # CaDiCaL 3.0.1 SAT mapper + exhaustive/CLI tests + prebuilt Cygwin binaries
└── chisel_generated_circuit/              # Submodule -> SoftwareDefinedChipTHU/chisel_generated_circuit
    ├── RemuArrayCursorV1.v                # 6x6 temporal PE array & router interconnect netlist
    └── RemuSysCursorV1.v                  # Top-level SoC & system wrapper netlist
```

---

## End-to-End Workflow

1. **Application Lowering & Mapping (`mapper/`)**:
   - Whole-program C workloads (`mapper/benchmark/`) are lowered to DFG DOT representations (`mapper/benchmark_dot/`, `mapper/AriadneMapper/mapperfirst/dot/`, `mapper/SATMapper/examples/`) and mapped onto the 6x6x16 temporal array (or custom array sizes) using one of three interchangeable back-ends:
     - **MCTS** (fast default search-based mapper: `mapRelease.exe` or `mapBackend.exe --ilp 0`),
     - **ILP** (exact Gurobi solver: `mapBackend.exe --ilp 1`), or
     - **SAT** (exact CaDiCaL 3.0.1 solver: `SATMapper`).
   - Output mapping artifacts (`.map`, `.cluster.map`, `.router.txt`, `.ilp.map`, `.sat.map`) are validated statically for PE capacity, router source-tag capacity, and load/store assignment.
2. **Configuration Emission, Temporal Simulation & FPGA Prototyping (`simulator_fpga/`)**:
   - `simulator_fpga/simulator/` emits device bitstreams/configurations (`BackendCodeEmitter.scala`), runs cycle-accurate temporal CGRA simulation (`wer2.scala`), and verifies numerical execution logs against software reference outputs (`readFile.scala`).
   - `simulator_fpga/fpga/` provides the Vivado/Vitis 2021.1 FPGA test harness (AMD/Xilinx VCU128 + MicroBlaze host controller) and reference behavioral waveforms.
3. **Circuit Synthesis & Hardware Inspection (`chisel_generated_circuit/`)**:
   - `RemuArrayCursorV1.v` and `RemuSysCursorV1.v` provide the Chisel-generated synthesizable Verilog hardware netlists for the PE array and top-level SoC wrapper.

---

## Cloning the Repository

Clone the umbrella repository along with all submodules (including the nested `simulator/` and `fpga/` submodules inside `simulator_fpga/`):

```bash
git clone --recurse-submodules https://github.com/SoftwareDefinedChipTHU/Temporal-RDA-Artifact.git
cd Temporal-RDA-Artifact
```

If you already cloned without `--recurse-submodules`, initialize all submodules afterward:

```bash
git submodule update --init --recursive
```

**Selective checkout (lightweight)**: If you only need the multi-backend mapper and synthesizable Verilog netlists (without downloading the Vivado/Vitis FPGA project archives inside `simulator_fpga/fpga`), initialize selectively:

```bash
git clone https://github.com/SoftwareDefinedChipTHU/Temporal-RDA-Artifact.git
cd Temporal-RDA-Artifact
git submodule update --init mapper chisel_generated_circuit
# Optionally initialize only the Scala/SBT simulator inside simulator_fpga:
git submodule update --init simulator_fpga
git -C simulator_fpga submodule update --init simulator
```

---

## Quick Start per Component

### 1. Multi-Backend Mapper (`mapper/`)

See [`mapper/README.md`](mapper/README.md) (and component guides [`mapper/AriadneMapper/mapperfirst/BUILD_AND_USAGE.md`](mapper/AriadneMapper/mapperfirst/BUILD_AND_USAGE.md) and [`mapper/SATMapper/README.md`](mapper/SATMapper/README.md)) for full instructions.

Ready-to-map DFG DOT inputs for all 15 evaluation benchmarks (7 control-intensive + 8 regular) are in [`mapper/benchmark_dot/`](https://github.com/SoftwareDefinedChipTHU/Multi-backend-Mapper/tree/main/benchmark_dot) (paired with C sources in `mapper/benchmark/`); pass any `benchmark_dot/*.ll.dot` file to MCTS (`--infile`), ILP (`--ilp 1 --infile`), or SAT (`--dot`).

- **MCTS & ILP (`mapper/AriadneMapper/mapperfirst`)** *(Windows PowerShell with MinGW-w64 + Gurobi SDK + POSIX `mkdir`/`rm` on `PATH`)*:
  ```powershell
  cd mapper\AriadneMapper\mapperfirst
  $env:GUROBI_HOME = "C:/gurobi1001/win64"   # adjust to your Gurobi install path
  $env:Path = "$env:GUROBI_HOME/bin;C:\Program Files\Git\usr\bin;$env:Path"
  mingw32-make -j4 all-backends GUROBI_HOME=$env:GUROBI_HOME GUROBI_VERSION=100
  mingw32-make -j2 test GUROBI_HOME=$env:GUROBI_HOME GUROBI_VERSION=100
  ```
- **SAT (`mapper/SATMapper`)** *(Linux or Windows Cygwin terminal; CaDiCaL 3.0.1 bundled)*:
  ```bash
  cd mapper/SATMapper
  make -j4 all minrouting test-all
  ```
  *(On Windows PowerShell, prebuilt binaries in `mapper/SATMapper/bin/` run directly once Cygwin's `bin` directory is added to `PATH` for `cygwin1.dll`.)*

### 2. Temporal Simulator & FPGA Project (`simulator_fpga/`)

See [`simulator_fpga/README.md`](simulator_fpga/README.md) for complete instructions.

- **Temporal CGRA Simulator (`simulator_fpga/simulator`)**:
  ```bash
  # Ubuntu / Linux (Java 11 + SBT 1.x)
  cd simulator_fpga/simulator
  chmod +x run_all_tests_ubuntu.sh
  ./run_all_tests_ubuntu.sh
  ```
  ```bat
  :: Windows CMD
  cd simulator_fpga\simulator
  run_all_tests_windows.bat
  ```
- **FPGA Behavioral Simulation (`simulator_fpga/fpga`)**:
  Follow [`simulator_fpga/fpga/README.md`](simulator_fpga/fpga/README.md) using Vivado 2021.1 and Vitis 2021.1 on Windows 11.

### 3. Synthesizable Verilog Netlists (`chisel_generated_circuit/`)

`chisel_generated_circuit/` contains:
- [`chisel_generated_circuit/RemuArrayCursorV1.v`](chisel_generated_circuit/RemuArrayCursorV1.v) (~7.1 MB): temporal PE array and interconnect Verilog netlist.
- [`chisel_generated_circuit/RemuSysCursorV1.v`](chisel_generated_circuit/RemuSysCursorV1.v) (~29.2 MB): top-level SoC Verilog netlist.

These files can be inspected directly or imported into standard Verilog synthesis and simulation flows (e.g., Synopsys Design Compiler, VCS, Verilator, or Vivado).

---

## System & Toolchain Requirements

| Component | Required Toolchain / Platform |
| --- | --- |
| **`mapper` (MCTS & ILP)** | C++17 compiler (MinGW-w64 `g++`, MSVC 2022, or GCC), GNU/MinGW `make`, **Gurobi SDK** (and active license for `--ilp 1`), Python 3.8+ (stdlib only) |
| **`mapper` (SAT)** | Linux GCC/G++ + GNU `make` **or** Windows Cygwin (`gcc-g++`, `make`, `binutils`, `python3`); CaDiCaL 3.0.1 is bundled |
| **`simulator_fpga` (Simulator)** | Java 11, SBT 1.x (1.9.9), Scala 2.13.12, Bash (Ubuntu) or CMD (Windows) |
| **`simulator_fpga` (FPGA)** | Windows 11, AMD/Xilinx Vivado 2021.1 & Vitis 2021.1 (VCU128 target) |
| **`chisel_generated_circuit`** | Standard Verilog synthesis/simulation tool (no generation dependencies required) |

---

## License

This umbrella repository is released under the **Apache License 2.0** (see [LICENSE](LICENSE)).

Component and third-party notices:
- CaDiCaL 3.0.1 inside `mapper/SATMapper/CaDiCaL/` is licensed under the MIT License (see `mapper/SATMapper/CaDiCaL/LICENSE`).
- AMD/Xilinx-generated files, Gurobi SDK dependencies, and external benchmark inputs remain subject to their respective licenses.
