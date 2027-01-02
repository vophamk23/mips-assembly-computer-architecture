# MIPS Assembly: Computer Architecture Projects

![MIPS](https://img.shields.io/badge/Assembly-MIPS32-03234B?style=flat-square)
![Simulator](https://img.shields.io/badge/Simulator-MARS_4.5-1E3A5F?style=flat-square)
![Tools](https://img.shields.io/badge/Helpers-Python_%7C_C%2B%2B_%7C_LaTeX-334155?style=flat-square)

Coursework projects for **Computer Architecture** at **Ho Chi Minh City University of Technology (HCMUT)**, written in **MIPS Assembly** and simulated on **MARS 4.5** (`Mars45.jar`).

## Branches

| Branch | Project | Key Contents |
| :--- | :--- | :--- |
| **`main`** | **IEEE 754 Single-Precision Float Adder** | Primary MIPS implementation, 25 binary test cases, Python helper tools, screenshots, and LaTeX technical report |
| [`assignment-ieee754-float-adder`](https://github.com/vophamk23/mips-assembly-computer-architecture/tree/assignment-ieee754-float-adder) | Assignment snapshot | IEEE 754 float adder branch |
| [`individual-monte-carlo`](https://github.com/vophamk23/mips-assembly-computer-architecture/tree/individual-monte-carlo) | **Monte Carlo Pi Estimation** | Individual task (`Estimate_Pi_MonteCarlo.asm`, `Estimate_Pi_MonteCarlo.cpp`, `Mn_2313946.asm`, `PI.txt`, prompt & PDF report) |

## Project 1: IEEE 754 32-bit Floating-Point Adder (`main`)

Implements addition of two IEEE 754 single-precision (`32-bit`) floating-point numbers using **integer bitwise operations** in MIPS Assembly, validated across **25 binary test inputs** (`FLOAT2.BIN`, `FLOAT2_TEST1.BIN` to `FLOAT2_TEST24.BIN`) with MARS execution captures and Instruction Counter screenshots.

### Structure (`main`)

```text
├── ieee754-float-adder.asm        # Main MIPS program (32-bit IEEE 754 addition)
├── generate-float-input.asm       # Generates binary float input files
├── Mars45.jar                     # MARS 4.5 MIPS simulator
├── test-inputs/                   # Binary test cases (FLOAT2*.BIN)
├── images/                        # 25 testcase & Instruction Counter screenshots (53 PNGs)
├── alternative-version/
│   ├── ieee754-float-adder-v2.asm # Alternate MIPS implementation
│   ├── test-inputs/               # Sample binary files
│   └── input-tools/               # generate-input.asm, generate-float2-bin.py, ieee754-float-inspector.py
├── report-latex/                  # Full LaTeX report source (bkthesis.sty, content/*.tex)
├── assignment-prompt.pdf          # Assignment specification
└── technical-report.pdf           # Compiled technical report
```

## Project 2: Monte Carlo Pi Estimation (`individual-monte-carlo`)

Estimates `pi` using Monte Carlo sampling in both **MIPS Assembly** (`Estimate_Pi_MonteCarlo.asm`, `Mn_2313946.asm`) and **C++** (`Estimate_Pi_MonteCarlo.cpp`), accompanied by `PI.txt`, `individual-prompt.pdf`, and `individual-report.pdf`.

## How to Run

### MIPS Assembly (MARS 4.5)

```bash
git clone https://github.com/vophamk23/mips-assembly-computer-architecture.git
cd mips-assembly-computer-architecture

# Launch MARS 4.5 simulator (requires Java)
java -jar Mars45.jar
```

1. In MARS, open `ieee754-float-adder.asm` (ensure the desired `FLOAT2*.BIN` file is in the working directory as expected by the program).
2. Assemble (`F3`) and run (`F5`).

### Python Input & Inspection Helpers (`alternative-version/input-tools/`)

```bash
python alternative-version/input-tools/generate-float2-bin.py
python alternative-version/input-tools/ieee754-float-inspector.py
```

### Individual Branch (Monte Carlo Pi)

```bash
git checkout individual-monte-carlo
g++ -std=c++17 Estimate_Pi_MonteCarlo.cpp -o estimate_pi && ./estimate_pi
```

## Course Context

Developed for **Computer Architecture** at **Ho Chi Minh City University of Technology (HCMUT)**.
