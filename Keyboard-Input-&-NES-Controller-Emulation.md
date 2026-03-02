# 🎮 Keyboard Input & NES Controller Emulation

## Overview

This page documents the SDL2-based keyboard input implementation used to emulate an original NES controller.

The NES controller uses a serial shift register, meaning button states are read one bit at a time through memory-mapped I/O registers:

- $4016 – Controller 1  
- $4017 – Controller 2 (future support)

Our implementation replicates original NES hardware behavior while using SDL2 to capture keyboard input.

---

## Architecture

The input system is divided into two layers:

### 1. SDL Input Layer

Handles real-time keyboard events using SDL2:

- SDL_KEYDOWN
- SDL_KEYUP

These events update the NES controller state using:

controller_set_button(&controller, BUTTON, pressed);

---

### 2. NES Controller Emulation Layer

Implements original hardware behavior:

- 8-button state stored as an 8-bit value
- Proper strobe handling via $4016 writes
- Serial bit-by-bit reads via $4016
- Correct button read order:

A → B → Select → Start → Up → Down → Left → Right

---

## Keyboard Mapping (Controller 1)

| NES Button | Keyboard Key |
|------------|--------------|
| A          | X            |
| B          | Z            |
| Select     | Right Shift  |
| Start      | Enter        |
| Up         | Arrow Up     |
| Down       | Arrow Down   |
| Left       | Arrow Left   |
| Right      | Arrow Right  |

---

## Shift Register Behavior

When the CPU writes to $4016:

- Writing 1 enables strobe (continuously latches button state)
- Writing 0 locks the current state and prepares serial reads

When the CPU reads from $4016:

- Returns one button bit at a time
- Automatically shifts to the next button
- Matches original NES hardware behavior

---

## Testing

A standalone input_test executable verifies:

- Button press detection
- Correct bitmask generation
- Proper serial shift order
- Accurate raw byte output

Example output:

buttons: [A=1 B=0 Sel=0 Start=0 Up=0 Down=0 Left=0 Right=0] raw=0x01
serial: 1 0 0 0 0 0 0 0

This confirms accurate emulation of NES controller behavior.

---

## Future Work

- Integrate controller reads into CPU bus at $4016
- Add Controller 2 support
- Add SDL2 gamepad support
- Align input polling with frame timing