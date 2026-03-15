# 🚌 Bus Ticket Fare Calculator System

> x86-64 NASM Assembly | Linux | Direct System Calls | No C Library

A fully functional bus ticket fare calculator built entirely in **x86-64 assembly language** using NASM, targeting 64-bit Linux. The program interacts with the OS via raw Linux syscalls — no C standard library — demonstrating direct, bare-metal hardware interaction.

Built as part of the **CT073-3-2 Computer System Low Level Techniques** module at **Asia Pacific University of Technology & Innovation (APU)**.

---

## 📋 Table of Contents

- [Features](#-features)
- [Destinations & Fares](#-destinations--fares)
- [Business Rules](#-business-rules)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [Sample Output](#-sample-output)
- [Project Structure](#-project-structure)
- [How It Works](#-how-it-works)
- [Reverse Engineering](#-reverse-engineering)

---

## ✨ Features

- 🗺️ **5 Destinations** with individual base fares
- 📅 **Full date validation** — including Gregorian leap year algorithm
- 🕐 **4 Time slots** with peak/off-peak surcharge logic
- 🎟️ **Ticket quantity** selection (1–30)
- 💳 **Card & Cash payment** processing with change calculation
- 💸 **15% group discount** for 10+ tickets
- 🧾 **Formatted receipt** output
- 🔄 **Multi-transaction loop** — buy multiple tickets per session
- ✅ **Robust input validation** on every input field

---

## 🗺️ Destinations & Fares

| # | Destination | Base Fare |
|---|-------------|-----------|
| 1 | Melaka      | RM 5.00   |
| 2 | Johor       | RM 7.00   |
| 3 | Penang      | RM 10.00  |
| 4 | Ipoh        | RM 12.00  |
| 5 | Kuantan     | RM 15.00  |

---

## 📐 Business Rules

| Rule | Condition | Effect |
|------|-----------|--------|
| **Peak Surcharge** | Morning (6AM–12PM) or Evening (4PM–9PM) | Fare × 2 (`SHL 1`) |
| **Group Discount** | 10 or more tickets | 15% off subtotal |
| **Cash Validation** | Cash < Total Due | Re-prompt until sufficient |

> All monetary values are stored internally as **integer cents** to avoid floating-point arithmetic entirely.

---

## 🚀 Getting Started

### Prerequisites

- Linux (64-bit)
- [NASM](https://www.nasm.us/) assembler
- GNU `ld` linker

```bash
# Install NASM on Debian/Ubuntu
sudo apt install nasm
```

### Build

```bash
nasm -f elf64 bus_ticket.asm -o bus_ticket.o
ld bus_ticket.o -o bus_ticket
```

### Run

```bash
./bus_ticket
```

---

## 💻 Usage

The program guides you through a step-by-step terminal interface:

1. **Select destination** (1–5)
2. **Enter travel date** (DD / MM / YYYY) — validated against calendar rules
3. **Choose time slot** — peak or off-peak
4. **Enter ticket quantity** (1–30)
5. **Select payment method** — Card or Cash
6. **Receive receipt** — with discount and change if applicable
7. **Buy another or exit**

---

## 🧾 Sample Output

```
+========================================+
|                                        |
|   BUS TICKET FARE CALCULATOR SYSTEM    |
|                                        |
+========================================+

----- DESTINATION MENU -----
1. Melaka  - RM5.00
2. Johor   - RM7.00
3. Penang  - RM10.00
4. Ipoh    - RM12.00
5. Kuantan - RM15.00

Select destination (1-5): 3

...

========================================
           OFFICIAL RECEIPT
========================================
Date       : 28/02/2026
Destination: Penang
Time Slot  : Morning (Peak)
Tickets    : 12
Subtotal   : RM240.00
Discount   : -RM36.00 (15% group discount)
Total      : RM204.00
Payment    : Cash
Cash Given : RM250.00
Change     : RM46.00
========================================
```

---

## 📁 Project Structure

```
.
├── bus_ticket.asm          # Main assembly source code
├── bus_ticket_flowchart.drawio  # System design flowchart
└── README.md
```

---

## ⚙️ How It Works

The program is structured into three NASM sections:

### `.data` — Initialised Constants
- All string literals, menus, prompts, and error messages
- Fare table stored as **16-bit words in cents** (`dw 500, 700, 1000, 1200, 1500`)
- Pointer tables (`dq`) for dynamic menu rendering
- String lengths computed at **assembly time** using `equ $ - label - 1`

### `.bss` — Runtime Variables
- Input buffers and selection variables
- Monetary amounts (`base_fare`, `subtotal_amount`, `total_amount`, `discount_amount`, `change_amount`)
- All stored as **64-bit integers in cents** (`resq`)

### `.text` — Executable Logic

| Function | Description |
|----------|-------------|
| `_start` | Entry point, main transaction loop |
| `get_validated_int` | Reusable bounded integer input with error looping |
| `get_destination` | Destination menu + validation |
| `get_date` | Day/month/year collection + `validate_day_of_month` |
| `get_time_slot` | Time slot selection |
| `get_ticket_count` | Ticket quantity (1–30) |
| `calculate_fare` | Base fare × tickets → peak surcharge → group discount |
| `print_receipt` | Formatted receipt with conditional discount/change lines |
| `ask_continue` | Loop or exit |
| `print_dollars_cents` | Converts integer cents → `RM X.XX` display format |

Key instructions used: `MOV`, `ADD`, `SUB`, `MUL`, `IMUL`, `DIV`, `SHL`, `CMP`, `JE`, `JNE`, `JL`, `JG`, `JMP`, `SYSCALL`

---

## 🔍 Reverse Engineering

This binary can be analysed using standard tools as a practical cybersecurity exercise:

```bash
# Inspect binary type
file bus_ticket

# Disassemble .text section
objdump -d -M intel bus_ticket

# Inspect fare table in hex
xxd bus_ticket | grep -A2 'fare'
```

For deeper analysis, import the compiled ELF binary into **[Ghidra](https://ghidra-sre.org/)** (NSA's open-source RE framework) to view the decompiled pseudocode, call graph, and cross-references.

> The `calculate_fare` peak surcharge (`SHL rax, 1`) decompiles to `× 2`, and the group discount (`IMUL` / `DIV`) reconstructs as a percentage operation — demonstrating how assembly logic survives binary analysis.

---

## 📚 Module Info

| Field | Detail |
|-------|--------|
| Module | CT073-3-2 Computer System Low Level Techniques |
| University | Asia Pacific University of Technology & Innovation (APU) |
| Language | x86-64 NASM Assembly |
| Target OS | 64-bit Linux (ELF64) |
| Submission | March 2026 |
