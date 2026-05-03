# ROM Loader

This page documents the ROM loading subsystem for **beaverNES**. 
The ROM loader is responsible for:

* Reading NES ROM files (iNES format)

* Validating cartridge metadata

* Allocating PRG and CHR memory

* Creating the correct mapper implementation

* Exposing a clean interface for CPU and PPU memory access

This subsystem is fully functional for Mapper 0 (NROM), Mapper 1 (MMC1), and Mapper 2 (UxROM).

---

## Overview

NES games are distributed as ROM files that follow the **iNES format**. The ROM loader reads these files, extracts cartridge metadata, and loads PRG-ROM and CHR-ROM data into memory.

The ROM loader runs during emulator startup or whenever a new ROM is loaded. If the ROM is invalid or unsupported, the loader fails gracefully and reports a clear error message.

---

## Supported ROM Format

- **Format:** iNES
- **Header Size:** 16 bytes
-  Supported Mappers: Mapper 0 (NROM), Mapper 1 (MMC1), Mapper 2 (UxROM)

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


## Mapper 1 (MMC1)

Mapper 1 (MMC1) introduces more advanced bank switching and uses a serial shift register to control memory mapping.

### CPU Address Mapping

- $6000–$7FFF → PRG-RAM (8 KiB, used for save/work data)  
- $8000–$FFFF → PRG-ROM (banked)

PRG banking modes are controlled by the MMC1 control register:

- **32 KiB mode**  
  Entire $8000–$FFFF region is switchable  

- **16 KiB mode (fixed first bank)**  
  $8000–$BFFF → fixed first bank  
  $C000–$FFFF → switchable bank  

- **16 KiB mode (fixed last bank)**  
  $8000–$BFFF → switchable bank  
  $C000–$FFFF → fixed last bank  

### PPU Address Mapping

- $0000–$1FFF → CHR (ROM or RAM)

CHR banking modes:

- **8 KiB mode** (single bank)  
- **4 KiB + 4 KiB mode** (two independent banks)  

### Additional Behavior

- Uses a 5-bit shift register for writes  
- Registers are updated after 5 sequential writes  
- Supports dynamic mirroring control via the control register  
- Supports PRG-RAM at $6000–$7FFF  

### Tested Games

- Dr. Mario
- The Legend of Zelda



## Mapper 2 (UxROM)

Mapper 2 introduces bank switching

### CPU Address Mapping
- $8000–$BFFF → Switchable 16 KiB bank
- $C000–$FFFF → Fixed last 16 KiB bank

### PPU Address Mapping
- $0000–$1FFF → CHR (ROM or RAM)

Mapper 2 does not bank CHR. 
Games using Mapper 2 include: 
- Castlevania
- Mega Man
- Ninja Gaiden

Currently, only Castlevania has been tested.


---

## Mapper 3 (CNROM)
Mapper 3 (CNROM) adds simple CHR bank switching while keeping PRG-ROM fixed.  
This mapper is commonly used in games that require multiple CHR banks for expanded graphics but do not require advanced CPU bank switching.

### CPU Address Mapping

- `$8000–$FFFF` → Fixed PRG-ROM
- 16 KiB PRG-ROM:
  - `$8000–$BFFF` mapped directly  
  - `$C000–$FFFF` mirrors the same 16 KiB  
- 32 KiB PRG-ROM:
  - `$8000–$FFFF` mapped directly  

### PPU Address Mapping

- `$0000–$1FFF` → Switchable 8 KiB CHR-ROM bank

### CHR Bank Switching

- CPU writes to `$8000–$FFFF` select the active CHR bank
- Lower 2 bits (`value & 0x03`) determine which 8 KiB CHR bank is visible to the PPU
- This allows cartridges to access up to 32 KiB of CHR-ROM
- PRG-ROM remains fixed and is not switched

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

### Tested Games
Battleship

-------------

## Error Handling

The ROM loader is designed to fail safely:
- Invalid iNES headers are rejected
- Unsupported mappers return clear errors
- Memory allocation failures are handled gracefully

This prevents crashes and makes debugging easier during development.

---

## Known Limitations / TODO

- Mapper 2 bank switching is implemented but not yet fully validated against complex titles
- No IRQ or advanced mapper hardware features implemented
- No persistent save RAM support (battery-backed PRG-RAM)


---

## Related Files

- `rom_loader.h`
- `rom_loader.c`
- `cartridge.c`
- `cartridge.h`
- `mapper.h`
- `mapper.c`
- `mapper_0.c`
- `mapper_1.c`
- `mapper_2.c`
- `mapper_3.c`
---

## Status

* Mapper 0 fully implemented and tested

* Mapper 2 implemented and bank switching verified

* Mapper 1 implemented

* CHR-RAM support implemented

* Mapper abstraction integrated into cartridge

