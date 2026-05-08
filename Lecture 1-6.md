**Lecture 01**

**Digital Design and Computer Architecture: Fundamentals and Paradigms**

Key takeaways include:

- **The Transformation Hierarchy:** Solving problems via computing requires a multi-level translation process, from high-level algorithms to the orchestration of electrons.
- **The Shift Toward Heterogeneity:** Modern systems are moving away from CPU-dominance toward heterogeneous SoCs (Systems on a Chip) that include GPUs, neural engines, and specialized accelerators to achieve maximum efficiency.
- **Design as Science and Art:** Computer architecture involves scientific trade-offs between performance, energy, and cost, alongside the artistic intuition needed to design for future, unknown workloads.
- **CMOS Logic Fundamentals:** The physical foundation of current computing is Complementary Metal Oxide Semiconductor (CMOS) technology, utilizing NMOS and PMOS transistors as electronic switches to form logic gates.

\--------------------------------------------------------------------------------

**1\. The Transformation Hierarchy**

Computing is defined as the orchestration of electrons to solve problems and gain insight. To bridge the gap between human-level problems and electron-level physics, a transformation hierarchy is utilized.

The Levels of Transformation

- **Problem:** The initial objective or insight required.
- **Algorithm:** The step-by-step procedure for solving the problem.
- **Program:** The algorithm expressed in a programming language.
- **System Software:** The environment (OS, compilers) that manages the execution of programs.
- **Instruction Set Architecture (ISA):** The critical contract/interface between hardware and software. It defines what the programmer assumes the hardware will satisfy.
- **Microarchitecture:** The specific implementation of an ISA (e.g., pipelining, out-of-order execution).
- **Logic:** The digital circuits (gates) that implement microarchitectural structures.
- **Devices:** The physical components (transistors) used to build logic.
- **Physics:** The underlying movement of electrons.

"The purpose of computing is insight, not numbers." - Richard Hamming

\--------------------------------------------------------------------------------

**2\. Defining Computer Architecture: Broad vs. Narrow**

The document identifies a paradigm shift in how computer architecture is defined and practiced.

The Narrow View

Traditionally, computer architecture focused almost exclusively on the **ISA** and the **Microarchitecture**. In this view, each level of the stack is improved independently.

The Expanded (Broad) View

Today, the highest efficiency and performance are achieved through **cross-layer design**. This involves:

- **Co-design:** Modifying both the algorithm and the hardware simultaneously so they meet in a highly optimized middle ground.
- **Specialization:** Customizing hardware for specific tasks, such as Matrix Vector Multiplication in machine learning.
- **Technology Awareness:** Understanding the "room at the bottom" (manipulating atoms/physics) and the "room at the top" (optimizing software/algorithms).

Design Objectives and Trade-offs

Architecture is the "science and art" of interconnecting hardware components to meet specific goals. Designers must balance:

- **Performance:** Executing workloads at the highest possible speed.
- **Energy Efficiency:** Critical for mobile devices and preventing chips from overheating.
- **Robustness/Security:** Ensuring systems are reliable and safe from exploitation.
- **Cost:** Keeping the platform affordable for its intended market.

\--------------------------------------------------------------------------------

**3\. Computing Platforms and Heterogeneity**

The landscape has evolved from a CPU-centric model to a highly heterogeneous one.

Comparison of System Types

| **System Type**            | **Flexibility** | **Efficiency** | **Primary Use Case**                            |
| -------------------------- | --------------- | -------------- | ----------------------------------------------- |
| **CPU (General Purpose)**  | High            | Low            | Diverse, unpredictable workloads.               |
| **GPU**                    | Moderate        | High           | Parallel processing, graphics, and ML.          |
| **FPGA (Reconfigurable)**  | Moderate        | Moderate       | Prototyping and customized logic.               |
| **ASIC (Special Purpose)** | Low             | Very High      | Fixed functions (e.g., YouTube video encoding). |

Modern Examples of Heterogeneity

- **Apple M2 Max:** Contains 67 billion transistors, featuring performance cores, efficiency cores, a GPU, and a neural engine.
- **Google TPU (Tensor Processing Unit):** An ASIC designed specifically to accelerate machine learning by optimizing Matrix-Matrix multiplication.
- **Cerebras Wafer-Scale Chip:** An unconventional, massive chip designed to keep memory and compute units close together for ML workloads.

\--------------------------------------------------------------------------------

**4\. Fundamental Building Blocks: Transistors and Gates**

The document details the transition from physical transistors to logical gates.

MOS Transistors as Switches

Transistors act as electronic wall switches that make or break a circuit.

- **NMOS (N-type):** Acts as a closed circuit (wire) when the gate is supplied with **high voltage** (Logical 1). It is efficient at "pulling down" the output to 0 volts.
- **PMOS (P-type):** Acts as a closed circuit when the gate is supplied with **low voltage** (Logical 0). It is efficient at "pulling up" the output to high voltage (Logical 1).

CMOS Technology

Complementary MOS (CMOS) combines NMOS and PMOS to create stable logic gates.

The NOT Gate (Inverter)

- Consists of one PMOS (pull-up) and one NMOS (pull-down).
- If Input (A) is 0, the PMOS is ON, pulling the output (Y) to 1.
- If Input (A) is 1, the NMOS is ON, pulling the output (Y) to 0.

The NAND Gate

The NAND gate is a fundamental building block. It uses PMOS transistors in parallel (pull-up) and NMOS transistors in series (pull-down).

- The output is 0 **only** if both inputs are 1.
- In all other cases, at least one PMOS is ON, pulling the output to 1.

Logic Gate Summary Table

| **Gate** | **Logical Expression** | **Transistor Level Requirement**   |
| -------- | ---------------------- | ---------------------------------- |
| **NOT**  | Y = Ā                  | 1 PMOS, 1 NMOS                     |
| **NAND** | Y = ~(A & B)           | 2 PMOS (Parallel), 2 NMOS (Series) |
| **AND**  | Y = A & B              | NAND gate followed by a NOT gate   |

\--------------------------------------------------------------------------------

**5\. Strategic Insights for Future Development**

- **Coupling Teaching and Research:** Innovation is a cycle where research discovers new principles that then become the domain of teaching, which in turn inspires students to design future systems.
- **Critical Thinking in Design:** Designers must evaluate "Precedence" (what has been done) and "Principles" to create "Novel" designs.
- **Speculative Execution:** A core microarchitectural concept where the hardware guesses future needs (e.g., Branch Prediction) to improve performance, often based on "last-time prediction."
- **The Memory Bottleneck:** As compute units become faster, the ability to move data between memory and processors becomes the primary challenge, leading to research in "Processing-in-Memory."

**Lecture 02**

**Digital Design and Computer Architecture: Combinational Logic**

**Critical Takeaways:**

- **Transistor Abstraction:** Modern computers utilize Complementary Metal Oxide Semiconductor (CMOS) structures, pairing p-type transistors (pull-up) and n-type transistors (pull-down). These are modeled as switches to create logic gates like NOT, NAND, and NOR.
- **Physical Constraints:** Circuit design is dictated by a three-way trade-off between area, latency (speed), and power consumption. Power is categorized into Dynamic (switching) and Static (leakage) components, with voltage having a cubic effect on overall power.
- **Boolean Algebra as a Design Tool:** Boolean algebra provides the theoretical basis for Electronic Design Automation (EDA), allowing for the methodical minimization of circuits to reduce cost and complexity.
- **Canonical Representations:** Logic functions are standardized using Sum of Products (SOP) and Product of Sums (POS) forms, utilizing Minterms and Maxterms to provide a universal starting point for hardware realization.
- **Functional Building Blocks:** Complexity is managed through hierarchical modules, including Decoders (for pattern detection and addressing), Multiplexers (for data selection and lookup tables), and Adders (for binary arithmetic).

\--------------------------------------------------------------------------------

**1\. The Digital Substrate: Transistors and Gates**

Digital logic is built upon the abstraction of transistors as perfect switches, though their underlying nature is analog.

**1.1 Transistor Types and CMOS Structure**

The primary building blocks are n-type and p-type transistors.

- **N-type:** Acts as a wire (on) when high voltage is applied to the gate; acts as an open circuit (off) when low voltage is applied. They are "good at passing zeros but not ones."
- **P-type:** Acts as a wire (on) when low voltage is applied; acts as an open circuit (off) when high voltage is applied. They are "good at passing ones but not zeros."

Modern logic uses **CMOS (Complementary Metal Oxide Semiconductor)** architecture. This involves a p-type network connected to the high voltage rail (pull-up) and an n-type network connected to the ground rail (pull-down). Inverting gates (NOT, NAND, NOR) are the most efficient to build in this technology.

**1.2 Non-Perfect Switching**

Because transistors are not perfect switches, certain logic gates require more components than a simple switch model would suggest. For instance, an AND gate cannot be built with only four transistors in CMOS; it requires a NAND gate followed by an inverter (totaling six transistors) to ensure signal integrity.

\--------------------------------------------------------------------------------

**2\. Physical Design Constraints**

Hardware design is a constant "trade-off analysis" involving area, latency, and power.

**2.1 Power Consumption**

Power is divided into two primary categories:

- **Dynamic Power:** Consumed when signals switch between 0 and 1. It is a function of capacitance (), the square of the supply voltage (), and the switching frequency ().
- **Static Power:** Consumed even when signals are stationary due to leakage current.

"The overall power that you consume is a function of dynamic power-how often you switch-and static power... something is leaking."

**2.2 Latency and Moore's Law**

- **Latency:** Series transistors are generally slower than parallel ones because they create longer paths with higher resistance.
- **Moore's Law:** Observed by Gordon Moore in 1965, this principle notes that the number of transistors on a chip doubles approximately every two years due to shrinking component sizes. This allows for increased complexity at a lower manufacturing cost per component.

\--------------------------------------------------------------------------------

**3\. Boolean Algebra and Minimization**

Boolean algebra serves as the theoretical basis for both manual design and **Electronic Design Automation (EDA)**.

**3.1 Core Axioms and Theorems**

Boolean algebra operates on a set of two elements {0, 1} using AND, OR, and NOT operations. Key theorems include:

- **Duality:** Any true Boolean expression remains true if AND/OR operations and 0/1 constants are swapped.
- **De Morgan's Law:** Essential for "bubble pushing," allowing designers to convert between NAND/NOR and AND/OR logic to utilize more efficient gate types.
- **Complementary Laws:** and .

**3.2 Logic Minimization**

Minimization is the process of simplifying Boolean expressions to reduce the number of gates (area) and levels of logic (latency).

"If you actually simplify it, the circuit will be much smaller... this theoretical basis enables you to automatically design hardware."

\--------------------------------------------------------------------------------

**4\. Functional Specifications and Canonical Forms**

Combinational logic is "memoryless," meaning the output is strictly dependent on the current combination of inputs.

**4.1 Truth Tables**

Truth tables specify a circuit's operation by enumerating all possible input combinations ( combinations for inputs).

**4.2 Canonical Representations**

To standardize logic, two forms are used: | Form | Definition | Component | | :--- | :--- | :--- | | **Sum of Products (SOP)** | An OR of several AND terms. | **Minterm:** A product that includes all input variables for a row where the output is 1. | | **Product of Sums (POS)** | An AND of several OR terms. | **Maxterm:** A sum that includes all input variables for a row where the output is 0. |

\--------------------------------------------------------------------------------

**5\. Combinational Building Blocks**

Complex systems are built by grouping transistors into gates, and gates into higher-level modules.

**5.1 Decoders**

A decoder has inputs and outputs. It is a "pattern detector" where only one output is high at any time, corresponding to the binary value of the input.

- **Applications:** Interpreting instruction opcodes or selecting specific memory addresses.

**5.2 Multiplexers (Muxes)**

A multiplexer is a "selector." It uses a control input (select line) to choose which data input to pass to the output.

- **Lookup Tables (LUTs):** Multiplexers can implement any logic function by hardwiring data inputs to 0 or 1. This is the core principle behind **FPGAs (Field Programmable Gate Arrays)**.

**5.3 Adders**

- **Full Adder:** A three-input (A, B, Carry-In) module that produces a Sum and a Carry-Out.
- **Ripple Carry Adder:** A chain of full adders. Its primary drawback is latency, as the carry must "ripple" through every bit.
- **Carry Look-ahead Adder:** Uses specialized logic to calculate carries across blocks of bits simultaneously, accelerating the operation.

**5.4 Programmable Logic Arrays (PLA)**

A PLA is a flexible hardware structure that implements logic in SOP form. It consists of a programmable "AND plane" followed by a programmable "OR plane." This allows a single chip to be programmed to perform any combination of logic functions, such as an adder or a multiplier, without changing the physical layout.

**Lecture 03**

**Technical Briefing: Digital Design and Sequential Logic**

Key takeaways include:

- **Logical Completeness:** Any logic function can be implemented using a set of {AND, OR, NOT} gates, or more efficiently, through individual universal gates like NAND or NOR.
- **Sequential Fundamentals:** Unlike combinational logic, which depends solely on current inputs, sequential logic utilizes storage elements to factor in past states.
- **The Clock as a Synchronizer:** Synchronous systems utilize a clock to define specific intervals for state transitions, simplifying design and avoiding the "race conditions" inherent in asynchronous circuits.
- **Storage Hierarchy:** Storage elements range from expensive, high-speed D flip-flops (used in registers) to denser, more efficient SRAM and DRAM used for large-scale memory.
- **State Stability:** The D Flip-Flop is identified as the critical component for Finite State Machines (FSMs), as its edge-triggered nature ensures state stability throughout a clock cycle.

\--------------------------------------------------------------------------------

**1\. Advanced Combinational Logic and Logical Completeness**

Combinational logic serves as the building block for all computational units. A critical concept is **Logical Completeness**, which states that any truth table can be implemented using a specific set of gates.

**1.1 Programmable Logic and Completeness**

- **Programmable Logic Arrays (PLA):** These utilize a decoder followed by AND/OR gates to implement logic in a Sum of Products (SOP) form. Since SOP is a canonical representation of any truth table, a PLA is theoretically capable of building any circuit.
- **Complete Sets:** The set {AND, OR, NOT} is logically complete. However, individual gates like **NAND** or **NOR** are also logically complete by themselves, as they can be configured to replicate the functions of AND, OR, and NOT.

**1.2 Modular Combinational Blocks**

Modern processors utilize high-level modules to handle complex logic:

- **Equality Checker:** Compares two -bit values bitwise. It utilizes XNOR gates (which output 1 if bits are equal) and a multi-input AND gate to verify that every bit matches.
- **Arithmetic Logic Unit (ALU):** The core execution unit of a processor. It combines multiple arithmetic (addition, subtraction) and logical (AND, OR) operations into one module. A function input (F) acts as a control signal to a decoder/multiplexer system that selects the desired operation.
- **Priority Circuit:** Used when multiple "requesters" (e.g., processors or peripherals) seek access to a shared resource. It uses static priority (e.g., A3 > A2 > A1 > A0) and "Don't Care" (X) logic to grant access to the highest-priority requester while ignoring lower-priority signals.

**1.3 Tri-State Logic and Bus Communication**

A **Tri-State Buffer** acts as a digital switch with three states: 0, 1, and "Floating" (High-Z/Open Circuit).

- **Function:** When enabled, the output follows the input. When disabled, the output is disconnected.
- **Utility:** This allows multiple components (CPU, Memory, Ethernet) to be connected to a single **Shared Bus**. By ensuring only one component is enabled at a time, designers prevent short circuits and data collisions.

\--------------------------------------------------------------------------------

**2\. Foundations of Sequential Logic**

The defining characteristic of sequential logic is **memory**. While combinational circuits have outputs that are functions of current inputs only, sequential circuits produce outputs based on current inputs and a "snapshot" of past events, known as the **State**.

**2.1 Basic Storage Elements**

| **Element**                 | **Characteristics**                                                  | **Limitations**                                                                                 |
| --------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **Cross-Coupled Inverters** | Most basic storage; two stable states (Q=0 or Q=1).                  | No input mechanism to change the stored value.                                                  |
| **RS Latch**                | Uses cross-coupled NAND/NOR gates; has Set (S) and Reset (R) inputs. | Includes a "forbidden" state where S=R=0, leading to meta-stability and logical contradictions. |
| **Gated D Latch**           | Adds a "Write Enable" signal to a D input.                           | It is "transparent"-whenever the enable is high, any change in D immediately changes Q.         |

**2.2 The D Flip-Flop**

To build stable Finite State Machines, designers require an **edge-triggered** element rather than a **level-triggered** latch.

- **Structure:** A D Flip-Flop is created by connecting two D Latches in a "Master-Slave" configuration with inverted clock signals.
- **Operation:** It captures the value of the D input only at the **rising edge** (0 to 1 transition) of the clock.
- **Importance:** This ensures the output Q remains stable for the entire clock cycle, allowing combinational logic to perform calculations without the state changing prematurely.

\--------------------------------------------------------------------------------

**3\. Memory Architectures**

Memory is organized into **Address Spaces** (number of unique locations) and **Addressability** (bits stored per location).

**3.1 Memory Hierarchy**

The source distinguishes between different memory technologies based on cost, speed, and density:

- **Latches/Flip-Flops:** Extremely fast, parallel access, but very expensive (tens of transistors per bit).
- **SRAM (Static RAM):** Used in caches; relatively fast but still expensive (~6 transistors per bit).
- **DRAM (Dynamic RAM):** Standard system memory; very cheap (1 transistor, 1 capacitor per bit) but slower.
- **Flash/Hard Disks:** Cheapest and slowest; used for long-term storage.

**3.2 Memory Array Implementation**

A functional memory array consists of:

- **Address Decoder:** Converts a binary address into a "Word Line" to select a specific row.
- **Storage Cells:** Parallel registers (latches or flip-flops) holding the data.
- **Multiplexer:** Selects the data from the decoded address to be sent to the output.

\--------------------------------------------------------------------------------

**4\. Finite State Machines (FSMs)**

An FSM is a discrete-time model of a stateful system consisting of five elements: a finite number of states, external inputs, external outputs, state transition specifications, and output specifications.

**4.1 FSM Components**

A synchronous FSM is divided into three logical parts:

- **State Register:** Stores the current state (typically using D Flip-Flops).
- **Next State Logic:** Combinational logic that determines the next state based on current state and inputs.
- **Output Logic:** Combinational logic that determines the external outputs.

**4.2 Synchronous vs. Asynchronous Systems**

- **Asynchronous:** Transitions occur whenever inputs change. These are hard to design and prone to "race conditions."
- **Synchronous:** All state transitions are synchronized by a **Clock**.
  - **Pros:** Easier to design, ensures all components move to the next state simultaneously.
  - **Cons:** Overheads include clock generation, distribution (wiring), and the need to set the clock cycle to accommodate the slowest combinational path (maximum delay).

\--------------------------------------------------------------------------------

**5\. Key Quotes and Insights**

"Most of a computer is actually memory... no real computer can work without memory."

"The state of a system is a snapshot of all relevant elements of the system at the moment of the snapshot."

"Nand is logically complete by itself... if you just have a nand gate you can build anything."

"Floating signal is a signal that's not driven by any circuit... a tri-state buffer acts like a switch."

"We call the set of gates and, or, and not logically complete because we can build any circuit... without using any other type of gate."

**Lecture 04**

**Digital Design and Computer Architecture: Sequential Logic, FPGAs, and Verilog**

**Critical Takeaways:**

- **Sequential Logic Foundations:** Finite State Machines (FSMs) are discrete-time models of stateful systems requiring three core components: a state register (to remember current state), next-state logic (to determine transitions), and output logic.
- **Edge-Triggered Timing:** The transition from level-triggered latches to edge-triggered D flip-flops is essential to ensure data remains available for a full clock cycle, preventing timing violations during logic evaluation.
- **FSM Architectures:** Designers must distinguish between Moore machines (outputs depend solely on state) and Mealy machines (outputs depend on state and inputs), each offering different trade-offs in state count and logic complexity.
- **FPGA Versatility:** FPGAs serve as software-reconfigurable hardware substrates, utilizing Look-Up Tables (LUTs) and programmable interconnects to implement complex circuits without the high cost of custom ASIC manufacturing.
- **The Necessity of HDLs:** As transistor counts reach the trillions (e.g., Cerebras Wave Scale Engine), Hardware Description Languages like Verilog are indispensable for managing design complexity and modeling hardware concurrency that sequential languages like C cannot efficiently represent.

\--------------------------------------------------------------------------------

**I. Sequential Logic and Finite State Machine (FSM) Design**

Sequential circuits produce outputs determined by both current inputs and past values (memory). The FSM is the formal pictorial and mathematical representation of these systems.

**1\. Fundamental Components of an FSM**

An FSM is composed of three distinct logic blocks:

- **State Register:** Built using edge-triggered D flip-flops to store the current state. It ensures that the state only changes at the clock edge and remains stable for the duration of the clock cycle.
- **Next State Logic:** Combinational logic that takes the current state and external inputs to determine what the next state should be at the next clock edge.
- **Output Logic:** Combinational logic that produces external outputs.

**2\. Moore vs. Mealy Machines**

The classification of an FSM depends on the dependencies of its output logic:

| **Feature**               | **Moore Machine**                             | **Mealy Machine**                           |
| ------------------------- | --------------------------------------------- | ------------------------------------------- |
| **Output Dependency**     | Solely the current state.                     | Current state AND current inputs.           |
| **Design Characteristic** | Outputs are often drawn inside state circles. | Outputs are often drawn on transition arcs. |
| **State Count**           | Generally requires more states.               | Can often be implemented with fewer states. |
| **Logic Complexity**      | Simpler output logic.                         | Potentially more complex output logic.      |

**3\. State Encoding Strategies**

The method of representing states in binary bits significantly impacts the efficiency of the resulting hardware:

- **Binary (Full) Encoding:** Uses the minimum number of bits ( of the number of states). This minimizes the number of flip-flops but may increase the complexity of the combinational logic.
- **One-Hot Encoding:** Uses one bit per state, where only one bit is "high" at a time. This simplifies next-state logic and is easily automated, though it maximizes flip-flop usage.
- **Output Encoding:** Bits are assigned such that the state bits directly correspond to the desired output values. This is highly effective for Moore machines as it can eliminate separate output logic blocks.

\--------------------------------------------------------------------------------

**II. Timing and Reliability in Sequential Circuits**

The stability of a sequential system is predicated on the relationship between the clock cycle and combinational logic delays.

- **Transparency Issues:** Latches are "transparent" (level-triggered), meaning outputs change whenever inputs change while the clock is high. This is undesirable for FSMs.
- **Edge-Triggered Solution:** D flip-flops (typically master-slave configurations) sample data only on the rising or falling edge of the clock.
- **Clock Cycle Constraints:** The clock cycle must be long enough to accommodate the longest path through the combinational logic (propagation delay) and the time required for the state register to latch the new value. If the clock is too fast, the circuit will fail to settle, leading to incorrect states or outputs.

\--------------------------------------------------------------------------------

**III. FPGA Technology and Research Infrastructure**

FPGAs provide a middle ground between the high flexibility/low efficiency of CPUs and the high efficiency/low flexibility of ASICs (Application-Specific Integrated Circuits).

**1\. FPGA Architecture**

An FPGA consists of a grid of:

- **Configurable Logic Blocks (CLBs):** Primarily composed of Look-Up Tables (LUTs) that can implement any Boolean function of their inputs.
- **Programmable Interconnects:** Switch boxes and connection boxes that route signals between logic blocks.
- **I/O Blocks:** Configurable pads that interface with external components like LEDs, switches, and displays.

**2\. Laboratory Infrastructure: The Basis 3 Board**

The Basis 3 board is utilized for hardware prototyping. Key features include:

- **Inputs/Outputs:** USB connection, VGA out, seven-segment displays, LEDs, push buttons, and switches.
- **Safety:** It is impossible to "destroy" the board via programming.
- **Design Goal:** The culmination of lab exercises is the creation of a 32-bit MIPS microprocessor capable of executing programs like "Snake."

**3\. Research Applications**

FPGAs are used for specialized acceleration in various fields:

- **Bioinformatics:** Accelerators like _GateKeeper_ and _SneakySnake_ for DNA sequencing.
- **Memory Testing:** The _DRAM Bender_ (formerly _SoftMC_) infrastructure allows researchers to test DRAM timings and uncover vulnerabilities like **RowHammer** and **RowPress**.
- **Random Number Generation:** FPGAs are used to develop and test in-DRAM random number generators.

\--------------------------------------------------------------------------------

**IV. Hardware Description Languages (HDL) and Verilog**

As hardware complexity grows-exemplified by modern GPUs with 21 billion transistors and the Apple M1 Ultra with 114 billion-manual gate-level design is no longer feasible.

**1\. The Design Flow (CAD Tools)**

The process of moving from HDL code to physical hardware is managed by Computer-Aided Design (CAD) tools like Xilinx Vivado:

- **Logic Synthesis:** Translates Verilog code into logic gates.
- **Placement and Routing:** Maps gates to specific LUTs on the FPGA and configures the interconnects.
- **Bitstream Generation:** Produces the final configuration file to be loaded onto the FPGA.

**2\. Verilog Fundamentals**

Verilog is a structural and behavioral language that accounts for hardware-specific concepts that languages like C do not:

- **Concurrency:** In hardware, all gates operate simultaneously. Verilog models this parallelism.
- **Modules:** The primary building block. Modules define inputs, outputs, and internal logic.
- **Hierarchical Design:** Large systems are built by instantiating smaller modules. This can be approached **Top-Down** (starting with the processor and breaking it into sub-modules) or **Bottom-Up** (starting with gates and building up to an ALU).

**3\. Verilog Syntax Examples**

Modules are defined with specific port directions (input/output). Multi-bit signals (buses) use range notation (e.g., input \[31:0\] a for a 32-bit input).

"Hardware Description Languages enable... ability to describe and specify complex designs and to simulate their behavior... both functional and timing."

**Lecture 05**

**Digital Design and Computer Architecture: HDL, Verilog, and Sequential Logic**

**Hardware Design Methodologies and Hierarchy**

Hardware systems are managed through hierarchy and modularity to address the complexity of modern digital design.

- **Top-Down Methodology:** Designers start with a top-level module and subdivide it into sub-modules until reaching "leaf cells"-components like logic gates or primitive cell library elements that cannot be further divided.
- **Bottom-Up Methodology:** Implementation typically starts with leaf cells, which are combined into larger sub-modules and eventually the top-level system.
- **Verification Strategy:** It is critical to verify every module at each level of the hierarchy. Failure to test a low-level module can result in "accumulated errors" that are nearly impossible to debug once integrated into higher-level sub-modules.
- **HDL Purpose:** Unlike software, hardware involves massive concurrency and specific electrical specifications (like rising/falling clock edges). HDLs enable the description of these concurrent structures efficiently.

\--------------------------------------------------------------------------------

**Verilog Implementation Styles**

There are two primary styles for implementing modules in Verilog, often used in combination within a single practical design.

**1\. Structural (Gate-Level) Implementation**

This style describes how modules are interconnected. The module body contains gate-level descriptions or instances of previously defined sub-modules.

- **Characteristics:** High readability regarding physical interconnections; easier for automated optimization by low-level tools.
- **Usage:** Preferred for top-level modules where sub-components (like a control unit and data path) are instantiated and wired together.

**2\. Behavioral (Functional) Implementation**

This style describes the functional behavior of a circuit using logical and mathematical operators.

- **Characteristics:** Uses the assign keyword for combinational logic. It offers a higher level of abstraction and better readability for complex logic.
- **Trade-offs:** High-level abstractions can lead to difficult automated optimizations. Synthesizing tools may add more gates than necessary if the functional description is overly complex.

\--------------------------------------------------------------------------------

**Core Syntax and Logic Constructs**

**Data Representation and Manipulation**

- **Bit Vectors:** Standard practice uses MSB (Most Significant Bit) to LSB (Least Significant Bit) ordering (e.g., \[31:0\] a).
- **Operations:**
  - **Bit Slicing:** Assigning a portion of a bus (e.g., assign short_bus = long_bus\[12:5\]).
  - **Concatenation/Duplication:** Joining signals using {} or duplicating them (e.g., {4{a\[0\]}}).
- **Case Sensitivity:** Verilog is case-sensitive (e.g., SomeName and somename are distinct).
- **Numbers:** Defined by the format n'basevalue (e.g., 8'b1001 for an 8-bit binary number).
  - **X:** Represents invalid or "don't care" states.
  - **Z:** Represents floating or high-impedance states, used for tri-state buffers in shared buses.

**Logic Primitives**

Verilog includes predefined primitives for basic gates (e.g., and, or, not). In these primitives, the first signal in the parentheses is always the output (e.g., and G1(output, input1, input2)).

\--------------------------------------------------------------------------------

**Synthesis and Simulation**

The transition from HDL code to physical hardware involves two distinct processes:

**Hardware Synthesis**

Synthesis transforms HDL code into a netlist of library primitives, eventually leading to transistors and physical layout.

- **Constraints:** Designers provide constraints (e.g., 1 GHz frequency or 1 area). The synthesis tool attempts to optimize the circuit to meet these goals.
- **The Designer's Role:** The source emphasizes: _"If you don't know approximately what hardware your HDL should synthesize into, you probably won't like what you get."_ Designers must sketch blocks of logic and registers on paper before coding to ensure the HDL is "nice to synthesize."

**Simulation**

Simulation allows for behavior verification without the cost of manufacturing.

- **Functional Simulation:** Checks the logical correctness of the design.
- **Post-Synthesis Simulation:** Occurs after the code is mapped to a specific cell library, accounting for the actual latencies of the gates.
- **Timing Notations:** While Verilog allows for timing specifications (e.g., #5 for a 5ns delay), these are **only for simulation** and cannot be synthesized into physical hardware.

\--------------------------------------------------------------------------------

**Sequential Logic and Memory**

Sequential circuits require storage elements (flip-flops or latches) and are generally triggered by a clock signal.

**The always Block**

The always block is the primary construct for describing sequential logic.

- **Sensitivity List:** Defines the events (e.g., posedge clock) that trigger the execution of the block.
- **The** reg **Type:** Any signal assigned within an always block must be declared as a reg. However, a reg does not always synthesize into a physical register; it may become combinational logic if the output is continuously updated in all possible conditions.

**Blocking vs. Non-Blocking Assignments**

- **Non-Blocking (**<=**):** Used for **sequential logic**. All assignments are evaluated simultaneously and take effect at the end of the block, mimicking the concurrent nature of hardware.
- **Blocking (**\=**):** Used for **combinational logic**. Assignments happen sequentially, similar to traditional software programming.

**Latches and Resets**

- **Unintentional Latches:** If a signal in a combinational always block is not assigned a value in every possible branch (e.g., a missing else or default case), the synthesis tool will create a latch to "remember" the old value. This is often a design error.
- **Resets:** Systems use either **synchronous resets** (sampled at the clock edge) or **asynchronous resets** (independent of the clock, prioritized over other inputs).

\--------------------------------------------------------------------------------

**Finite State Machine (FSM) Implementation**

FSMs are implemented in Verilog by separating the design into three distinct parts:

- **State Registers:** Sequential logic (usually an always block with non-blocking assignments) that updates the current state on the clock edge.
- **Next State Logic:** Combinational logic (often a case statement) that determines the next state based on the current state and inputs.
- **Output Logic:** Combinational logic that defines the output based on the current state (Moore machine) or current state and inputs (Mealy machine).

The use of parameter to name states (e.g., parameter S0 = 2'b00) is highly recommended for code readability and maintainability.

\--------------------------------------------------------------------------------

**Design Trade-offs and Timing Preview**

Digital design is a balance of competing metrics:

- **Area:** Proportional to the cost of the device.
- **Speed/Throughput:** Determining how fast a circuit can operate.
- **Power/Energy:** Critical for mobile devices and high-performance cooling.
- **Design Time:** The "Time to Market" is a vital economic factor.

A design that is logically correct may still fail due to timing issues. Future analysis must account for **propagation delay** (), **contamination delay** (), and **setup/hold times** to ensure a circuit functions reliably in the real world.

**Lecture 06**

**Digital Design and Computer Architecture: Timing and Verification**

Key takeaways include:

- **The Reality of Delay:** All circuit outputs are delayed from inputs due to the time required for transistors to switch and for capacitors to charge or discharge. These delays are influenced by environmental factors (temperature, voltage), physical aging, and specific input vectors.
- **Path Constraints:** Designers must manage two critical boundaries: **Propagation Delay** (), which defines the longest/critical path and determines the maximum clock frequency, and **Contamination Delay** (), which defines the shortest path and is essential for preventing hold-time violations.
- **Sequential Reliability:** Robust sequential operation requires data to be stable during a specific "aperture time" around the clock edge, defined by **Setup Time** () and **Hold Time** ().
- **The Verification Burden:** Functional and timing verification represent approximately 70% of the design time for modern processors. Because brute-force testing is mathematically infeasible for complex circuits (e.g., a 32-bit adder), designers rely on automated testbenches and "Golden Models" to ensure correctness.

\--------------------------------------------------------------------------------

**I. Combinational Circuit Timing**

**1\. Fundamental Drivers of Delay**

In physical hardware, outputs do not change immediately with inputs. Delay is primarily caused by:

- **RC Delay:** Transistors act as resistors when active, and all wires and transistors possess parasitic capacitance. Charging and discharging these capacitors takes finite time.
- **Environmental Factors:** Supply voltage and operating temperature significantly affect latency. Higher voltage generally decreases latency, while higher temperatures increase it.
- **Aging:** As circuits are used over time, transistor performance can degrade, leading to increased latency.
- **Input Specifics:** Different input vectors may trigger different physical paths through a gate (e.g., parallel vs. series transistors in NAND logic), resulting in varied delay profiles.

**2\. Timing Definitions**

| **Term**                   | **Definition**                                                                     | **Impact**                                        |
| -------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------- |
| **Contamination Delay ()** | The minimum time until an output _starts_ to change following an input transition. | Crucial for hold-time stability.                  |
| **Propagation Delay ()**   | The maximum time until an output _finishes_ changing and becomes stable.           | Determines the "Critical Path" and max frequency. |

**3\. Glitches and Hazards**

A glitch occurs when a single input transition causes multiple output transitions before the circuit settles.

- **Cause:** Glitches typically arise when there are multiple paths (one fast, one slow) to drive a single output.
- **Management:** While glitches consume unnecessary dynamic power, they are often ignored if the system only cares about the steady-state output. They can be eliminated using redundant logic (e.g., via Karnaugh maps), though this increases area and power consumption.

\--------------------------------------------------------------------------------

**II. Sequential Circuit Timing**

**1\. Flip-Flop Timing Requirements**

For a flip-flop to sample data reliably, the input must be stable during the **Aperture Time**. Failure to meet these requirements can lead to **Meta-stability**, where the output remains in an indeterminate state between logic 0 and 1 before eventually settling non-deterministically.

- **Setup Time ():** The required stable period _before_ the clock edge.
- **Hold Time ():** The required stable period _after_ the clock edge.
- **Clock-to-Q Delays:** Similar to combinational gates, flip-flops have (contamination) and (propagation) delays representing the time from the clock edge to a change in the output .

**2\. System Timing Constraints**

To ensure a circuit functions correctly at a specific clock period (), two constraints must be met:

Setup Time Constraint (Max Delay)

The clock period must be long enough to allow the signal to propagate through the registers and combinational logic before the next setup window begins.

- **Equation:**
- **Fixing Violations:** If the setup time is violated, the designer can **decrease the clock frequency** (increase ).

Hold Time Constraint (Min Delay)

The signal must not change so fast that it reaches the next register before the current hold time window closes.

- **Equation:**
- **Fixing Violations:** This constraint is **independent of the clock frequency**. If violated, the designer must artificially increase the path delay, often by adding buffers.

**3\. Clock Skew**

Clock signals do not reach all parts of a chip simultaneously due to differing wire lengths and paths. This time difference is known as **Clock Skew** ().

- **Impact on Setup:** Effectively increases the required period () because the destination register might receive the clock early.
- **Impact on Hold:** Effectively increases the required minimum delay because the source register might receive the clock early, starting the signal transition too soon.

\--------------------------------------------------------------------------------

**III. Circuit Verification**

Verification ensures that a design is both logically correct and meets timing requirements. It is categorized into functional and timing verification.

**1\. Functional Verification Methodologies**

Functional verification ignores physical timing to focus on logical output.

- **Simple Testbench:** Manual generation of inputs and manual checking of outputs (not scalable).
- **Self-Checking Testbench:** Manual input generation with automated output comparison against hardcoded values.
- **Test Vector File:** Reading input/output pairs from an external file to simplify the testbench logic.
- **Automatic Testbench (Golden Model):** The "Golden Model" is a high-level, bug-free abstraction of the circuit. The testbench generates patterns (random or sequential) and compares the output of the Device Under Test (DUT) against the Golden Model.

**2\. Timing Verification**

This process ensures the physical implementation meets all and constraints.

- **Tools:** Designers use Static Timing Analysis (STA) tools or circuit-level simulators like Spice.
- **Reports:** Tools generate timing summaries identifying the worst-case delay paths.
- **Remediation:** If timing fails, designers may need to simplify logic, split long combinational paths by adding registers (pipelining), or re-run placement and routing with different optimization parameters.

\--------------------------------------------------------------------------------

**IV. Design Principles for High Performance**

To optimize digital systems, designers follow three core principles:

- **Critical Path Design:** Focus on minimizing the maximum logic delay to maximize the operating frequency.
- **Balanced Design:** Distribute logic delays evenly between registers. A single excessively long combinational path will limit the clock speed for the entire system, even if other paths are fast.
- **Optimize for the Common Case ("Bread and Butter"):** Prioritize the performance of operations that occur most frequently, ensuring that rare "corner cases" do not dictate the overall system efficiency.