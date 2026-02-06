## Purpose

This page describes the high-level system architecture for the beaverNES emulator. It outlines the core components, how they interact, and the assumptions made for the design.The goal is to provide a visual model for the process flow of the system.

## Tech Stack

- Language: C
- Front end: Natively developed using SDL2 and SDL2_ttf
- Compiler: CMAKE
- Libararies: Native file system, TBD

## High Level Architecture

This section outlines the major components and how they work together.

**Core Components**

- CPU (6502)
- PPU
- APU
- Memory Bus
- ROM Loader
- Input Handler
- UI Layer

**Architecture Diagram**

![System Architecture Diagram](images/System_Architecture.png)

## Component Responsibilities

### CPU
- Executes 6502 instructions
- Reads/writes memory via the bus
- Synchronizes with PPU and APU timing

### PPU
- Handles background and sprite rendering
- Outputs frame buffer to UI

### APU

#### Description

The Audio Processing Unit (APU) is a core hardware component of the Nintendo Entertainment System (NES) responsible for generating all sound output. It operates by reading values written to specific memory-mapped registers by the CPU and uses those values to control how audio is produced.    

#### Audio Channels

The APU produces sound through five audio channels, each designed for a specific type of sound. By mixing these channels, the NES can create music, sound effects, and other audio cues used by ROMS.

**Channels:**
- Two Pulse Wave Channels: Both channels are used together to create melodies and harmonies. 
- Triangle Wave Channel: Used for bass lines. 
- Noise Channel: Used for percussion and sound effects. 
- Delta Modulation Channel: Plays sample-based audio for voice and complex sounds like recordings. 

#### Registers

The following register table informs the logic behind the `apu.c` `apu_write()` function. 

**Register Table:**

| Address      | Register Name       | 7654 321  | Function                                       |
|--------------|---------------------|-----------|------------------------------------------------|
| 0x4000       | Pulse 1 Control     | DDLC NNNN | Duty cycle, envelope, and volume control       |
| 0x4001       | Pulse 1 Sweep       | EPPP NSSS | Sweep unit configuration                       |
| 0x4002       | Pulse 1 Timer Low   | LLLL LLLL | Lower 8 bits of timer period                   |
| 0x4003       | Pulse 1 Timer High  | LLLL LHHH | Upper 3 bits of timer, length counter load     |
| 0x4004       | Pulse 2 Control     | DDLC NNNN | Duty cycle, envelope, and volume control       |
| 0x4005       | Pulse 2 Sweep       | EPPP NSSS | Sweep unit configuration                       |
| 0x4006       | Pulse 2 Timer Low   | LLLL LLLL | Lower 8 bits of timer period                   |
| 0x4007       | Pulse 2 Timer High  | LLLL LHHH | Upper 3 bits of timer, length counter load     |
| 0x4008       | Triangle Control    | CRRR RRRR | Linear counter control                         |
| 0x4009       | Unused              | ---- ---- |                                                |
| 0x400A       | Triangle Timer Low  | LLLL LLLL | Lower 8 bits of timer period                   |
| 0x400B       | Triangle Timer High | LLLL LHHH | Upper 3 bits of timer, length counter load     |
| 0x400C       | Noise Control       | --LC NNNN | Envelope and volume control                    |
| 0x400D       | Unused              | ---- ---- |                                                |
| 0x400E       | Noise Period        | L--- PPPP | Noise frequency and mode                       |
| 0x400F       | Noise Length        | LLLL L--- | Length counter load                            |
| 0x4010       | DMC Control         | IL-- FFFF | IRQ enable, loop flag, rate                    |
| 0x4011       | DMC Direct Load     | -DDD DDDD | Output level                                   |
| 0x4012       | DMC Sample Address  | AAAA AAAA | Sample start address                           |
| 0x4013       | DMC Sample Length   | LLLL LLLL | Sample length                                  |
| 0x4015 READ  | APU Status          | ---D NT21 | Control: DMC enable, length counter enables    |
| 0x4015 WRITE | APU Status          | IF-D NT21 | Status: DMC interrupt, length counter status   |
| 0x4017       | Frame Counter       | SD-- ---- | 5-frame write sequence, disable frame interrupt |  

#### `apu_write()` Register Interface

The NES APU is not controlled by a high level API. Instead the CPU communicates with the APU through register writes for registers `0x4000-0x4017`.  

Whenever a game wants to play a sound, adjust volume, or enable/disable channels it has to write a value into the APU registers.  

`apu_write()` is responsible for implementing the APU register interface and changing the internal audio state based on input from the CPU. Without accurate resgister emulation game music and notes would sound wrong or distorted.  

**Role in Emulation**

`apu_write()` does not generate audio samples directly, it updates channel properties that are used later to produce waveform outputs.

The overall flow is:
- CPU writes values to addresses in `0x4000-0x4017`
- `apu_write()` determines which register is being accessed
- Individual benefits are decoded from the written value
- The corresponding channel state is updated
- Future APU ticks use the updated parameters to generate audio

**Pulse Wave**

The current implementation supports both of the pulse wave channels: Pulse 1 `0x4000-0x4003` and Pulse 2 `0x4004-0x4007`. Each channel contains:  
- Duty Cycle
- Envelope Unit
- Sweep Unit
- Timer
- Length Counter

The switch-case statement handles writes to new values in this range and updates the channel properties accordingly.

**Special Registers**

There are two special registers in the APU, currently only register `0x4015` is implemented. This register handles enabling and disabling the different audio channels. 

### Memory Bus
- Routes the read and writes between emulator components
- Enforces NES memory mapping rules

### ROM Loader
- Parses NES ROMS in the iNES format
- Initializes correct mapper 

### Input Handler
- Maps keyboard/controller input to the NES controller state

### UI/UX
- Displays output from the PPU
- Handles APU output
- Handles user actions (load ROM, Pause, Reset)

## Process Flow

**Startup Flow**
1. User launches emulator
2. UI initializes main window, audio, and input systems
3. User navigates UI and selects a ROM file
4. ROM loader parses and loads game data
5. Emulator core initializes CPU, PPU, APU
6. Emulation loop begins

**Runtime Flow**
- CPU executes instructions
- Memory is routed through the bus
- PPU renders graphics per frame to the UI
- APU generates audio samples to the UI
- UI renders frame output and plays audio
- Input is polled and applied to each frame

**User FLow**
1. Launch emulator
2. Select ROM from system file picker
3. Game starts automatically
4. Player interacts via input devices

## Key Assumptions
- ROMs are valid iNES files
- Emulation accuracy is prioritized over cycle perfect behavior
- Emulator runs on modern desktop plateforms with sufficient performance

## Additional Links/Resources

