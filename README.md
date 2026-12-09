# 8086-Based Electronic Voting Machine (EVM)

A hardware-software co-simulation of an **Intel 8086 Microprocessor-based Electronic Voting Machine (EVM)** designed in **Proteus VSM** and programmed in **16-bit x86 Assembly (NASM)**. The system reads debounced push-button vote counters, computes candidate totals, detects ties and leaders in real time, logs audit records to RAM, and drives status LEDs via an **8255A Programmable Peripheral Interface (PPI)**.

---

## System Architecture

* **Microprocessor:** Intel `8086` (`U1`) operating in Minimum Mode (`MN/MX` tied HIGH, 5 MHz clock).
* **Address Latch:** `74LS373` Octal D-Type Transparent Latch (`U2`) clocked by `ALE` to demultiplex `AD0–AD7`.
* **Peripheral Interface:** Intel `8255A` PPI (`U4`) configured in Mode 0 (`Control Word = 99H`: Port A = Input, Port B = Output, Port C = Input).
* **Even-Address Bus Decoding:** Because the `8255A` data bus (`D0–D7`) connects to the lower byte (`AD0–AD7`), latched address lines `A1` (`Q1`) and `A2` (`Q2`) drive `8255A` `A0` and `A1`. This maps all registers to **even I/O addresses** (`00H`, `02H`, `04H`, `06H`), avoiding `AD8–AD15` odd-byte bus mismatches on the 16-bit 8086 data bus.
* **Vote Counters:** Three `74LS193` synchronous 4-bit counters (`U6–U8`) incremented via candidate push-buttons (`SW1–SW3`).

---

## I/O & Memory Map

### 8255A I/O Port Mapping (Even Addresses)
| Register / Port | I/O Address | Direction | Hardware Connection |
| :--- | :---: | :---: | :--- |
| **Port A** | `00H` | Input | `PA0–PA3` ← Candidate 1 Counter (`U6` `Q0–Q3`) |
| **Port B** | `02H` | Output | `PB0–PB3` → Winner/Tie LEDs (`D1–D4`); `PB4–PB7` → Max Vote Count (`D5–D8`) |
| **Port C** | `04H` | Input | `PC0–PC3` ← Candidate 2 (`U7`); `PC4–PC7` ← Candidate 3 (`U8`) |
| **Control Word** | `06H` | Output | Initialized with `99H` (Mode 0, PA = In, PB = Out, PC = In) |

### Internal RAM Audit Table (`0000:2050H – 0000:2055H`)
| Address | Field | Description |
| :---: | :--- | :--- |
| `0000:2050H` | Candidate 1 Votes | 4-bit count (`00H–0FH`) |
| `0000:2051H` | Candidate 2 Votes | 4-bit count (`00H–0FH`) |
| `0000:2052H` | Candidate 3 Votes | 4-bit count (`00H–0FH`) |
| `0000:2053H` | Total Votes | Sum of all three candidates |
| `0000:2054H` | Winning Vote Count | Highest vote count among candidates |
| `0000:2055H` | Winner ID | `01H` (Cand 1), `02H` (Cand 2), `03H` (Cand 3), or `00H` (Tie / No votes) |

### Port B LED Mapping (`02H`)
* **`D1` (`PB0`):** Candidate 1 Leading / Winner
* **`D2` (`PB1`):** Candidate 2 Leading / Winner
* **`D3` (`PB2`):** Candidate 3 Leading / Winner
* **`D4` (`PB3`):** Tie Detected Between Top Candidates
* **`D5–D8` (`PB4–PB7`):** Binary display of the leading candidate's vote count

---

## Repository Structure

```text
├── build/
│   └── evm.com               # Compiled 144-byte flat 16-bit binary for U1
├── firmware/
│   └── evm_nasm.asm          # 8086 assembly source code (NASM syntax)
├── proteus/
│   └── EVM.pdsprj            # Proteus VSM schematic & simulation project
├── screenshots/              # Simulation & debug verification captures
├── .gitignore
├── LICENSE
└── README.md