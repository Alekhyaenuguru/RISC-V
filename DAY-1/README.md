# Day 1 – Introduction to RISC-V Architecture and GNU Toolchain

## Overview

The first day of the training program introduced the fundamentals of RISC-V architecture, Instruction Set Architecture (ISA), and the software toolchain used for RISC-V development.

The hands-on activities were carried out in GitHub Codespaces using RISC-V GCC, GNU utilities, and the Spike simulator.

The session covered the fundamentals of processor design, the connection between software and hardware, C program compilation, machine-level instructions, debugging techniques, and 64-bit integer representation.

---

## 1. Introduction to RISC-V Architecture

### 1.1 Basics of RISC-V

RISC-V is an open-source Instruction Set Architecture (ISA) designed around the Reduced Instruction Set Computer (RISC) concept.

An ISA acts as an interface between software and processor hardware. It specifies the instructions a processor can execute, its available registers, and the rules governing instruction execution.

RISC-V supports multiple architecture variants, such as RV32 and RV64. During this training, the main focus was on RV64I, the 64-bit base integer instruction set.

### 1.2 From ISA to Physical Hardware

The development of a processor involves several interconnected stages, starting from its instruction set definition and ending with the physical chip layout.

The major stages include:

1. **Instruction Set Architecture (ISA):** Establishes the instructions and operational behavior of the processor.
2. **Microarchitecture:** Defines the internal organization and execution mechanism of instructions.
3. **RTL Design:** Describes the digital hardware using languages such as Verilog or VHDL.
4. **Logic Synthesis:** Transforms the RTL description into a network of logic gates.
5. **Technology Mapping:** Converts the synthesized logic into standard cells available in a semiconductor library.
6. **Physical Design:** Carries out placement and routing to produce the final circuit layout.

RTL represents the functional behavior of hardware, whereas physical design determines how the circuit components are arranged and connected.

PicoRV32 was introduced during the session as an example of a RISC-V processor implemented using RTL, along with its corresponding physical design representation.

**Image 1 – RISC-V Architecture, RTL and Physical Implementation**

![RISC-V Architecture](images/riscv-architecture-rtl-layout.webp)

### 1.3 Different Layers of a Computer System

A computer system can be understood through three major layers:

- **Application Software:** Programs that allow users to perform specific activities.
- **System Software:** Operating systems and supporting programs responsible for managing system resources.
- **Hardware:** Physical electronic components that execute instructions and process information.

System software acts as an intermediary between applications and hardware by handling memory management, input/output operations, and other essential system functions.

**Image 2 – Interaction Between Application Software, System Software and Hardware**

![Software and Hardware](images/software-system-hardware.webp)

---

## 2. Understanding the C Compilation Process

Before a C program can run on a processor, its source code must pass through several transformation stages.

The compilation workflow consists of:

1. Preprocessing
2. Compilation
3. Assembly
4. Linking
5. Executable generation

The preprocessor handles directives and header files. Next, the compiler converts the processed source code into assembly instructions. The assembler translates those instructions into machine code, and the linker combines the required object files and libraries.

The overall compilation sequence is illustrated below:

```text
       C Source Program
              |
              v
        Preprocessor
              |
              v
           Compiler
              |
              v
        Assembly Code
              |
              v
          Assembler
              |
              v
          Object File
              |
              v
            Linker
              |
              v
        Executable File
```

---

## 3. Practical Implementation – Sum of Natural Numbers

### 3.1 Aim

The first coding exercise involved developing a C application to calculate the sum of natural numbers starting from 1 up to a number N entered by the user.

### 3.2 Source Code

```c
#include <stdio.h>

int main(void)
{
    int i, sum = 0, n;

    printf("Enter n value: ");
    scanf("%d", &n);

    for (i = 1; i <= n; i++)
    {
        sum = sum + i;
    }

    printf("Sum from 1 to %d is %d\n", n, sum);

    return 0;
}
```

### 3.3 Building and Running the Program

The source file was first compiled using the standard GCC compiler.

**Compilation command:**

```bash
gcc sum1ton.c -o sum1ton_result
```

**Execution command:**

```bash
./sum1ton_result
```

### 3.4 Result Verification

When the input was set to 12, the program generated the following result:

```text
Enter n value : 12
Sum from 1 to 12 is 78
```

The output was checked using the standard arithmetic progression formula:

\[
S = \frac{N(N+1)}{2}
\]

Substituting N = 12:

\[
S = \frac{12 \times 13}{2} = 78
\]

Therefore, the program produced the correct result.

**Image 3 – C Source Code Compilation and Host Execution**

![Sum Program](images/sum-program-host-run.webp)

---

## 4. Compiling and Running Applications on RISC-V

### 4.1 Cross Compilation with RISC-V GCC

After testing the C application on the host machine, the next exercise was to generate an executable targeting the RISC-V architecture.

For this purpose, the RISC-V GNU cross compiler was used.

**Command:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

The purpose of each compiler argument is explained below:

| Compiler Option | Function |
|---|---|
| `riscv64-unknown-elf-gcc` | Invokes the RISC-V cross-compilation toolchain |
| `-Ofast` | Applies aggressive optimization techniques |
| `-mabi=lp64` | Specifies the LP64 application binary interface |
| `-march=rv64i` | Selects the RV64I instruction set |
| `-o sum1ton.o` | Defines the name of the generated output file |

**Note:** Even though the output filename has an `.o` extension, the command produces a linked executable because the `-c` option is not included.

### 4.2 Running the Executable Through Spike

Spike is a RISC-V instruction set simulator that provides an environment for executing programs designed for RISC-V processors.

The Proxy Kernel (pk) supplies the runtime support required by the application.

The following command was used:

```bash
spike pk sum1ton.o
```

### 4.3 Observed Execution

The simulator displayed the following output:

```text
bbl loader
Sum from 1 to 15 is 120
```

For an input of 15, the expected result is:

\[
S = \frac{15 \times 16}{2} = 120
\]

The simulator output agreed with the calculated value, confirming successful execution of the RISC-V program.

**Image 4 – Cross Compilation Using RISC-V GCC and Execution with Spike**

![RISC-V Compilation](images/riscv-cross-compile-spike.webp)

---

## 5. Examining Machine Instructions with GNU Objdump

### 5.1 Viewing the Disassembled Output

The GNU Objdump utility was used to inspect the instructions generated during compilation.

This tool converts the machine-level executable representation into assembly instructions, making it easier to understand how the processor executes a program.

**Command:**

```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

Here:

- `-d` displays the disassembled machine instructions.
- `less` provides a convenient way to navigate through the output.

The executable format was identified as:

```text
elf64-littleriscv
```

This identifies the file as a 64-bit little-endian RISC-V ELF executable.

Some of the instructions found during inspection were:

| Instruction | Purpose |
|---|---|
| `LUI` | Places an immediate value into the upper portion of a register |
| `ADDI` | Performs addition using an immediate operand |
| `LI` | Loads a constant value into a register |
| `SD` | Writes a 64-bit value to memory |
| `LD` | Reads a 64-bit value from memory |
| `JAL` | Transfers control and saves a return address |
| `RET` | Returns control to the calling function |

The generated assembly also demonstrated how the compiler uses immediate values and register operations to optimize program execution.

**Image 5 – Disassembled RISC-V Instructions Using GNU Objdump**

![Objdump Disassembly](images/riscv-objdump-disassembly.webp)

### 5.2 Detailed Study of the LUI Instruction

LUI, or Load Upper Immediate, is a U-type instruction available in the RISC-V instruction set.

Its primary purpose is to place a 20-bit immediate value into the upper bits of the destination register. The lower 12 bits are filled with zeros, and in RV64, the resulting value is sign-extended.

The U-type instruction format is divided into the following fields:

| Bit Range | Description |
|---|---|
| 31–12 | Immediate field |
| 11–7 | Destination register (`rd`) |
| 6–0 | Opcode |

Consider the following instruction sequence:

```asm
lui  a0, 0x21
addi a0, a0, 384
```

**Step 1:** The LUI instruction places the immediate value in the upper portion of register `a0`.

```text
0x21000
```

**Step 2:** The ADDI instruction adds decimal 384, which is hexadecimal `0x180`.

```text
0x21000 + 0x180
```

**Final value:**

```text
0x21180
```

In the inspected disassembly, this address corresponds to the format-string address supplied to the `printf` function.

**Image 6 – Structure and Working Principle of the LUI Instruction**

![LUI Instruction](images/lui-instruction-format.webp)

---

## 6. Interactive Debugging with the Spike Simulator

Spike also provides a debugging interface that makes it possible to execute a program instruction by instruction and observe the internal processor register values.

This exercise helped in understanding how instructions modify registers during execution.

### 6.1 Launching the Debugger

The simulator was started in interactive debugging mode using:

```bash
spike -d pk sum1ton.o
```

### 6.2 Commands Used During Debugging

The following commands were entered into the Spike debugging console:

```text
until pc 0 100b0
reg 0 a0
reg 0 a1
reg 0 a2
reg 0 sp
```

The commands perform the following operations:

- `until pc` – Continues execution until the specified program counter value is reached.
- `reg 0 a0` – Displays the contents of register `a0`.
- `reg 0 a1` – Reads the current value of register `a1`.
- `reg 0 a2` – Displays the contents of register `a2`.
- `reg 0 sp` – Shows the current stack pointer value.

By pressing Enter, execution can be advanced one instruction at a time.

### 6.3 Register Observation

The following register values were recorded during the debugging exercise:

| Register | Initial Observation | Later Observation |
|---|---|---|
| `a0` | `0x1` | `0x21180` |
| `a1` | `0x7f7e9b58` | `0xf` |
| `a2` | `0x0` | `0x78` |
| `sp` | `0x7f7e9b50` | `0x7f7e9b40` |

After the relevant instructions executed, the argument registers contained the format-string address, the input value 15, and the calculated result 120.

The stack pointer also moved downward by 16 bytes, indicating that space had been reserved for the function's stack frame.

**Image 7 – Step-by-Step Execution and Register Monitoring in Spike**

![Spike Debugging](images/spike-register-debug.webp)

---

## 7. Understanding 64-bit Integer Representation

### 7.1 Basic Data Units in RV64

The RV64 architecture uses 64-bit general-purpose integer registers.

The commonly used data sizes are:

| Data Type | Bit Width | Size in Bytes |
|---|---:|---:|
| Byte | 8 | 1 |
| Halfword | 16 | 2 |
| Word | 32 | 4 |
| Doubleword | 64 | 8 |

For RV64, the value of XLEN is 64. This means that the general-purpose integer registers have a width of 64 bits.

### 7.2 Representation of Unsigned Integers

An unsigned integer containing N bits can represent non-negative values within the following range:

\[
0 \text{ to } (2^N - 1)
\]

For a 64-bit unsigned integer, the maximum possible value is:

```text
18446744073709551615
```

Its hexadecimal representation is:

```text
0xFFFFFFFFFFFFFFFF
```

### 7.3 Representation of Signed Integers

RISC-V uses the two's-complement method for representing signed integer values.

For an N-bit signed integer, the representable range is:

```text
-2^(N-1) to 2^(N-1)-1
```

For a 64-bit signed integer, the limits are:

| Integer Category | Decimal Representation | Hexadecimal Representation |
|---|---:|---|
| Maximum Positive | 9223372036854775807 | `0x7FFFFFFFFFFFFFFF` |
| Minimum Negative | -9223372036854775808 | `0x8000000000000000` |
| Negative One | -1 | `0xFFFFFFFFFFFFFFFF` |

Two's-complement representation allows the processor to use the same basic addition hardware for both signed and unsigned arithmetic operations.

**Image 8 – RV64 Integer Arithmetic and 64-bit Data Representation**

![RV64 Integer Basics](images/rv64-integer-basics.webp)

### 7.4 Practical Verification of Integer Boundaries

To understand the limits of 64-bit integers, separate C programs were developed for signed and unsigned integer types.

Both applications were compiled for the RV64 architecture and executed through the Spike simulator.

**Unsigned integer program:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o
```

**Signed integer program:**

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c
spike pk signedHighest.o
```

The execution results demonstrated the following integer boundaries:

| Data Type | Boundary | Result |
|---|---|---:|
| `unsigned long long int` | Maximum | 18446744073709551615 |
| `signed long long int` | Maximum | 9223372036854775807 |
| `signed long long int` | Minimum | -9223372036854775808 |

These results confirmed the expected range of signed and unsigned 64-bit integer values.

**Image 9 – Verification of Signed and Unsigned 64-bit Integer Limits**

![Integer Limits](images/rv64-integer-limits-output.webp)

---

## 8. Development Tools and Technologies

The following tools and utilities were used throughout the first day of training:

| Tool | Application |
|---|---|
| GitHub Codespaces | Cloud-based Linux development environment |
| GCC | Compilation of standard C programs |
| RISC-V GNU GCC | Cross-compilation for RISC-V processors |
| Spike Simulator | Execution and debugging of RISC-V applications |
| Proxy Kernel (pk) | Runtime environment for simulated applications |
| GNU Objdump | Inspection of compiled machine instructions |
| Vim | Editing and modifying source code |

---

## 9. Key Learning Outcomes

The practical and theoretical activities completed on Day 1 provided experience in the following areas:

- Studied the basic concepts and architecture of RISC-V ISA.
- Explored the connection between ISA, microarchitecture, RTL design, and physical implementation.
- Understood the different stages involved in compiling a C program.
- Created, compiled, and executed a C application using GCC.
- Performed cross-compilation for the RV64I architecture.
- Executed RISC-V programs using the Spike simulator and Proxy Kernel.
- Analyzed assembly instructions generated by the compiler using GNU Objdump.
- Examined the instruction format and operation of the LUI instruction.
- Practiced interactive debugging and register inspection using Spike.
- Learned how signed and unsigned integers are represented in a 64-bit processor.
- Verified the maximum and minimum values supported by 64-bit integer data types.

---

## 10. Final Summary

Day 1 established the fundamental knowledge required to begin working with RISC-V processor architecture and its associated software development environment.

The practical sessions provided an opportunity to move beyond theoretical concepts by writing C programs, compiling them for different targets, executing RISC-V applications through simulation, and inspecting their machine-level instructions.

Working with Spike and GNU Objdump also provided a better understanding of register operations, instruction execution, and debugging at the processor level.

Additionally, the exercises involving signed and unsigned integer values helped strengthen the understanding of 64-bit data representation in the RV64 architecture.

Overall, the first day provided a useful foundation for exploring advanced RISC-V concepts, assembly programming, application binary interfaces, processor verification, and hardware design in the upcoming sessions.

---

## Acknowledgement

I would like to acknowledge the VLSI System Design (VSD) training program for providing the learning material and technical guidance used during these activities.

The architectural concepts and illustrations were introduced through the training resources, while the coding exercises, compilation steps, simulation results, and debugging observations were carried out and documented using GitHub Codespaces.