##  BabySoC: A Comprehensive RISC-V System-on-Chip Design Flow

###  Guide for Viewers: Adjusting Directory Paths

The path used throughout this guide is set to: `/home/rushi14/VSDBabySoC`.

If your project is located elsewhere (e.g., `/home/user/vlsi_projects/VSDBabySoC`), you must **replace** all instances of `/home/rushi14/VSDBabySoC` and its subdirectories in the command blocks with your actual path to ensure successful simulation and synthesis.

---

###  Introduction: Project Scope

The **BabySoC** project is an educational, compact System-on-Chip (SoC) designed for hands-on hardware experimentation. It integrates a **RISC-V CPU core (RVMYTH)**, a high-frequency **Phase-Locked Loop (PLL)** clock multiplier, and a precision **10-bit Digital-to-Analog Converter (DAC)**. The core objective is to provide a robust platform for learning about reliable **digital-analog integration** and IP calibration, leveraging the Sky130 open-source technology.

---

###  System Architecture Overview

The SoC is built around three critical intellectual property (IP) blocks:

* **RVMYTH CPU**: The central digital processing unit, based on the **RISC-V** instruction set architecture, responsible for all computation.
* **8x Multiplier PLL**: A fundamental analog circuit used to generate a stable, synchronized, and multiplied clock signal, crucial for the entire system's timing stability.
* **10-bit DAC**: The interface between the digital domain (CPU output) and the external analog world (e.g., display or audio output), providing **high-resolution** signal conversion.

![Alt text](/Images/pre_synthesis/intro.png)

---

###  Core Design Challenge

The primary challenge addressed by this design flow is the creation of a **diminutive, open-source SoC** capable of performing digital RISC-V computation while simultaneously offering **robust clocking** and **direct analog interfacing**. This makes the design suitable for applications like simple TV/mobile subsystems built on the Sky130 process.

---

###  Essential Technical Concepts

* **SoC (System-on-Chip)**: A single integrated circuit that packages all necessary electronic circuits and IPs for an electronic system.
* **RVMYTH**: An **educational** RISC-V core optimized for small-scale embedded applications.
* **PLL**: A circuit that performs **frequency synchronization and stabilization**, generating a reliable system clock.
* **DAC**: The vital component that translates **digital data** into a corresponding **analog voltage or current** for real-world devices.

---

### 📂 Project Directory Structure

The repository is structured logically to separate source code, compiled output, and intermediate files. Assuming the project resides at `/home/rushi14/VSDBabySoC`:

```txt
/home/rushi14/VSDBabySoC/
├── src/
│   ├── include/          # Include files (e.g., global definitions)
│   └── module/           # Verilog/SystemVerilog modules (IPs)
└── output/               # Simulation and Synthesis results
└── compiled_tlv/         # Output directory for TL-Verilog compilation
```
![Alt text](/Images/pre_synthesis/1.png)

##  TL-Verilog to Verilog Conversion for RVMYTH

The RVMYTH core is often implemented in TL-Verilog (Transaction-Level Verilog), which must be converted to standard Verilog before simulation or synthesis. This conversion is handled by the SandPiper tool:

### 1. Install/Update Prerequisites:

```
# Step 1: Install python3-venv (if needed)
sudo apt update
sudo apt install python3-venv python3-pip
```

### 2. Setup Virtual Environment:
```
cd /home/rushi14/VSDBabySoC/
python3 -m venv sp_env
source sp_env/bin/activate
```
### 3. Install SandPiper:
```
pip install pyyaml click sandpiper-saas
```

### 4. Execute Conversion:
```
sandpiper-saas -i ./src/module/*.tlv -o rvmyth.v --bestsv --noline -p verilog --outdir ./src/module/
```

### 5. Deactivate:
```
deactivate
```

This process generates the standard Verilog (rvmyth.v) netlist from the TL-Verilog source.

```
ls src/module/
rushi14ubuntumac:~/VSDBabySoC/src/module$ ls
avsddac.v   pseudo_rand_gen.sv  rvmyth.tlv                       testbench.v
avsdpll.v   pseudo_rand.sv      rvmyth.v                         vsdbabysoc.v
clk_gate.v  rvmyth_gen.v        testbench.rvmyth.post-routing.v

```
## Design Simulation Workflow
Simulation verifies the functional correctness and timing relationships of the design.

### 1. Pre-Synthesis Simulation
Create the output directory and compile the testbench using Icarus Verilog (iverilog):
```
cd /home/rushi14/VSDBabySoC/
mkdir -p output/pre_synth_sim
iverilog -o /home/rushi14/VSDBabySoC/output/pre_synth_sim/pre_synth_sim.out -DPRE_SYNTH_SIM -I /home/rushi14/VSDBabySoC/src/include -I /home/rushi14/VSDBabySoC/src/module /home/rushi14/VSDBabySoC/src/module/testbench.v
```
![Alt text](/Images/pre_synthesis/2.png)

### 2. Running Simulation and Waveform Generation
Execute the compiled simulation and generate the Value Change Dump (VCD) file:

```
cd output/pre_synth_sim
./pre_synth_sim.out
```

### 3. Waveform Analysis with GTKWave
Visualize the generated signals by opening the VCD file in the GTKWave viewer:
```
gtkwave output/pre_synth_sim/pre_synth_sim.vcd
```
Key signals to observe are: CLK, reset, the digital DAC output 

### 4. DAC Analog Output Verification
To accurately view the analog behavior of the DAC's output in simulation, the OUT signal should be switched to its Analog → Step display mode in GTKWave.

![Alt text](/Images/pre_synthesis/3.png)

This stepped waveform confirms the successful digital-to-analog conversion, where the discrete digital values from RV_TO_DAC are accurately represented as stepped analog voltages in the OUT signal, verifying the mixed-signal functionality.

![Alt text](/Images/pre_synthesis/4.png)

![Alt text](/Images/pre_synthesis/5.png)

### ⚙️ Yosys Synthesis Flow
Synthesis converts the validated Register-Transfer Level (RTL) code into a technology-specific gate-level netlist using the Yosys Open SYnthesis Suite.

### 1. Launch Yosys
Start the synthesis tool from the source directory:
```
cd /home/rushi14/VSDBabySoC/src
yosys
```

### 2. Load Technology Cell Libraries
Import the necessary technology liberty files (.lib) for cell definitions (adjust the location of your Sky130 standard cell library if necessary):

```
# NOTE: Adjust path to your sky130 standard cell library (.lib)
read_liberty -lib /home/rushi14/VLSI/sky130RTLDesignAndSynthesisWorkshop/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
read_liberty -lib /home/rushi14/VSDBabySoC/src/lib/avsddac.lib /home/rushi14/VSDBabySoC/src/lib/avsdpll.lib
```
![Alt text](/Images/pre_synthesis/6.png)
![Alt text](/Images/pre_synthesis/sandpiper_saas.png)
![Alt text](/Images/pre_synthesis/7.png)

### 3. Read Verilog Source Files
Load all design modules, specifying SystemVerilog support (``-sv``) and all necessary include paths (-I):

```
read_verilog -sv -I /home/rushi14/VSDBabySoC/src/include/ -I /home/rushi14/VSDBabySoC/src/module/ /home/rushi14/VSDBabySoC/src/module/vsdbabysoc.v /home/rushi14/VSDBabySoC/src/module/clk_gate.v /home/rushi14/VSDBabySoC/src/module/rvmyth.v
```
![Alt text](/Images/pre_synthesis/8.png)

### 4. Specify and Synthesize Top Module
Run the core synthesis process and define the top module (``vsdbabysoc``):

```
synth -top vsdbabysoc
```

![Alt text](/Images/pre_synthesis/9.png)

### 5. Design Checks and Netlist Export
Run a final integrity check and write the resulting gate-level netlist. Re-run ABC for technology mapping/optimization:

```
check
write_verilog vsdbabysoc_synth_net.v
abc -liberty /home/rushi14/VSDBabySoC/src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```
![Alt text](/Images/pre_synthesis/abc%20-liberty.png)
![Alt text](/Images/pre_synthesis/10.png)

### 6. Visualization (Optional)
Visualize the synthesized gate-level netlist using Graphviz:
```
show vsdbabysoc
```
![Alt text](/Images/pre_synthesis/11.png)
---

##  Post-Synthesis of VSDBabySoC: Technology Mapping and Verification

This guide outlines the complete Yosys script and steps necessary to perform technology mapping and gate-level optimization on the **VSDBabySoC** design, followed by a post-synthesis functional verification.

**Directory Path Note:** All commands are configured for the base path: `/home/rushi14/VSDBabySoC`. Please substitute this path with your project location if different.

---

### 1. Launch Yosys

Start the Yosys synthesis tool from the command line. This opens the Yosys interactive shell, which is necessary for the following synthesis commands.

```bash
cd /home/rushi14/VSDBabySoC/src
yosys
```
![Alt text](/Images/post%20synthesis/1.png)

### 2. Read All Verilog Modules
All design files must be loaded into Yosys's internal data structure. It's often cleaner to load all files together, but here we separate them for clarity as shown in the original process.

#### A. Read the Main Module
```
read_verilog /home/rushi14/VSDBabySoC/src/module/vsdbabysoc.v
```
![Alt text](/Images/post%20synthesis/2.png)

#### B. Read Additional Modules with Include Paths
The -I flag ensures the compiler finds necessary header files and modules (like the RVMYTH core and clock gate) inside the `src/include` directory.

```
read_verilog -I /home/rushi14/VSDBabySoC/src/include/ /home/rushi14/VSDBabySoC/src/module/rvmyth.v

read_verilog -I /home/rushi14/VSDBabySoC/src/include/ /home/rushi14/VSDBabySoC/src/module/clk_gate.v
```
![Alt text](/Images/post%20synthesis/3.png)

### 3. Load Liberty Cell Libraries
Load the timing and function models for all required cells: the analog IP blocks (PLL, DAC) and the Sky130 standard cell library.

```
read_liberty -lib /home/rushi14/VSDBabySoC/src/lib/avsdpll.lib /home/rushi14/VSDBabySoC/src/lib/avsddac.lib /home/rushi14/VSDBabySoC/src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```
![Alt text](/Images/post%20synthesis/4.png)

### 4. Synthesize and Set Top Module
This command executes the generic synthesis flow, performing elaboration and optimization before technology mapping.

```
synth -top vsdbabysoc
```
![Alt text](/Images/post%20synthesis/5.png)

### 5. Map Flip-Flops to Standard Cells
All registers (DFFs) instantiated in the RTL must be converted to the specific flip-flop cells available in the technology library.
```
dfflibmap -liberty /home/rushi14/VSDBabySoC/src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
```
![Alt text](/Images/post%20synthesis/6.png)

### 6. Technology Mapping and Optimization with ABC
The ABC tool is invoked for advanced logic optimization and mapping to the standard cells defined in the Sky130 library. The complex script applies a sequence of optimizations (retiming, structural correlation, don't care analysis) for optimal area and timing.

```
abc -liberty /home/rushi14/VSDBabySoC/src/lib/sky130_fd_sc_hd__tt_025C_1v80.lib -script +strash;scorr;ifraig;retime{D};strash;dch,-f;map,-M,1{D}
```
![Alt text](/Images/post%20synthesis/7,8.png)

### 7. Post-Processing Cleanup
These steps finalize the netlist structure for downstream physical design tools.

- Flatten the Hierarchy
    ```
    flatten
    ```
    ![Alt text](/Images/post%20synthesis/7,8.png)

- Set Undefined Signals to Zero (Crucial for preventing floating nets)
    ```
    setundef -zero
    ```
   ![Alt text](/Images/post%20synthesis/9.png) 

- Clean Unused Wires and Cells

    ```
    clean -purge
    ```
    ![Alt text](/Images/post%20synthesis/10.png) 

### 8. Final Netlist Generation

- Print Synthesis Statistics 
    ```
    stat
    ```
    This provides metrics like cell count and gate count after optimization.
    ![Alt text](/Images/post%20synthesis/11.png) 

- Write the Synthesized Verilog Netlist The final gate-level netlist, ready for physical design, is exported.

    ```
    write_verilog -noattr /home/rushi14/VSDBabySoC/src/module/vsdbabysoc.synth.v
    ```
    ![Alt text](/Images/post%20synthesis/12.png) 

### Post-Synthesis Simulation and Waveform Verification
The synthesized netlist must be functionally verified against the original RTL.

#### Step 1: Compile the Testbench
You must reference the newly created gate-level netlist (`vsdbabysoc.synth.v`), along with the Sky130 primitive and standard cell models, for the testbench to compile successfully.

```
cd /home/rushi14/VSDBabySoC/
iverilog -o /home/rushi14/VSDBabySoC/output/post_synth_sim.out -DPOST_SYNTH_SIM -DFUNCTIONAL -DUNIT_DELAY=#1 -I /home/rushi14/VSDBabySoC/src/include/ -I /home/rushi14/VSDBabySoC/src/module/ /home/rushi14/VSDBabySoC/src/module/testbench.v
```
Notes
```
(-DPOST_SYNTH_SIM)  	Switches the testbench to look for the gate-level netlist.
```
```
(-DFUNCTIONAL)  	Uses behavioral models for standard cells (for faster, functional verification)
```
```
(-DUNIT_DELAY=#1)	    Assigns a minimal unit delay to gates.
```
```
(-I /home/rushi14/VSDBabySoC/src/include)   	Adds the include path.
```
```
(/home/rushi14/VSDBabySoC/src/module/testbench.v)   	The test harness for the design.
```

#### Step 2 & 3: Run the Simulation
Navigate to the output directory and execute the compiled binary.
```
cd output/
./post_synth_sim.out
```

![Alt text](/Images/post%20synthesis/13.png)
#### Step 4: View the Waveforms in GTKWave
```
gtkwave post_synth_sim.vcd
```
![Alt text](/Images/post%20synthesis/14.png)

### Comparing Pre-Synthesis and Post-Synthesis Output
To validate the synthesis quality, the key signals from the pre-synthesis RTL simulation must be compared with the post-synthesis gate-level simulation.

![Alt text](/Images/post%20synthesis/15.png)
![Alt text](/Images/post%20synthesis/16.png)

The comparison of signal outputs (specifically the RV_TO_DAC D 9:0 values and the OUT signal) confirms functional equivalence:

The outputs match exactly, confirming that the functionality is preserved across the synthesis flow. This validates that the synthesized netlist is functionally correct and ready for the next stage, such as Place and Route.

---

## VSDBabySoC basic timing analysis

This repository documents the System-on-Chip (SoC) physical design implementation for the `VSDBabySoC` design, starting from a pre-synthesized gate-level netlist using the OpenLane flow (v0.21) and the Sky130 Process Design Kit (PDK).

The primary objective is to achieve Static Timing Analysis (STA) closure by successfully running the Physical Design (PD) steps.

### 1. Environment Setup & Launch
This flow requires the OpenLane tool and Docker. We use the interactive mode to manage the flow steps sequentially.

#### A. Launch the OpenLane Tcl Interpreter
The flow is run by executing the flow.tcl script in interactive mode within the Docker container.

1. Navigate to the OpenLane Root Directory:

    ```
    cd /home/vsduser/Desktop/work/tools/openlane_working_dir/openlane
    ```

2. Launch the Flow: Execute the flow script (using docker as the assumed alias for container launch) to enter the Tcl interactive session.

    ```
    docker
     
    ./flow.tcl -interactive
    ```
![Alt text](/Images/STA/docker.JPG)

3. Load the Package: Once the Tcl prompt is active (after the banner), load the OpenLane library.

    ```
    package require openlane 0.9
    ```
![Alt text](/Images/STA/1.JPG)

### 2. Design Migration & Configuration
The VSDBabySoC project was migrated from a custom synthesis environment, requiring a specific setup to bypass the standard OpenLane synthesis step and correctly define design constraints.

#### A. Design Folder Structure
The essential files were placed into the `designs/vsdbabysoc/ `folder:
    
> [!NOTE] 🚨 **IMPORTANT: PATH CONFIGURATION**
> Throughout this guide, the commands assume you are operating within your specific VM/Codespace environment where the OpenLane directory is located at:
> 
> `/home/vsduser/Desktop/work/tools/openlane_working_dir/openlane`
> 
> **If you are running this flow on a different system (e.g., a local machine or a different VM setup), you MUST replace this path with the absolute path to your local OpenLane installation.**

`designs/vsdbabysoc/src/`: Contains the synthesized netlist (`vsdbabysoc_synth.v`) and the timing constraints file (`vsdbabysoc.sdc`).

`designs/vsdbabysoc/config.json`: This configuration file was manually created to define the run parameters, as OpenLane v0.21 requires a JSON file format.

### B. Configuration File (`config.json`)
The following settings were defined to ensure the flow starts from the netlist and includes aggressive optimization for STA closure.

```
{
    "DESIGN_NAME": "vsdbabysoc",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": "10.0", 
    
    "FP_CORE_UTIL": 40,
    "FP_ASPECT_RATIO": 1.0,

    // --- Starting from Synthesized Netlist ---
    "SYNTH_READ_VERILOGS": 0,
    "NETLIST_FILE": "dir::src/vsdbabysoc_synth.v",
    "DESIGN_IS_CORE": 0,

    // --- Timing & Constraints ---
    "PNR_SDC_FILE": "dir::src/vsdbabysoc.sdc",

    // --- Aggressive Optimization for STA Fix ---
    "SYNTH_STRATEGY": "DELAY 3",
    "SYNTH_SIZING": true,
    "GLB_RESIZER_DESIGN_OPTIMIZATIONS": true,
    "GLB_RESIZER_TIMING_OPTIMIZATIONS": true
}

```

### 3. Physical Design Flow Steps
The flow starts from the `prep` stage, which loads the configuration and prepares the design environment.

#### A. Preparation
The `prep` command loads the `config.json` file and sets up the run environment.

```
prep -design vsdbabysoc -tag flow_fix -overwrite
```

![Alt text](/Images/STA/2.JPG)

