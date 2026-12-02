# 4-Bit Cascaded Full Adder Using Logic Gates

## 📌 Project Overview

This project implements a **4-Bit Ripple Carry Adder (RCA)** using four cascaded Full Adder circuits.

The circuit performs binary addition of two 4-bit numbers and generates a 4-bit Sum output along with a final Carry output.

The design is implemented using XOR, AND, and OR logic gates with 74HC series Integrated Circuits and simulated using **Tinkercad Circuits**.

## 🎯 Objectives

- Design a 4-bit binary adder using cascaded Full Adders.
- Understand the working of XOR, AND, and OR gates.
- Implement carry propagation between consecutive Full Adder stages.
- Perform addition of two 4-bit binary numbers.
- Display the Sum and final Carry outputs using LEDs.

## 👥 Group Members

| Roll Number | Name |
|---|---|
| 27600125043 | Jit Dhara |
| 27600125044 | Sahimuddin Molla |
| 27600125045 | Hamza Nusrat Khan |
| 27600125046 | Arnobi Das |
| 27600125047 | Soham Banerjee |

## 🛠️ Components Required

| Component | Quantity |
|---|---:|
| 74HC86 (XOR Gate IC) | 2 |
| 74HC08 (AND Gate IC) | 2 |
| 74HC32 (OR Gate IC) | 1 |
| DIP Switches | 2 |
| LEDs | 5 |
| 220Ω Resistors | 5 |
| Breadboard | 1 |
| 5V Power Supply | 1 |

## ⚙️ Logic Design

Each Full Adder consists of:
- 2 XOR gates
- 2 AND gates
- 1 OR gate

### Boolean Expressions

**Propagate:**

P = A ⊕ B

**Generate:**

G = A · B

**Sum:**

S = P ⊕ Cin

**Carry Output:**

Cout = G + (P · Cin)

### Total Gate Requirements

| Logic Gate | Per Full Adder | Total for 4 Bits |
|---|---:|---:|
| XOR | 2 | 8 |
| AND | 2 | 8 |
| OR | 1 | 4 |
| **Total** | **5** | **20** |

## 🔗 Circuit Architecture

The circuit consists of four Full Adder stages connected in cascade.

- FA0: Least Significant Bit (LSB)
- FA1: Second bit
- FA2: Third bit
- FA3: Most Significant Bit (MSB)

The carry output of each stage is connected to the carry input of the next stage.

**Carry Propagation:**

Cin → C1 → C2 → C3 → Cout

For normal 4-bit addition, the initial carry input is set to 0.

## 💻 Simulation Platform

**Tinkercad Circuits**

The circuit is constructed and simulated using digital logic ICs. DIP switches provide binary inputs, while LEDs display the Sum and final Carry outputs.

## 🧪 Test Cases

| Input A | Input B | Expected Output (Cout + Sum) |
|---|---|---|
| 0000 | 0000 | 00000 |
| 0010 | 0011 | 00101 |
| 0101 | 0010 | 00111 |
| 0111 | 0001 | 01000 |
| 1111 | 0001 | 10000 |
| 1111 | 1111 | 11110 |

### Example

A = 1111 (15)

B = 0001 (1)

Cin = 0

**Output:**

1111 + 0001 = 10000

- Final Carry = 1
- Sum = 0000

## 📸 Project Screenshots

### Complete Circuit Diagram

![4-Bit Cascaded Full Adder Circuit](adder.png/4_bit_adder.png)

### Simulation Output

![4-Bit Full Adder Simulation](adder.png/simulation.png)

## 📚 Learning Outcomes

- Understanding the architecture of a Full Adder.
- Practical implementation of combinational logic circuits.
- Understanding binary addition and carry propagation.
- Working with 74HC series logic ICs.
- Digital circuit design and simulation using Tinkercad.

## 👨‍💻 Project Contributors

This project was collaboratively completed by the five group members listed above.

## ⭐ Acknowledgement

We thank our faculty and department for providing the opportunity to work on this digital electronics project.

---

**Project:** 4-Bit Cascaded Full Adder  
**Simulation Platform:** Tinkercad Circuits  
**Subject:** Digital Electronics / Computer Organization and Architecture
