This page outlines the key requirements and scope for the beaverNES project. The requirements are split into two groups: functional and non-functional. As part of the minimally viable product, the functional requirements will be prioritzied and implemented before the non-functional requirements. 

## Project Requirements

**Functional Requirements**

- Central Processing Unit (CPU)
- Picture Processing Unit (PPU)
- Audio Processing Unit (APU)
- UI/UX
- ROM loading
- Input handling

**Non-Functional Requirements**

- Real-time gameplay at approximately 60 FPS
- Allow users to load and start a game within a minimal number of interactions
- Run on modern plateforms (Windows, Linux, Mac)
- Include mulitple input types for accessibility

## User Stories

- As a player, I want load an NES ROM, so that play a classic NES title.
- As a player, I want to configure my game settings, so that I can customize my gameplay.
- As a player, I want to save and load game states, so that I can continue where I left off.
- As a developer, I want to test emulator timing against known benchmarks, so that I know it is accurate.
- As a developer, I want to log performance metrics, so that I can identify performance bottlenecks.

## Scope

The scope objectives are broken into two groups, in-scope (this term) and out-of-scope. 

**In-scope**
- Implement functional NES CPU instruction set
- Implement stylistically appropriate UI/UX
- Support basic PPU rendering
- Implement basic APU sound channels
- Allow users to load ROMs via the UI
- Provide keyboard support

**Out-of-scope**
- Additional mapper support
- Additional accessibility features

## Risks (High-Level)

**Risks**

- Potential for errors surrounding the loading of unsupported ROM formats. 
- PPU and CPU interactions can result in distorted graphics and timing issues if either is not implemented correctly.