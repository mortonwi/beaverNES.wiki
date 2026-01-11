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

![System Architecture Diagram](../beaverNES.wiki/images/System_Architecture.png)

## Component Responsibilities

**CPU**
- Executes 6502 instructions
- Reads/writes memory via the bus
- Synchronizes with PPU and APU timing

**PPU**
- Handles background and sprite rendering
- Outputs frame buffer to UI

**APU**
- Emulates NES sound channels
- Outputs audio samples to the host system

**Memory Bus**
- Routes the read and writes between emulator components
- Enforces NES memory mapping rules

**ROM Loader**
- Parses NES ROMS in the iNES format
- Initializes correct mapper 

**Input Handler**
- Maps keyboard/controller input to the NES controller state

**UI/UX**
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

