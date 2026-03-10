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
| Register  | Description |
|------------|--------------|
| A     | Accumulator      |
| X     | Index register X     |
| Y     | Index register Y     |
| PC     | Program Counter     |
| SP    | Stack Pointer      |
| P    | Status Flags      |
| cycles    | Global cycle counter     |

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

### Addressing Mode Resolution

### Instruction Handlers

### Status Flags

### Bus Integration

### Testing & Validation

### File Structure