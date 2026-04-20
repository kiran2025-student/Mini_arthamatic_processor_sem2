# 🧮 Mini Arithmetic Processor

> A combinational logic-based digital circuit capable of binary addition, magnitude comparison, and maximum value selection — built using standard TTL ICs.

**Department of Electronics & Communication Engineering**  
**Marwadi University | B.Tech Semester 2 | Academic Year 2025–26**

**Team Members:**
| Name | Enrollment No. |
|------|----------------|
| B. Siril | 92500111080 |
| J. Usha Kiran | 92500111027 |
| Y. Dhanvir | 92500111056 |
| P. Praveen | 92500111043 |

---

## 📌 Table of Contents
- [Project Description](#-project-description)
- [Objectives](#-objectives)
- [Block Diagram](#-block-diagram)
- [Electronic Components Required](#-electronic-components-required)
- [Component Connections](#-component-connections)
- [Working Principle](#-working-principle)
- [Observations & Results](#-observations--results)
- [Applications](#-applications)
- [Advantages & Limitations](#-advantages--limitations)
- [Future Scope](#-future-scope)
- [References](#-references)

---

## 📖 Project Description

The **Mini Arithmetic Processor** is a hardware-level digital system designed using combinational logic circuits. It performs three fundamental digital operations:

1. **Binary Addition** — Computes the sum of two 4-bit binary inputs A and B, including a carry-out bit.
2. **Magnitude Comparison** — Evaluates A vs B and asserts one of three flags: `A > B`, `A = B`, or `A < B`.
3. **Maximum Value Selection** — Uses a multiplexer to route the larger of the two inputs to the output based on comparator results.

The system is entirely **combinational** — no clock, no sequential elements, no memory. Outputs respond immediately to input changes, subject only to gate propagation delay. This project serves as a practical demonstration of **Boolean algebra**, **gate-level circuit design**, and **modular hardware architecture** — concepts that form the foundation of Arithmetic Logic Units (ALUs) in modern CPUs.

---

## 🎯 Objectives

- Design a combinational logic circuit capable of binary addition, comparison, and maximum value selection.
- Implement and verify the arithmetic processor using standard TTL logic gate ICs and comparator/adder ICs.
- Demonstrate basic digital processing and decision-making operations **without** sequential or clocked circuits.

---

## 🗂 Block Diagram

```
        ┌─────────────┐
        │  INPUT BLOCK │
        │   A[3:0]     │
        │   B[3:0]     │
        └──────┬───────┘
               │
       ┌───────▼────────────┐
       │  ARITHMETIC &       │
       │  COMPARISON BLOCK   │
       │  ┌──────────────┐  │
       │  │  4-bit Adder  │  │──────► SUM [3:0] + CARRY
       │  │   (IC 7483)   │  │
       │  └──────────────┘  │
       │  ┌──────────────┐  │
       │  │  Comparator   │  │──────► A>B / A=B / A<B
       │  │   (IC 7485)   │  │
       │  └──────────────┘  │
       └────────────────────┘
               │
       ┌───────▼──────────┐
       │   OUTPUT BLOCK    │
       │  LED Indicators   │
       └───────────────────┘
```

---

## 🔧 Electronic Components Required

### ICs (Integrated Circuits)

| IC Number | Function | Quantity |
|-----------|----------|----------|
| **IC 7483** | 4-bit Binary Full Adder | 1 |
| **IC 7485** | 4-bit Magnitude Comparator | 1 |
| **IC 7486** | Quad 2-input XOR Gate | 1 |
| **IC 7408** | Quad 2-input AND Gate | 1 |
| **IC 7432** | Quad 2-input OR Gate | 1 |
| **IC 7404** | Hex Inverter (NOT Gate) | 1 |

### Passive & Discrete Components

| Component | Specification | Quantity |
|-----------|---------------|----------|
| **LED Indicators** | Red/Green, 5mm | 8–10 |
| **Resistors** | 470Ω (current limiting for LEDs) | 8–10 |
| **DIP Switches** | 4-bit (for binary input A & B) | 2 |
| **Breadboard** | Standard 830-tie | 1–2 |
| **Connecting Wires** | Male-to-male jumper wires | ~40 |
| **Power Supply** | 5V DC regulated | 1 |

### Software Tools

| Tool | Purpose |
|------|---------|
| **Deeds** | Digital circuit simulation |
| **Multisim** | Circuit schematic and simulation |

---

## 🔌 Component Connections

### 1. IC 7483 — 4-bit Full Adder

| Pin | Name | Connection |
|-----|------|------------|
| 1 | A4 | Input bit A[3] |
| 3 | A3 | Input bit A[2] |
| 8 | A2 | Input bit A[1] |
| 10 | A1 | Input bit A[0] |
| 16 | B4 | Input bit B[3] |
| 4 | B3 | Input bit B[2] |
| 7 | B2 | Input bit B[1] |
| 11 | B1 | Input bit B[0] |
| 13 | C0 | GND (no carry-in for first adder) |
| 2 | S4 | Sum output bit [3] → LED |
| 15 | S3 | Sum output bit [2] → LED |
| 6 | S2 | Sum output bit [1] → LED |
| 9 | S1 | Sum output bit [0] → LED |
| 14 | C4 | Carry-out → LED |
| 5 | VCC | +5V |
| 12 | GND | Ground |

---

### 2. IC 7485 — 4-bit Magnitude Comparator

| Pin | Name | Connection |
|-----|------|------------|
| 15 | A3 | Input bit A[3] |
| 13 | A2 | Input bit A[2] |
| 12 | A1 | Input bit A[1] |
| 10 | A0 | Input bit A[0] |
| 14 | B3 | Input bit B[3] |
| 11 | B2 | Input bit B[2] |
| 9 | B1 | Input bit B[1] |
| 8 | B0 | Input bit B[0] |
| 4 | IAGB | Cascade input A>B → GND (0) |
| 3 | IAEB | Cascade input A=B → VCC (1) |
| 2 | IALB | Cascade input A<B → GND (0) |
| 5 | OA>B | Output: A > B → LED |
| 6 | OA=B | Output: A = B → LED |
| 7 | OA<B | Output: A < B → LED |
| 16 | VCC | +5V |
| 1 | GND | Ground |

> **Note:** For a standalone (non-cascaded) comparator, set cascade pins as: IAGB = 0, IAEB = 1, IALB = 0.

---

### 3. IC 7486 — Quad XOR Gate (used in comparator logic)

| Pin | Name | Connection |
|-----|------|------------|
| 1, 2 | 1A, 1B | First XOR input pair |
| 3 | 1Y | XOR output |
| 4, 5 | 2A, 2B | Second XOR input pair |
| 6 | 2Y | XOR output |
| 9, 10 | 3A, 3B | Third XOR input pair |
| 8 | 3Y | XOR output |
| 12, 13 | 4A, 4B | Fourth XOR input pair |
| 11 | 4Y | XOR output |
| 14 | VCC | +5V |
| 7 | GND | Ground |

---

### 4. IC 7408 — Quad AND Gate

| Pin | Name | Connection |
|-----|------|------------|
| 1, 2 | 1A, 1B | AND input pair 1 |
| 3 | 1Y | AND output |
| 4, 5 | 2A, 2B | AND input pair 2 |
| 6 | 2Y | AND output |
| 9, 10 | 3A, 3B | AND input pair 3 |
| 8 | 3Y | AND output |
| 12, 13 | 4A, 4B | AND input pair 4 |
| 11 | 4Y | AND output |
| 14 | VCC | +5V |
| 7 | GND | Ground |

---

### 5. IC 7432 — Quad OR Gate

| Pin | Name | Connection |
|-----|------|------------|
| 1, 2 | 1A, 1B | OR input pair 1 |
| 3 | 1Y | OR output |
| 4, 5 | 2A, 2B | OR input pair 2 |
| 6 | 2Y | OR output |
| 9, 10 | 3A, 3B | OR input pair 3 |
| 8 | 3Y | OR output |
| 12, 13 | 4A, 4B | OR input pair 4 |
| 11 | 4Y | OR output |
| 14 | VCC | +5V |
| 7 | GND | Ground |

---

### 6. IC 7404 — Hex Inverter (NOT Gate)

| Pin | Name | Connection |
|-----|------|------------|
| 1 | 1A | NOT input |
| 2 | 1Y | NOT output |
| 3 | 2A | NOT input |
| 4 | 2Y | NOT output |
| 5 | 3A | NOT input |
| 6 | 3Y | NOT output |
| 9 | 4A | NOT input |
| 8 | 4Y | NOT output |
| 11 | 5A | NOT input |
| 10 | 5Y | NOT output |
| 13 | 6A | NOT input |
| 12 | 6Y | NOT output |
| 14 | VCC | +5V |
| 7 | GND | Ground |

---

### 7. LED Connection (for all outputs)

```
IC Output Pin ──► 470Ω Resistor ──► LED Anode ──► LED Cathode ──► GND
```

Connect LEDs to the following output pins:
- **Adder outputs**: S1, S2, S3, S4 (sum bits) + C4 (carry)
- **Comparator outputs**: OA>B, OA=B, OA<B

---

### 8. Power Supply Connection

| Rail | Connection |
|------|------------|
| +5V (VCC) | Pin 14 of all ICs (7483 uses Pin 5) |
| GND | Pin 7 of all ICs (7483 uses Pin 12) |

> ⚠️ Always connect power **before** connecting inputs. Ensure all unused input pins are pulled HIGH or LOW (never left floating).

---

## ⚙️ Working Principle

1. **Addition**: Inputs A[3:0] and B[3:0] enter IC 7483. It computes `S = A + B` using ripple-carry logic, producing a 4-bit sum and 1 carry bit.

2. **Comparison**: The same inputs simultaneously enter IC 7485. It evaluates all three conditions (`A > B`, `A = B`, `A < B`) and asserts the corresponding output pin HIGH.

3. **Selection**: Based on the comparator output, the larger value can be routed via a multiplexer stage to the output LEDs.

4. All operations are **purely combinational** — outputs change instantaneously with inputs (within gate propagation delay ~10–20ns for TTL).

---

## 📊 Observations & Results

| Sr. No. | Input A | Input B | Output A+B | Comparator Result |
|---------|---------|---------|------------|-------------------|
| 1 | 1111 (15) | 1111 (15) | 11110 (30) | A = B |
| 2 | 0001 (1) | 1101 (13) | 01110 (14) | A < B |
| 3 | 1011 (11) | 0101 (5) | 10000 (16) | A > B |

✅ All results matched expected truth table values.

---

## 🛠 Applications

- **ALUs** in microprocessors and microcontrollers
- **Sorting networks** and priority encoders
- **Embedded systems** for sensor thresholding and real-time comparison
- **DSP systems** for max/min value detection

---

## ✅ Advantages & ⚠️ Limitations

### Advantages
- Purely combinational — no clock required
- Fast operation (output changes with input instantly)
- Low power consumption
- Modular and scalable design

### Limitations
- Ripple carry adder introduces propagation delay at higher bit widths
- No overflow detection in basic design
- Cannot perform subtraction, multiplication, or division without additional circuitry
- Increasing bit width significantly increases gate count

---

## 🚀 Future Scope

- Replace ripple carry adder with a **Carry Look-Ahead Adder (CLA)** for reduced delay
- Add **subtraction** using 2's complement logic
- Integrate a **7-segment display** for result visualization
- Implement on **FPGA** using VHDL or Verilog for a programmable, compact solution
- Extend to a full **4-bit ALU** supporting all arithmetic and logical operations

---

## 📚 References

1. M. Morris Mano, *Digital Design*, 5th Edition, Pearson Education, 2013.
2. Thomas L. Floyd, *Digital Fundamentals*, 11th Edition, Pearson, 2015.
3. Texas Instruments Datasheet – SN7483, SN7485 ICs. [www.ti.com](https://www.ti.com)

---

> 📧 Contact: javvadiushakiran8125@gmail.com  
> 🐙 GitHub: [@kiran2025-student](https://github.com/kiran2025-student)
