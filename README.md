# 8086 & Arduino-Based Electronic Voting Machine (EVM)

[![Architecture](https://img.shields.io/badge/Architecture-Intel%208086%20%2B%20ATmega328P-blue.svg)](#system-architecture)
[![Assembly](https://img.shields.io/badge/Firmware-x86%2016--bit%20NASM-orange.svg)](#firmware--algorithm-flow)
[![Simulation](https://img.shields.io/badge/EDA-Proteus%20VSM-green.svg)](#build--simulation-guide)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](LICENSE)

A complete hardware-software co-simulation of an **Intel 8086 Microprocessor and Arduino-assisted Electronic Voting Machine (EVM)** designed in **Proteus VSM** and programmed in **16-bit x86 Assembly (NASM)**. The system captures debounced push-button votes via hardware counters, processes candidate tallies and tie conditions in real time on the 8086, logs a structured audit table in internal RAM, drives binary status LEDs through an **8255A Programmable Peripheral Interface (PPI)**, and interfaces with an **ATmega328P (`ARD1`) + `16x2` LCD (`LCD1`)** console.

---

## Full Circuit Schematic

![Full Circuit Schematic](screenshots/schematic_full.png)

---

## Table of Contents
1. [Key Features](#key-features)
2. [System Architecture](#system-architecture)
3. [Hardware Engineering & Bus Design](#hardware-engineering--bus-design)
4. [I/O & Internal RAM Memory Map](#io--internal-ram-memory-map)
5. [Firmware & Algorithm Flow](#firmware--algorithm-flow)
6. [Simulation Verification & Screenshots](#simulation-verification--screenshots)
7. [Repository Structure](#repository-structure)
8. [Build & Simulation Guide](#build--simulation-guide)

---

## Key Features
* **16-Bit Microprocessor Control:** Driven by an Intel `8086` (`U1`) operating in Minimum Mode at 5 MHz running a compact, deterministic **144-byte flat binary** (`evm.com`).
* **Hardware Debouncing & Counting:** Schmitt-trigger inverters (`74HC14`) condition push-button inputs (`SW1–SW3`) into synchronous 4-bit `74LS193` hardware counters (`U6–U8`), preventing mechanical bounce errors.
* **Real-Time Winner & Tie Detection:** Automatically evaluates vote counts across all three candidates on every cycle, illuminating dedicated LEDs for Candidate 1 (`D1`), Candidate 2 (`D2`), Candidate 3 (`D3`), or Tie (`D4`), alongside a 4-bit binary readout (`D5–D8`) of the leading vote count.
* **Live Internal RAM Audit Log:** Continuously maintains per-candidate counts, total votes cast, winning vote count, and winner ID in physical RAM (`0000:2050H – 0000:2055H`).
* **Dual Display Feedback:** Combines discrete Port B status LEDs with an `ATmega328P` (`ARD1`) and `LM016L` (`LCD1`) console interface.

---

## System Architecture

| Subsystem | Component / IC | Reference | Function |
| :--- | :--- | :---: | :--- |
| **Central Processor** | Intel `8086` (Min Mode) | `U1` | Executes polling, arithmetic tallying, tie comparison, and RAM audit logging |
| **Address Latch** | `74LS373` Octal D-Latch | `U2` | Demultiplexes lower address/data bus (`AD0–AD7`) using `ALE` |
| **Control Glue Logic** | `74LS32` Quad OR Gate | `U3` | Generates `8255A` chip select (`CS`) and read/write strobe gating from `M/IO`, `RD`, `WR` |
| **Peripheral Interface** | Intel `8255A` PPI | `U4` | Interfaces candidate counter inputs (Ports A & C) and LED outputs (Port B) |
| **Signal Conditioning** | `74HC14` Schmitt Trigger | `U5` | Shapes clean clock pulses from push-button switches (`SW1–SW3`) |
| **Vote Counters** | `74LS193` 4-Bit Counters | `U6, U7, U8` | Maintain hardware vote counts (0–15) for Candidates 1, 2, and 3 |
| **Console Controller** | `ATmega328P` + `LM016L` | `ARD1, LCD1` | Provides console monitoring and `16x2` LCD status output |

---

## Hardware Engineering & Bus Design

### Solving the 8086 16-Bit Odd/Even Byte Bus Mismatch
On an Intel 8086 microprocessor, the 16-bit external data bus is split into two 8-bit banks:
* **Even I/O Addresses (`A0 = 0`):** Transferred over the lower data byte **`AD0–AD7`**.
* **Odd I/O Addresses (`A0 = 1`):** Transferred over the upper data byte **`AD8–AD15`**.

Because the `8255A` PPI (`U4`) data bus (`D0–D7`) is physically wired to the lower byte **`AD0–AD7`**, standard consecutive port addresses (`00H, 01H, 02H, 03H`) cause odd-port operations (`01H` Port B and `03H` Control Word) to drive `AD8–AD15`, leaving the `8255A` unconfigured.

**Hardware Solution:**
Latched address lines **`A1` (`U2` Pin 5 / `Q1`)** and **`A2` (`U2` Pin 6 / `Q2`)** are connected directly to **`8255A` `A0` (Pin 9)** and **`A1` (Pin 8)**. This forces `A0 = 0` on every `8255A` bus transaction and maps all four internal registers cleanly onto **even I/O addresses (`00H, 02H, 04H, 06H`)** over `AD0–AD7`.

---

## I/O & Internal RAM Memory Map

### 8255A I/O Port Mapping (Even Addresses)
| Register / Port | Even I/O Port | Direction | Hardware Signal Mapping |
| :--- | :---: | :---: | :--- |
| **Port A** | `00H` | Input | `PA0–PA3` ← Candidate 1 Counter (`U6` `Q0–Q3`) |
| **Port B** | `02H` | Output | `PB0–PB3` → Winner/Tie LEDs (`D1–D4`); `PB4–PB7` → Max Vote Count (`D5–D8`) |
| **Port C** | `04H` | Input | `PC0–PC3` ← Candidate 2 (`U7` `Q0–Q3`); `PC4–PC7` ← Candidate 3 (`U8` `Q0–Q3`) |
| **Control Register** | `06H` | Output | Loaded with **`99H`** (`10011001b`: Mode 0, PA = Input, PB = Output, PC = Input) |

### Internal RAM Audit Table (`0000:2050H – 0000:2055H`)
| Physical Address | Audit Parameter | Range / Encoding |
| :---: | :--- | :--- |
| `0000:2050H` | **Candidate 1 Votes** | `00H – 0FH` (4-bit count from `PA0–PA3`) |
| `0000:2051H` | **Candidate 2 Votes** | `00H – 0FH` (4-bit count from `PC0–PC3`) |
| `0000:2052H` | **Candidate 3 Votes** | `00H – 0FH` (4-bit count from `PC4–PC7`) |
| `0000:2053H` | **Total Votes Cast** | `Cand1 + Cand2 + Cand3` |
| `0000:2054H` | **Winning Vote Count** | Maximum individual count (`00H – 0FH`) |
| `0000:2055H` | **Winner Status ID** | `01H` = Cand 1, `02H` = Cand 2, `03H` = Cand 3, `00H` = Tie / Zero Votes |

### Port B (`02H`) Output Bit Encoding
| Bit | LED | Function |
| :---: | :---: | :--- |
| `PB0` | `D1` | **Candidate 1 Leading / Winner** |
| `PB1` | `D2` | **Candidate 2 Leading / Winner** |
| `PB2` | `D3` | **Candidate 3 Leading / Winner** |
| `PB3` | `D4` | **Tie Detected** (two or more candidates share the highest non-zero count) |
| `PB4–PB7` | `D5–D8` | **Winning Vote Count** (4-bit binary value shifted left by 4 bits) |

---

## Firmware & Algorithm Flow

The firmware (`firmware/evm_nasm.asm`) is written in pure 16-bit x86 assembly (`ORG 0100H`) and compiled with NASM into a 144-byte flat binary (`build/evm.com`):

1. **Initialization:** Writes `99H` to `CTRL_PORT` (`06H`) to configure `8255A` Mode 0 and sets `DS = 0000H` to address the RAM audit block at `2050H`.
2. **Input Acquisition:** Reads `PORT_A` (`00H`) and `PORT_C` (`04H`), masking and shifting nibbles (`AND AL, 0FH` and `SHR AL, 4`) to isolate individual 4-bit counts for Candidates 1, 2, and 3.
3. **Total & Audit Storage:** Computes the cumulative vote sum and writes `Cand1`, `Cand2`, `Cand3`, and `Total` to `0000:2050H–2053H`.
4. **Winner & Tie Evaluation:** Compares candidate tallies sequentially—updating the leader ID and max count when a candidate strictly exceeds the current max, or setting the tie flag (`ID = 00H`, `PB3 = 1`) whenever an equal maximum is encountered.
5. **Output & Loop:** Packs `(Max_Votes << 4) | Leader_Status_Mask`, writes `Max_Votes` and `Winner_ID` to `0000:2054H–2055H`, outputs the status byte to `PORT_B` (`02H`), and repeats continuously.

---

## Simulation Verification & Screenshots

### 1. Candidate Lead & RAM Audit Verification
With Candidate 1 at `02` votes and Candidate 2 at `01` vote (`Total = 03`), Port B outputs `21H` (`D1` Leader + `D6` Max Votes = 2), and internal RAM `0000:2050H–2055H` updates to **`02 01 00 03 02 01`**:

![Candidate Win Verification](screenshots/case1_candidate_win.png)

### 2. Tie Detection & 8255A Peripheral Configuration
| Tie Detection (`D4` Active, `0000:2055H = 00`) | 8255A PPI Debug Status (`Control Word = 99H`) |
| :---: | :---: |
| ![Tie Detection](screenshots/case2_tie_detection.png) | ![8255A Status](screenshots/ppi_8255_status.png) |

---

## Repository Structure

```text
8086-electronic-voting-machine/
├── build/
│   └── evm.com               # Compiled 144-byte flat 16-bit binary loaded into U1 (8086)
├── firmware/
│   └── evm_nasm.asm          # 16-bit x86 assembly source code (NASM syntax)
├── proteus/
│   └── EVM.pdsprj            # Proteus VSM schematic & co-simulation project file
├── screenshots/
│   ├── schematic_full.png    # Full circuit schematic overview
│   ├── case1_candidate_win.png # Candidate lead LEDs, LCD & RAM audit verification
│   ├── case2_tie_detection.png # Tie detection logic & RAM status verification
│   └── ppi_8255_status.png   # 8255A PPI control word & port direction status
├── .gitignore                # Excludes Proteus temporary/backup files & OS clutter
├── LICENSE                   # MIT License
└── README.md                 # Project documentation