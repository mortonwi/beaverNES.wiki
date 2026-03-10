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

| Left  | Right |
|------------|--------------|
| Item A     | Value A      |
| Item B     | Value B      |
| Item C     | Value C      |


### Instruction Decoding

### Addressing Mode Resolution

### Instruction Handlers

### Status Flags

### Bus Integration

### Testing & Validation

### File Structure