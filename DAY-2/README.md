# Day 2 – Exploring RISC-V ABI and Introduction to Processor Verification

## Overview

The second day of training focused on understanding the Application Binary Interface (ABI) and how software components communicate with one another at the processor level.

The session explored RISC-V register conventions, memory addressing, instruction encoding, and the integration of C programs with assembly language routines.

Practical implementation was carried out using GitHub Codespaces, the RISC-V GNU toolchain, and the Spike simulator. The session also introduced the basic concepts of functional verification and the differences between instruction-level simulation and hardware verification.

---

## 1. Understanding the Application Binary Interface (ABI)

### 1.1 Relationship Between API, ABI, ISA and RTL

The Application Binary Interface (ABI) defines a common set of rules that allow separately compiled software components to communicate and operate correctly.

It specifies how functions receive parameters, return results, use processor registers, manage stack memory, and represent data.

API, ABI, ISA, and RTL operate at different abstraction levels within a computing system.

| Concept | Main Responsibility |
|---|---|
| API | Defines how software developers access functions and libraries at the source-code level |
| ABI | Establishes binary-level compatibility between compiled software components |
| ISA | Defines the instructions and architectural features supported by a processor |
| RTL | Represents the functionality and internal behavior of digital hardware |

An operating system also provides a system-call ABI that allows application programs to request services from the kernel. This is separate from the standard function-calling convention.

In simple terms, the ISA defines what operations the processor supports, while the ABI establishes how software uses those operations consistently.

### 1.2 RISC-V Register Organization and Memory Layout

The RV64I architecture provides 32 general-purpose integer registers, identified as x0 through x31.

Each register stores 64 bits of information, meaning the architecture has an XLEN value of 64.

One special register is x0, which always contains zero. Data is transferred between processor registers and memory through load and store instructions.

The supported data sizes are:

| Data Unit | Number of Bits | Number of Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

RISC-V uses a byte-addressable memory system, where every individual byte has a unique memory address. Larger values occupy multiple consecutive memory locations.

**Example of a 64-bit load instruction:**

```asm
ld x8, 16(x23)
```

The instruction can be understood as follows:

- `ld` – Reads a 64-bit doubleword from memory.
- `x8` – Destination register where the loaded value is stored.
- `x23` – Base register containing the starting memory address.
- `16` – Signed byte offset added to the base address.

If the value in x23 is zero, the effective memory address becomes 16.

Since the instruction loads a doubleword, the processor reads eight consecutive bytes, covering addresses 16 through 23.

In little-endian memory organization, the least significant byte of a value is stored at the lowest memory address.

For an array containing 64-bit elements, the address of an element can be calculated using:

\[
Address = BaseAddress + (8 \times i)
\]

Here, `i` represents the zero-based array index.

Therefore, an offset of 16 bytes refers to the third element of a 64-bit integer array.

The zero base address in this example is only for explanation; an actual application must access a valid memory location.

### 1.3 Performing Load, Arithmetic and Store Operations

RISC-V follows the load-store architecture principle. This means that arithmetic calculations are normally performed on register contents rather than directly on memory operands.

Consider the following instruction sequence:

```asm
ld  x8, 16(x23)
add x8, x24, x8
sd  x8, 8(x23)
```

The processor performs the following operations:

1. **Load:** The `ld` instruction reads a 64-bit value from the memory location calculated using x23 and the offset 16.
2. **Addition:** The `add` instruction combines the loaded value with the contents of x24 and stores the result in x8.
3. **Store:** The `sd` instruction writes the calculated result into memory at the address x23 + 8.

The instructions belong to different encoding formats:

| Instruction | Format | Function |
|---|---|---|
| `ld` | I-type | Reads a 64-bit value from memory |
| `add` | R-type | Adds two register operands modulo \(2^{64}\) |
| `sd` | S-type | Writes a 64-bit value into memory |

### 1.4 Understanding RISC-V Instruction Encoding

The base RV64I instructions discussed during the session use a 32-bit instruction format, even though the processor contains 64-bit integer registers.

Different instruction formats are used depending on the operation.

| Format | Bits 31–25 | Bits 24–20 | Bits 19–15 | Bits 14–12 | Bits 11–7 | Bits 6–0 |
|---|---|---|---|---|---|---|
| R-type | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I-type | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S-type | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |

The purpose of each format is:

- **I-type:** Uses a 12-bit immediate field and is commonly used for load and immediate arithmetic instructions.
- **R-type:** Contains two source registers and one destination register for arithmetic and logical operations.
- **S-type:** Uses two source registers and a split immediate field for store operations.

The opcode identifies the general instruction operation, while the function fields provide additional information to the processor's instruction decoder.

The encoding values for the instructions discussed are:

| Instruction | Opcode | funct3 | funct7 |
|---|---|---|---|
| `ld` | `0000011` | `011` | — |
| `add` | `0110011` | `000` | `0000000` |
| `sd` | `0100011` | `011` | — |

These encoding fields help determine the required register operations, ALU functionality, immediate generation, and memory access behavior.

### 1.5 RISC-V ABI Register Convention

The RISC-V ABI assigns standard names and responsibilities to the processor's 32 general-purpose registers.

These names are alternative identifiers for the same architectural registers rather than additional hardware registers.

| Register | ABI Name | Conventional Purpose | Preservation |
|---|---|---|---|
| x0 | zero | Constant zero | Immutable |
| x1 | ra | Return address | Caller-saved |
| x2 | sp | Stack pointer | Callee-saved |
| x3 | gp | Global pointer | Fixed / unallocatable |
| x4 | tp | Thread pointer | Fixed / unallocatable |
| x5–x7 | t0–t2 | Temporary registers | Caller-saved |
| x8 | s0/fp | Saved register / frame pointer | Callee-saved |
| x9 | s1 | Saved register | Callee-saved |
| x10–x11 | a0–a1 | Arguments and return values | Caller-saved |
| x12–x17 | a2–a7 | Function arguments | Caller-saved |
| x18–x27 | s2–s11 | Saved registers | Callee-saved |
| x28–x31 | t3–t6 | Temporary registers | Caller-saved |

Two important categories of registers are used by the function-calling convention:

**Caller-saved registers**

These registers can be modified by a called function. If the calling function needs their original values after the function returns, it must preserve them before making the call.

**Callee-saved registers**

When a function modifies these registers, it is responsible for restoring their previous values before returning control to the caller.

Another important ABI requirement concerns stack alignment.

Under the standard LP64 calling convention, the stack pointer must be aligned to a 16-byte boundary when a procedure is entered and must maintain that alignment during execution.

---

## 2. Practical Implementation – Integrating C and Assembly

### 2.1 Developing a Summation Algorithm Using Assembly

The practical exercise introduced the use of assembly language within a C-based application.

The objective was to calculate the sum of natural numbers beginning with 1 and ending with 9.

The mathematical expression is:

\[
S = \sum_{i=1}^{9} i
\]

Using the arithmetic progression formula:

\[
S = \frac{N(N+1)}{2}
\]

For N = 9:

\[
S = \frac{9 \times 10}{2} = 45
\]

A simple loop-based algorithm can solve this problem through the following steps:

1. Initialize the sum variable to zero.
2. Start the counter at 1.
3. Add the current counter value to the sum.
4. Increase the counter by one.
5. Repeat the process until the counter reaches 9.
6. Return or display the final calculated result.

This describes the algorithmic approach. The exact assembly implementation was not visible in the available lab screenshot.

### 2.2 Calling Assembly Functions from C

C programs can interact with assembly routines to perform operations that require low-level processor instructions.

In this approach, the C application handles the main program flow, while assembly code performs the required operations.

The RISC-V integer calling convention uses specific registers for passing parameters and returning results:

- `a0–a7`: Used to pass integer arguments to functions.
- `a0`: Normally stores a single integer return value.
- `ra`: Contains the return address for a conventional function call.

The interaction between the two programming languages can be represented as:

```text
          C Main Program
                |
                |
       Function Arguments
          (a0, a1, ...)
                |
                v
        Assembly Routine
                |
                |
         Return Result
              (a0)
                |
                v
          C Main Program
```

For the integration to work correctly, the C function declaration and the assembly function symbol must match.

The assembly routine must also follow the RISC-V ABI requirements. This includes maintaining the correct stack pointer and restoring any callee-saved registers that it modifies.

Two source files were used for this practical activity:

| Source File | Responsibility |
|---|---|
| `1to9_custom.c` | Contains the main C application |
| `load.S` | Contains the assembly routine called by the C program |

The `.S` extension indicates assembly source code that passes through the C preprocessor before being assembled.

### 2.3 Cross-Compilation and Linking

After creating the C and assembly source files, both were compiled and linked into a single RISC-V executable.

The following command was used:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
```

Explanation of the compiler arguments:

| Option | Description |
|---|---|
| `riscv64-unknown-elf-gcc` | RISC-V GNU compiler driver |
| `-Ofast` | Enables aggressive optimization |
| `-mabi=lp64` | Selects the LP64 application binary interface |
| `-march=rv64i` | Targets the RV64I base integer architecture |
| `-o 1to9_custom.o` | Specifies the generated output filename |

The compiler driver handles the C compilation, assembly processing, and linking stages to create the final executable.

Although the output filename ends in `.o`, the generated file is a linked executable because the compilation command does not contain the `-c` option.

### 2.4 Executing the Application in Spike

Once compilation and linking were completed, the generated application was executed using the Spike RISC-V simulator.

**Execution command:**

```bash
spike pk 1to9_custom.o
```

**Observed terminal output:**

```text
bbl loader
Sum of number from 1 to 9 is 45
```

The calculated result was 45, which matches the expected mathematical value.

This confirms that the combined C and assembly application executed successfully for the tested input.

### 2.5 Inspecting the Generated Executable

To examine the machine instructions produced by the compiler, the RISC-V version of GNU Objdump was used.

**Command:**

```bash
riscv64-unknown-elf-objdump -d 1to9_custom.o | less
```

The command performs the following operations:

- `riscv64-unknown-elf-objdump` launches the RISC-V disassembly utility.
- `-d` displays the executable's disassembled instruction sections.
- `1to9_custom.o` identifies the executable being inspected.
- `less` allows the assembly output to be viewed and navigated in the terminal.

Disassembly is useful for examining how the compiler translates high-level program statements into processor instructions.

It can help in studying:

- Function calls and return operations.
- Register allocation and usage.
- Arithmetic instructions.
- Conditional branches and loops.
- Memory access operations.

The available screenshot confirms that the disassembly command was executed. However, the complete instruction listing is not available, so no specific instruction sequence or register trace is claimed as an observed result.

---

## 3. Introduction to Processor Verification

### 3.1 Basic Functional Verification Using ISA Simulation

The Spike simulation used during the practical exercise provides an initial functional check of a RISC-V application.

The process starts with source code and continues through compilation, executable generation, simulation, and output comparison.

The overall workflow is:

```text
      C and Assembly Source
                |
                v
       RISC-V Compilation
                |
                v
          Linking Stage
                |
                v
       RISC-V ELF Executable
                |
                v
       Spike ISA Simulation
                |
                v
       Check Actual Output
                |
                v
       Compare with Expected
```

The summation application produced the following result:

| Test Case | Expected Value | Actual Value | Status |
|---|---:|---:|---|
| Sum of numbers from 1 to 9 | 45 | 45 | PASS |

Since the observed output matches the expected result, the application passed this particular functional test.

However, successfully executing one test case does not guarantee that every possible input or processor behavior has been verified.

### 3.2 Difference Between ISA Simulation and RTL Verification

Spike and RTL simulation are used for different purposes in processor development.

**ISA Simulation**

Spike models the architectural behavior of RISC-V instructions. It provides a software-based environment for running programs and checking their architectural results.

**RTL Simulation**

RTL simulation evaluates a specific hardware implementation described using a hardware description language.

It focuses on clock-dependent behavior, register updates, datapath operations, control signals, and other hardware-level functionality.

An ISA simulator can also be used as a reference model when verifying an RTL processor. The same application or instruction sequence can be executed on both platforms, and the resulting architectural states can be compared.

Important comparison points include:

- General-purpose register values.
- Memory read and write operations.
- Program counter updates.
- Instruction execution results.

For meaningful comparison, the RTL verification environment must support the executable's instruction set, memory map, and runtime requirements.

### 3.3 Different Levels of Processor Verification

Processor verification can be performed at multiple stages of the hardware development process.

| Verification Method | Main Objective |
|---|---|
| ISA Simulation | Checks instruction-level architectural behavior |
| RTL Simulation | Tests the functionality of the hardware implementation |
| Gate-Level Simulation | Evaluates the synthesized gate-level circuit |
| Static Timing Analysis (STA) | Checks timing constraints and circuit timing paths |

**Practical progress:** The available lab evidence demonstrates successful compilation, linking, and Spike execution of the C and assembly application. A separate RTL processor verification experiment is not shown in the supplied material and is therefore not listed as completed.

---

## 4. Tools and Technologies Used

The following tools were used during the Day 2 activities:

| Tool | Purpose |
|---|---|
| GitHub Codespaces | Provides the Linux-based coding and execution environment |
| RISC-V GNU GCC | Compiles and links C and assembly applications for RISC-V |
| RISC-V GNU Objdump | Displays the assembly representation of executable instructions |
| Spike Simulator | Provides instruction set simulation for RISC-V programs |
| Proxy Kernel (pk) | Supplies runtime support for simulated applications |
| GitHub | Used for maintaining source code and project documentation |

---

## 5. Learning Outcomes

The second day of training helped develop knowledge and practical understanding in the following areas:

- Identified the differences between API, ABI, ISA, and RTL.
- Studied the organization of general-purpose registers in RV64.
- Understood byte-addressable memory and base-plus-offset addressing.
- Explored byte, halfword, word, and doubleword data representations.
- Examined RISC-V load, store, and arithmetic instructions.
- Learned the structure of I-type, R-type, and S-type instruction formats.
- Understood the standard RISC-V ABI register naming convention.
- Studied argument passing and function return mechanisms.
- Learned the difference between caller-saved and callee-saved registers.
- Practiced combining C programs with assembly language routines.
- Used the RISC-V GNU toolchain to compile and link multiple source files.
- Executed the generated RISC-V application through Spike.
- Verified the summation program against its expected output.
- Explored the purpose of instruction-level functional verification.
- Understood the differences between ISA simulation, RTL simulation, and gate-level verification.

---

## 6. Conclusion

Day 2 provided a deeper understanding of how software interacts with processor architecture through the Application Binary Interface.

The session covered important concepts such as register conventions, memory organization, instruction encoding, function calling mechanisms, and stack management in the RV64 architecture.

The practical C and assembly integration exercise demonstrated how programs written in different languages can be compiled and linked into a single RISC-V executable. Running the application through Spike successfully produced the expected summation result of 45.

The introduction to verification also helped establish the distinction between software-level instruction simulation and hardware-level RTL verification.

Overall, the concepts learned during this session provide a foundation for further exploration of RISC-V assembly programming, processor architecture, ABI-compliant software development, and hardware verification methodologies.

---

## Acknowledgement

This documentation is based on the VSDIAT RISC-V Chip Design Training activities.

The theoretical concepts and learning material were provided through VLSI System Design (VSD). The practical coding, compilation, linking, simulation, and execution exercises were carried out using the GitHub Codespaces development environment.