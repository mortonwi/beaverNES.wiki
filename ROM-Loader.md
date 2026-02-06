# ROM Loader

This page documents the ROM loading subsystem for **beaverNES**. The ROM loader is responsible for reading NES game files, validating their format, and preparing cartridge data so that the CPU and PPU can access it correctly.

At this stage of the project, the ROM loader is fully functional for **Mapper 0 (NROM)** and has been tested using real NES ROMs.

---

## Overview

NES games are distributed as ROM files that follow the **iNES format**. The ROM loader reads these files, extracts cartridge metadata, and loads PRG-ROM and CHR-ROM data into memory.

The ROM loader runs during emulator startup or whenever a new ROM is loaded. If the ROM is invalid or unsupported, the loader fails gracefully and reports a clear error message.

---

## Supported ROM Format

- **Format:** iNES
- **Header Size:** 16 bytes
- **Currently Supported Mapper:** Mapper 0 (NROM)

The loader validates the iNES magic string (`"NES" 0x1A`) before continuing.

---

## Cartridge Data Model

ROM data is represented using a `Cartridge` structure, which acts as the software equivalent of a physical NES cartridge.

The structure stores:
- Parsed iNES header information
- PRG-ROM data buffer
- CHR-ROM data buffer
- Mapper number
- Mirroring mode
- Trainer presence flag

This model allows the rest of the emulator to interact with the cartridge without needing to know file-level details.

---

## ROM Loading Flow

The ROM loading process follows these steps:

1. Open the ROM file from disk
2. Read and validate the 16-byte iNES header
3. Extract:
   - PRG-ROM bank count
   - CHR-ROM bank count
   - Mapper number
   - Mirroring mode
   - Trainer flag
4. Load PRG-ROM data into memory
5. Load CHR-ROM data into memory
6. Initialize the `Cartridge` structure
7. Return success or a descriptive error message

If the ROM uses an unsupported mapper or contains invalid data, loading is aborted safely.

---

## Mapper 0 (NROM) Support

Mapper 0 (also known as NROM) is the simplest NES mapper and requires no bank switching.

### CPU Address Mapping
- `$8000–$FFFF` maps to PRG-ROM
- 16 KiB PRG-ROM:
  - `$8000–$BFFF` mapped directly
  - `$C000–$FFFF` mirrors the same 16 KiB
- 32 KiB PRG-ROM:
  - `$8000–$FFFF` mapped directly

### PPU Address Mapping
- `$0000–$1FFF` maps directly to CHR-ROM

This behavior matches original NES hardware and allows early NES titles (e.g., *Super Mario Bros.*) to load correctly.

---

## Cartridge Read Interfaces

The ROM loader exposes helper functions used by the CPU and PPU:

### CPU Reads
- `cart_cpu_read(cart, address, &value)`
- Translates CPU addresses into PRG-ROM offsets
- Applies Mapper 0 mirroring rules when necessary

### PPU Reads
- `cart_ppu_read(cart, address, &value)`
- Maps PPU addresses directly into CHR-ROM

These interfaces isolate mapper logic from the rest of the emulator.

---

## Error Handling

The ROM loader is designed to fail safely:
- Invalid iNES headers are rejected
- Unsupported mappers return clear errors
- Memory allocation failures are handled gracefully

This prevents crashes and makes debugging easier during development.

---

## Known Limitations / TODO

- Only Mapper 0 (NROM) is currently supported
- CHR-RAM support is planned but not yet implemented
- No write support for PRG/CHR yet (read-only access)
- Additional mappers will be added in future sprints

---

## Related Files

- `rom_loader.h`
- `rom_loader.c`
- `cartridge.c`
- `cartridge.h`

---

## Status

The ROM loader and Mapper 0 implementation are complete and tested.  
This subsystem is ready for integration with the CPU and PPU.
