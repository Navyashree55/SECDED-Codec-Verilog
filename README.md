# Design and Implementation of a 4-Bit SECDED Codec Using Verilog HDL

A 4-bit Single-Error-Correcting, Double-Error-Detecting (SECDED) codec designed using Verilog HDL and verified through behavioral simulation in Xilinx Vivado.

## 1. Project Overview

This project implements a SECDED codec using an extended Hamming code. It converts 4-bit input data into an 8-bit codeword by adding three Hamming parity bits and one overall parity bit.

At the receiver, the design checks the received codeword using syndrome generation. It identifies and corrects single-bit errors, detects double-bit errors, and extracts the original 4-bit data.

The design is divided into six functional modules connected through a top-level module.

## 2. Project Specifications

| Parameter | Description |
|---|---|
| Design | SECDED Codec |
| Input Data | 4 bits |
| Encoded Output | 8 bits |
| Coding Technique | Extended Hamming Code |
| Parity Type | Even Parity |
| Error Correction | Single-bit |
| Error Detection | Double-bit |
| HDL | Verilog |
| Simulation Tool | Xilinx Vivado |

## 3. System Architecture

The design consists of six functional modules:

1. **SECDED Encoder:** Generates three Hamming parity bits and one overall parity bit to form an 8-bit codeword.
2. **Error Injection:** Introduces controlled bit errors using an 8-bit error mask. This module is used for testing.
3. **Syndrome Generator:** Performs parity checks on the received codeword and generates the syndrome.
4. **Error Detection:** Classifies the received codeword as error-free, single-bit error, overall parity-bit error, or double-bit error.
5. **Error Correction:** Generates a correction mask and corrects a single-bit error using XOR operation.
6. **Data Extraction:** Extracts the original 4-bit data from the corrected codeword.

## 4. RTL Schematics

### Top-Level RTL Schematic

![SECDED Top-Level Schematic](Images/SECDED_Top_Level_Schematic.jpeg)

### Detailed RTL Schematic

![SECDED Detailed RTL Schematic](Images/SECDED_Detailed_RTL_Schematic.jpeg)

## 5. Codeword Structure

The 8-bit codeword consists of four data bits, three Hamming parity bits, and one overall parity bit.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| Bit | P1 | P2 | D1 | P4 | D2 | D3 | D4 | P0 |

The parity bits are calculated using even parity:

- P1 = D1 ⊕ D2 ⊕ D4
- P2 = D1 ⊕ D3 ⊕ D4
- P4 = D2 ⊕ D3 ⊕ D4
- P0 = P1 ⊕ P2 ⊕ D1 ⊕ P4 ⊕ D2 ⊕ D3 ⊕ D4

For an input of `1011`, the generated codeword is `01100110`.

## 6. Syndrome Generation

The receiver calculates four parity checks:

- S1 = R1 ⊕ R3 ⊕ R5 ⊕ R7
- S2 = R2 ⊕ R3 ⊕ R6 ⊕ R7
- S4 = R4 ⊕ R5 ⊕ R6 ⊕ R7
- S0 = R1 ⊕ R2 ⊕ R3 ⊕ R4 ⊕ R5 ⊕ R6 ⊕ R7 ⊕ R8

The three-bit syndrome is represented as `{S4, S2, S1}`. It identifies the position of a single-bit error in positions 1 to 7.

The overall parity check S0 helps distinguish between single-bit and double-bit errors.

## 7. Simulation and Verification

The design was verified using four test cases with input data `1011`.

| Test Case | Error Condition | Error Mask | Expected Result |
|---|---|---|---|
| 1 | No error | `00000000` | Original data recovered |
| 2 | Single-bit error at position 6 | `00000100` | Error corrected |
| 3 | Overall parity-bit error | `00000001` | Error identified |
| 4 | Double-bit error at positions 3 and 6 | `00100100` | Error detected |

### Simulation Output

![SECDED Simulation Output](Images/SECDED_OUTPUT.jpeg)

The simulation verifies that the design recovers the original data when no error or a correctable single-bit error is present. It also identifies an overall parity-bit error and flags a double-bit error as uncorrectable.

## 8. Tools Used

- Verilog HDL
- Xilinx Vivado
- RTL Schematic Viewer
- Behavioral Simulation

## 9. Applications

- Memory error detection and correction
- Data communication systems
- Digital storage systems
- Reliable data transmission
- Error-control coding systems

## 10. Project Status

**Completed:**
- SECDED encoder and decoder design
- Verilog module integration
- RTL schematic generation
- Behavioral simulation and functional verification

**Future Work:**
- FPGA implementation and hardware verification
- Extension to wider data words
- Additional testing with different error patterns
