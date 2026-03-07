# PPU (Picture Processing Unit)

This page documents the implementation of the **NES Picture Processing Unit (PPU)** used by *beaverNES*.

The PPU is responsible for generating the video output seen by the player. It renders background tiles and sprites using pattern data stored on the cartridge and produces a **256×240 framebuffer** used by the emulator display system.

## Overview

The NES PPU is a dedicated graphics processor that runs independently from the CPU.

The PPU in **beaverNES** is responsible for:

* Rendering background tiles
* Rendering sprites (OAM objects)
* Managing nametable scrolling
* Handling palette memory
* Generating VBlank interrupts (NMI)
* Producing a framebuffer for display

The PPU runs **three cycles for every CPU cycle**, matching the timing relationship of the original NES hardware.

---

## PPU Architecture Overview

The PPU contains several internal memory areas and registers used for rendering.

| Component | Purpose |
|--------|--------|
| Pattern Tables | Store tile graphics used for backgrounds and sprites |
| Nametables | Store tile maps that describe background layouts |
| Attribute Tables | Define palette selections for background tiles |
| Palette RAM | Stores color palettes |
| OAM (Object Attribute Memory) | Stores sprite data |
| Registers ($2000–$2007) | CPU interface for controlling the PPU |

Rendering occurs **scanline by scanline**.

```
262 scanlines per frame
341 PPU cycles per scanline
```

---

## PPU Memory Map

The PPU has its own address space separate from the CPU.

| Address Range | Description |
|--------|--------|
| $0000–$1FFF | Pattern tables (CHR ROM / CHR RAM) |
| $2000–$2FFF | Nametables |
| $3000–$3EFF | Mirrors of nametables |
| $3F00–$3FFF | Palette RAM |

---

### Pattern Tables ($0000–$1FFF)

Pattern tables store the **8×8 tile graphics** used by backgrounds and sprites.

In beaverNES, pattern table reads are forwarded to the **cartridge mapper**:

```c
cart_ppu_read(cart, address, &value);
```

This allows the mapper to control CHR memory access.

---

### Nametable Memory ($2000–$2FFF)

Nametables store tile indices used to build the background layout.

Each nametable is:

```
32 × 30 tiles
```

The emulator implements **2 KB of internal nametable RAM**, which matches NES hardware.

Mirroring is determined by the cartridge header.

Supported mirroring modes:

* Horizontal mirroring
* Vertical mirroring

---

### Palette Memory ($3F00–$3FFF)

Palette RAM contains **32 bytes** of color palette data.

The NES supports **64 system colors**, stored in a fixed palette table.

Palette mirroring behavior is implemented:

```
$3F10 → $3F00
$3F14 → $3F04
$3F18 → $3F08
$3F1C → $3F0C
```

---

## PPU Registers ($2000–$2007)

The CPU communicates with the PPU using memory-mapped registers.

| Address | Register | Purpose |
|-------|-------|-------|
| $2000 | PPUCTRL | Control flags (NMI enable, pattern tables, sprite size) |
| $2001 | PPUMASK | Rendering enable flags |
| $2002 | PPUSTATUS | Status flags (VBlank, sprite overflow, sprite 0 hit) |
| $2003 | OAMADDR | Sprite RAM address |
| $2004 | OAMDATA | Sprite RAM data |
| $2005 | PPUSCROLL | Scroll position |
| $2006 | PPUADDR | VRAM address |
| $2007 | PPUDATA | VRAM read/write |

These registers allow the CPU to control scrolling, rendering configuration, and memory access.

---

## OAM / Sprite Memory

Sprites are stored in **Object Attribute Memory (OAM)**.

Each sprite entry consists of four bytes:

| Byte | Description |
|-----|-----|
| 0 | Y position |
| 1 | Tile index |
| 2 | Attributes |
| 3 | X position |

The PPU supports **64 total sprites**.

During rendering, the PPU evaluates sprites for the current scanline and copies up to **8 visible sprites** into secondary OAM.

Sprite attributes control:

* Palette selection
* Horizontal / vertical flipping
* Rendering priority
* Sprite 0 hit detection

---

## Rendering Pipeline

The PPU uses a **tile fetch pipeline** similar to real NES hardware.

Every **8 cycles** the PPU performs:

1. Fetch tile ID
2. Fetch attribute byte
3. Fetch pattern table low byte
4. Fetch pattern table high byte
5. Load shift registers

Pixel data is then shifted out one bit at a time during rendering.

---

## Sprite Rendering

Sprite rendering occurs alongside background rendering.

The process includes:

1. Sprite evaluation
2. Pattern fetch
3. Sprite pixel generation
4. Priority comparison with background pixels

Sprite priority determines whether the sprite appears **in front of or behind the background**.

The PPU also implements **Sprite 0 hit detection**, which many NES games use for timing.

---

## Timing and VBlank Behavior

The PPU timing model follows NES hardware:

```
Visible scanlines: 0–239
Post-render scanline: 240
VBlank scanlines: 241–260
Pre-render scanline: 261
```

At the beginning of VBlank:

```
scanline 241, cycle 1
```

The PPU:

* Sets the VBlank flag
* Generates an NMI if enabled in `PPUCTRL`

Reading `$2002` clears the VBlank flag.

---

## Framebuffer Output

Rendered pixels are written to an internal framebuffer:

```
256 × 240 pixels
```

Each pixel is stored as a **32-bit RGB color** using the NES system palette.

The emulator's display system reads this framebuffer and renders it to the screen.

---

## Limitations and TODO

The PPU implementation is still under development.

Known limitations:

* Some fine scrolling behavior may require refinement
* Sprite overflow behavior may not perfectly match hardware
* Attribute timing accuracy may need verification
* Some edge-case timing behavior is not fully validated
* Advanced mapper graphics features are not yet supported

---

## References

NESDev PPU Programmer Reference  
https://www.nesdev.org/wiki/PPU_programmer_reference

NESDev Wiki  
https://www.nesdev.org/wiki/PPU