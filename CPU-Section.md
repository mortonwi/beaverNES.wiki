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

- Calls the correct helper based on cpu->addr_mode

- Updates cpu->absolute_addr or cpu->fetched

- Returns the effective address (if applicable)

This design ensures that all addressing logic is centralized, making instruction handlers simple and consistent.

**Addressing Mode Helpers**

| Mode      | Helper          | Behavior |
|-----------|-----------------|----------|
| Immediate | fetch_immediate | Reads next byte, stores in cpu->fetched |
| Accumulator | fetch_accumulator | Operand is cpu->A |
| Zero Page | fetch_zeropage_addr | Reads 8‑bit address, zero‑page wrap |
| Zero Page, X/Y | fetch_zeropage_x_addr, fetch_zeropage_y_addr | Adds index register, wraps to 0x00–0xFF |
| Absolute | fetch_absolute_addr | Reads 16‑bit address (lo/hi) |
| Absolute,X/Y | fetch_absolute_x_addr, fetch_absolute_y_addr| Adds index, sets page_crossed |
| Indirect | fetch_indirect_addr | Implements 6502 JMP indirect bug |
| Indirect, X | fetch_indirect_x_addr | Zero‑page pointer + X, then dereference |
| Indirect, Y | fetch_indirect_y_addr | Dereference pointer, add Y, detect page crossing |
| Relative | fetch_immediate | Returns signed 8‑bit offset |

### Instruction Handlers

Instruction handlers in this emulator are fully responsible for executing the entire instruction, including operand resolution, memory access, flag updates, and cycle penalties.
The CPU step loop only fetches the opcode and sets the addressing mode.

This design keeps cpu_step() extremely small and pushes all instruction‑specific behavior into the handlers.

Every instruction handler must:
1. Resolve the effective address
2. Apply page‑crossing penalties
3. Fetch the operand
4. Perform the instruction logic
5. Update flags
6. Write back to memory (if needed)
7. Modify PC (for jumps/branches)

### Status Flags

The CPU maintains the 6502 processor status register P as a single byte, with individual bits representing each flag. Handlers update flags explicitly using set_flag() and the shared helper update_zero_and_negative_flags().


### Bus Integration

The CPU interacts with the NES memory map exclusively through the Bus.
Handlers never access memory directly, all reads and writes go through:

`bus_read(bus, addr)`
`bus_write(bus, addr, value)`

### Testing & Validation

Running the official nestest.nes ROM validates:

- All 151 legal opcodes
- All addressing modes
- Page‑crossing timing
- Branch penalties
- Stack behavior
- BRK/RTI/JSR/RTS correctness
- Interrupt behavior
