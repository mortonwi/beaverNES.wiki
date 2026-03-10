# CPU (Central Processing Unit)

### Description Overview

This page documents the architecture, design decisions, and behavior of the NES CPU implementation used in our beaverNES emulator. It serves as both a technical reference and an onboarding guide for anyone working on CPU‑related features, debugging, or integration.

Key characteristics of this implementation:

- Fully table‑driven opcode decoding

- Unified addressing mode resolution via `resolve_address()`

- Cycle‑accurate page‑crossing behavior

- Integration with the NES Bus for memory access

- Verified using nestest.nes

- Clean, maintainable handler architecture with consistent patterns
  
### CPU Architecture

**Registers:**
| Register   | Description          |
|------------|----------------------|
| A          | Accumulator          |
| X          | Index register X     |
| Y          | Index register Y     |
| PC         | Program Counter      |
| SP         | Stack Pointer        |
| P          | Status Flags         |
| cycles     | Global cycle counter |

**Execution Pipeline:**

The CPU executes instructions using a deterministic pipeline:

1. Fetch the opcode at PC

2. Decode using the opcode table

3. Resolve addressing mode via resolve_address()

4. Execute the instruction handler

5. Apply cycle penalties (page crossing, branching)

6. Advance to the next instruction

This ensures correctness and traceability for debugging and nestest alignment.

### Instruction Decoding

**Opcode Table**

The opcode table is a 256‑entry array indexed directly by opcode.

The beaverNES CPU uses a table‑driven opcode decoder, where each of the 256 opcodes is represented by a compact struct containing:

- Opcode value (e.g., 0xA9)

- Mnemonic (e.g., "LDA")

- Handler function (e.g., op_lda)

- Addressing mode enum (e.g., AM_IMMEDIATE)

- Base cycle count (e.g., 2)

This design eliminates large switch statements and ensures that decoding, addressing, and execution remain consistent and easy to maintain.

### Addressing Mode Resolution

The beaverNES CPU resolves all operands through a single unified function:

`static uint16_t resolve_address(CPU *cpu, Bus *bus, addr_mode_t mode)`

This design ensures that all addressing logic is centralized, making instruction handlers simple and consistent.

**Addressing Mode Helpers**

| Mode      | Helper          | Behavior |
|-----------|-----------------|----------|
| Immediate | fetch_immediate | |
| Accumulator | fetch_accumulator | |
| Zero Page | fetch_zeropage_addr | |
| Zero Page, X/Y | fetch_zeropage_x_addr, fetch_zeropage_y_addr | |
| Absolute | fetch_absolute_addr | |
| Absolute,X/Y | fetch_absolute_x_addr, fetch_absolute_y_addr| |
| Indirect | fetch_indirect_addr | |
| Indirect, X | fetch_indirect_x_addr | |
| Indirect, Y | fetch_indirect_y_addr | |
| Relative | fetch_immediate | |

### Instruction Handlers

### Status Flags

### Bus Integration

### Testing & Validation
