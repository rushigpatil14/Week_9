# VSDBabySoC 
A structured, end-to-end documentation + tutorial hybrid resource for learning and practicing the RTL → Netlist → Timing → Physical Design flow using a compact SoC that integrates:
- A lightweight RISC-V core  
- A basic PLL model  
- A 10-bit DAC block  
- A minimal SoC wrapper for simulation and synthesis  
- A clean folder structure suitable for OpenROAD flows  

This repository aims to serve as a **complete practical guide**, combining technical clarity with step-by-step execution instructions so learners can use it as both documentation and a workflow manual.

---

## 📘 Overview

Modern SoC design consists of multiple steps:
1. Modeling / RTL coding  
2. RTL simulation  
3. RTL refinement → synthesis  
4. Gate-level simulation  
5. Timing verification  
6. Physical design preparation  
7. Layout exploration  

This repository provides an environment where you can walk through these stages using a compact SoC, without overwhelming complexity.

The design uses:
- **TL-Verilog** (converted to Verilog for synthesis)  
- **Standard Verilog RTL**  
- **Icarus Verilog** for simulation  
- **Yosys** for synthesis  
- **OpenSTA** for timing  
- **(Optional) OpenROAD** for PnR  

You can complete all core flows using only open-source tools.

---

# 🏗️ 1. Repository Structure

```
VSDBabySoC/
├── README.md
├── LICENSE (optional)
├── .gitignore
│
├── tools/
│   ├── run_setup.sh
│   ├── run_full_flow.sh
│   └── environment_notes.md
│
├── src/
│   ├── include/
│   └── module/
│       ├── rvmyth.tlv
│       ├── rvmyth.v
│       ├── vsdbabysoc.v
│       └── testbench.v
│
├── docs/
│   └── figures/
│       ├── overview-diagram.png          # (ADD IMAGE HERE)
│       ├── block-structure.png           # (ADD IMAGE HERE)
│       ├── presynth-waveform.png         # (ADD IMAGE HERE)
│       ├── postsynth-waveform.png        # (ADD IMAGE HERE)
│       └── openroad-floorplan.png        # (ADD IMAGE HERE)
│
├── openroad/
│   ├── config/ (optional)
│   └── results/
│
└── output/
    ├── pre_synth_sim/
    ├── post_synth_sim/
    ├── sta/
    └── synth/
```

---

# 🧭 2. Design Architecture (High-Level)

The SoC is minimal by design. Its purpose is educational clarity—not performance.

### SoC Components:
- **RISC-V core** (TL-Verilog → Verilog)  
- **PLL block** (simple model)  
- **DAC** (behavioral model, 10-bit)  
- **Soc wrapper**:
  - connects core ↔ PLL ↔ DAC  
  - exposes top-level IO for simulation  

### High-Level ASCII Diagram

```
                  +---------------------------+
                  |          VSDBabySoC       |
                  |                           |
                  |   +---------+             |
    clk_in -----> |   |  PLL    | ---> clk8x  |
                  |   +---------+             |
                  |         |                 |
                  |         v                 |
                  |   +----------+            |
     instr bus <--|-- | RVMYTH    | --data--> |--> DAC_out
                  |   +----------+            |
                  |         |                 |
                  |         v                 |
                  |    +---------+            |
                  |    |  DAC    |            |
                  |    +---------+            |
                  +---------------------------+
```

---

# ⚙️ 3. Environment Setup

### Install Python environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
```

You may install additional tooling like:

- `sandpiper-saas` for TLV  
- Development helpers such as `click` or `pyyaml`

---

# 🏁 4. TL-Verilog → Verilog Conversion

If using TL-Verilog (recommended for the CPU core):

```bash
source .venv/bin/activate

sandpiper-saas     -i src/module/rvmyth.tlv     -o src/module/rvmyth.v     --bestsv --noline -p verilog
```

### Notes:
- Always keep TLV and generated Verilog **separate**.
- Avoid manual edits to generated Verilog.
- Add generated files to `.gitignore` unless explicitly needed.

---

# 🧪 5. RTL Simulation (Icarus Verilog)

### Pre-synthesis Behavioral Simulation

```bash
mkdir -p output/pre_synth_sim

iverilog -o output/pre_synth_sim/pre_sim.out     -I src/include -I src/module     src/module/testbench.v     src/module/vsdbabysoc.v     src/module/rvmyth.v

./output/pre_synth_sim/pre_sim.out

gtkwave output/pre_synth_sim/pre_sim.vcd
```

Add your waveform screenshot here:

```
docs/figures/presynth-waveform.png
```

---

# 🏭 6. Synthesis Using Yosys

From the `src/` directory:

```bash
yosys
```

Inside Yosys:

```tcl
read_liberty -lib ../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog  -sv -I ../src/include               ../src/module/rvmyth.v               ../src/module/vsdbabysoc.v

synth -top vsdbabysoc

dfflibmap -liberty ../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
abc        -liberty ../src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib

flatten
clean -purge

write_verilog ../output/synth/vsdbabysoc.synth.v
```

Output netlist:

```
output/synth/vsdbabysoc.synth.v
```

---

# 🔬 7. Gate-Level Simulation (GLS)

```bash
mkdir -p output/post_synth_sim

iverilog -o output/post_synth_sim/post_sim.out     -DPOST_SYNTH_SIM     -I src/include     output/synth/vsdbabysoc.synth.v     src/module/testbench.v

./output/post_synth_sim/post_sim.out

gtkwave output/post_synth_sim/post_sim.vcd
```

Add your GLS waveform:

```
docs/figures/postsynth-waveform.png
```

---

# ⏱️ 8. Static Timing Analysis (OpenSTA)

Example `vsdbabysoc.sdc`:

```
create_clock -period 10 [get_ports clk]
set_input_delay 1 -clock clk [all_inputs]
set_output_delay 1 -clock clk [all_outputs]
```

Run in OpenSTA:

```tcl
read_liberty ./timing/sky130_fd_sc_hd__tt_025C_1v80.lib
read_verilog ../output/synth/vsdbabysoc.synth.v
read_sdc vsdbabysoc.sdc
link_design vsdbabysoc

report_checks -path_delay min_max
report_worst_slack -max
report_wns
report_tns
```

---

# 🧱 9. Preparing for Physical Design (OpenROAD)

Required inputs:
- Netlist  
- Liberty  
- LEF  
- SDC  
- Floorplan constraints  

Suggested layout:

```
openroad/
├── config/
│   ├── vsdbabysoc.tcl
│   ├── pdn.tcl
│   ├── placement.tcl
│   └── global_route.tcl
└── results/
```

Add floorplan image:

```
docs/figures/openroad-floorplan.png
```

---

# 🧯 10. Troubleshooting

### Yosys Issues

| Issue | Cause | Solution |
|------|-------|----------|
| Duplicate modules | TLV + Verilog mixed | Include only one version |
| Lib parsing error | Comments in .lib | Replace `//` with `/* */` |
| Unknown cell | Missing liberty | Verify file paths |

### Icarus Issues
- Remove `.lib` and `.lef` from simulator inputs  
- Keep testbench synthesizable  

### OpenSTA Issues
- Missing clock definitions  
- Incorrect SDC paths  
- Liberty formatting errors  




---

# 🎯 Conclusion

This repository provides a guided, structured, and practical pathway for exploring SoC design using open-source tools—from RTL to synthesis, timing, and physical design preparation.

Feel free to extend this further with automation scripts, custom modules, and optimized build flows.
