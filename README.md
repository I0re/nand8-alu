
# 8-Bit NAND-Only ALU — Gate-Level Design

An 8-bit Arithmetic Logic Unit (ALU) designed and implemented in [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution), using exclusively **2-input NAND gates** as the fundamental building block.

The project demonstrates how an entire digital logic system can be constructed from a single primitive gate type. Starting with a NAND gate, custom logic gates are designed and reused to build multiplexers, arithmetic circuits, a barrel shifter, and a complete 8-bit ALU.

## Features

- **Single primitive gate:** Entire design uses only 2-input NAND gates.
- **Custom logic gates:** NOT, AND, OR, NOR, XOR, and XNOR constructed from NAND gates and reused custom components.
- **8-bit arithmetic unit:** Ripple-carry adder and subtractor using two's complement.
- **Logic unit:** Bitwise AND, OR, XOR, and NOT operations.
- **Barrel shifter:** Logical left and right shifting.
- **Flag generation:** Carry, Zero, Negative, and Overflow flags.
- **Custom multiplexers:** 2-to-1 and 8-to-1 multiplexers built from NAND-based logic.
- **Modular design:** Reusable custom components constructed hierarchically in Logisim Evolution.

## ALU Architecture

![8-Bit ALU Overview](docs/images/alu-overview.png)

The ALU consists of four primary functional units:

1. **Arithmetic Unit** — Performs 8-bit addition and subtraction using a ripple-carry architecture.
2. **Logic Unit** — Performs bitwise logical operations.
3. **Shift Unit** — Performs logical left and right barrel shifting.
4. **Flag Unit** — Generates status flags based on the arithmetic operation and result.

The outputs of the functional units are connected to a result multiplexer, which selects the appropriate output based on the operation control inputs.

## Functional Units

### 1. Arithmetic Unit — Adder/Subtractor

![8-Bit Arithmetic Unit](docs/images/8-bit-arithmetic-unit.png)

The arithmetic unit implements an 8-bit ripple-carry adder/subtractor using custom NAND-based logic gates.

**Design characteristics:**
- Eight full-adder stages connected in a ripple-carry configuration.
- Each full-adder stage is constructed from reusable NAND-based logic components.
- Addition is performed using binary addition.
- Subtraction is performed using two's complement.

Subtraction uses the relationship:

\[
A-B=A+\overline{B}+1
\]

The operation control determines whether the second operand is inverted and whether the initial carry-in is set to 1.

#### 1-Bit Full Adder

![1-Bit Full Adder](docs/images/1-bit-full-adder.png)

The 1-bit full adder is the fundamental building block of the 8-bit arithmetic unit. Eight instances are connected together to form the complete ripple-carry architecture.

### 2. Logic Unit

![Logic Unit](docs/images/logic-unit.png)

The logic unit performs bitwise operations on the two 8-bit input operands.

Supported operations:

| Operation | Description |
|---|---|
| AND | Bitwise AND |
| OR | Bitwise OR |
| XOR | Bitwise exclusive OR |
| NOT | Bitwise inversion |

Each operation uses custom NAND-based logic gates rather than Logisim's built-in logic components.

### 3. Barrel Shifter

The barrel shifter performs logical shifting operations on the 8-bit input.

![Barrel Shifter Overview](docs/images/barrel-shifter-shift-unit/shift-unit-overview.png)

**Supported operations:**
- Logical left shift.
- Logical right shift.

#### Shift Left Unit

![Shift Left Unit](docs/images/barrel-shifter-shift-unit/shift-left-unit.png)

#### Shift Right Unit

![Shift Right Unit](docs/images/barrel-shifter-shift-unit/shift-right-unit.png)

The shift unit uses custom NAND-based multiplexers to select and route shifted bit values.

### 4. Flag Generation Unit

![Flag Generation](docs/images/flag-generation.png)

The flag unit generates four status flags based on the ALU result and arithmetic operation.

| Flag | Description |
|---|---|
| Carry (C) | Carry-out from the most significant arithmetic stage. |
| Zero (Z) | Set when all eight result bits are zero. |
| Negative (N) | Represents the most significant bit of the result (bit 7). |
| Overflow (V) | Indicates signed arithmetic overflow. |

**Flag logic:**

- **Zero:** NOR of all eight result bits.
- **Negative:** Equal to result bit 7.
- **Carry:** Carry-out from the most significant full-adder stage.
- **Overflow:** XOR of the carry-in and carry-out of the most significant full-adder stage.

For subtraction, using the standard two's-complement adder convention, carry-out = 1 indicates no borrow.

## Custom NAND-Based Logic Gates

The foundation of the entire project is a single 2-input NAND gate.

Rather than using Logisim's built-in AND, OR, NOT, NOR, XOR, or XNOR gates, each gate is constructed manually using NAND gates and previously developed custom components.

The custom gates are designed hierarchically, allowing previously implemented gates to be reused as building blocks for more complex logic.

### 1-Bit Logic Gates

#### NOT Gate

![1-Bit NOT Gate](docs/images/gates/1-bit/1-bit-NOT.png)

The NOT gate is constructed by connecting both inputs of a NAND gate to the same signal.

\[
\text{NOT}(A)=\text{NAND}(A,A)
\]

#### AND Gate

![1-Bit AND Gate](docs/images/gates/1-bit/1-bit-AND.png)

The AND gate is constructed by inverting the output of a NAND gate using the custom NOT gate.

#### OR Gate

![1-Bit OR Gate](docs/images/gates/1-bit/1-bit-OR.png)

The OR gate is constructed using De Morgan's law, combining custom NOT gates with a NAND gate.

#### NOR Gate

![1-Bit NOR Gate](docs/images/gates/1-bit/1-bit-NOR.png)

The NOR gate is constructed by inverting the output of the custom OR gate.

#### XOR Gate

![1-Bit XOR Gate](docs/images/gates/1-bit/1-bit-XOR.png)

The XOR gate is constructed using NAND-based logic and reusable custom gates.

#### XNOR Gate

![1-Bit XNOR Gate](docs/images/gates/1-bit/1-bit-XNOR.png)

The XNOR gate is constructed by inverting the output of the custom XOR gate.

#### 8-Input NOR

![1-Bit 8-Input NOR](docs/images/gates/1-bit/1-bit-8-input-NOR.png)

An 8-input NOR implementation used to combine multiple signals into a single NOR output.

### 8-Bit Logic Gates

The custom 1-bit gates are extended to operate on 8-bit buses, allowing the same NAND-based logic to be reused throughout the ALU.

#### 8-Bit AND

![8-Bit AND](docs/images/gates/8-bit/8-bit-AND.png)

#### 8-Bit OR

![8-Bit OR](docs/images/gates/8-bit/8-bit-OR.png)

#### 8-Bit NOT

![8-Bit NOT](docs/images/gates/8-bit/8-bit-NOT.png)

#### 8-Bit XOR

![8-Bit XOR](docs/images/gates/8-bit/8-bit-XOR.png)

## NAND-Based Multiplexers

Multiplexers are used throughout the ALU to select between inputs, intermediate results, and functional unit outputs.

All multiplexers are constructed using the custom NAND-based logic gates.

### 1-Bit Multiplexers

#### 2-to-1 Multiplexer

![1-Bit 2-to-1 Multiplexer](docs/images/multiplexers/1-bit/1-bit-multiplexer-2-to-1.png)

#### 8-to-1 Multiplexer

![1-Bit 8-to-1 Multiplexer](docs/images/multiplexers/1-bit/1-bit-multiplexer-8-to-1.png)

### 8-Bit Multiplexers

#### 2-to-1 Multiplexer

![8-Bit 2-to-1 Multiplexer](docs/images/multiplexers/8-bit/8-bit-multiplexer-2-to-1.png)

#### 8-to-1 Multiplexer

![8-Bit 8-to-1 Multiplexer](docs/images/multiplexers/8-bit/8-bit-multiplexer-8-to-1.png)

### Result Multiplexer

![Result Multiplexer](docs/images/multiplexers/8-bit/result-multiplexer.png)

The result multiplexer selects the appropriate output from the ALU's functional units and routes it to the final 8-bit result.

## NAND-Only Design Principles

The entire project follows a hierarchical design approach:

1. **Primitive Gate:** Start with a single 2-input NAND gate.
2. **Fundamental Gates:** Construct NOT and AND gates using NAND gates.
3. **Derived Gates:** Construct OR, NOR, XOR, and XNOR using NAND gates and previously developed custom gates.
4. **Reusable Components:** Use the custom gates to construct multiplexers, full adders, and other circuit components.
5. **Functional Units:** Combine the reusable components to build the arithmetic, logic, shift, and flag units.
6. **Complete ALU:** Integrate all functional units into a single 8-bit ALU.

This approach demonstrates the universality of the NAND gate and how complex digital systems can be implemented entirely from one primitive logic gate.

## Testing

The ALU can be tested using directed input combinations covering arithmetic, logical, shifting, and flag-generation operations.

Example test cases:

| Operation | A | B | Expected Result |
|---|---|---|---|
| ADD | `0x00` | `0x00` | `0x00` |
| ADD | `0xFF` | `0x01` | `0x00` |
| ADD | `0x7F` | `0x01` | `0x80` |
| SUB | `0x03` | `0x05` | `0xFE` |
| XOR | `0xAA` | `0xAA` | `0x00` |

Additional testing will cover carry, zero, negative, and overflow conditions, as well as left and right shift operations.

## How to Run

1. Install [Logisim Evolution](https://github.com/logisim-evolution/logisim-evolution).
2. Clone or download this repository.
3. Open `alu.circ` in Logisim Evolution.
4. Interact with the circuit inputs and operation selectors.
5. Observe the selected 8-bit result and generated status flags.

## Tools

- **Logisim Evolution** — Circuit design and digital logic simulation.
- **2-Input NAND Gates** — The only primitive logic gate used throughout the design.
- **Digital Logic Design** — Boolean algebra, arithmetic circuits, multiplexing, and combinational logic.
