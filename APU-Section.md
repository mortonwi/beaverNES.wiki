# APU (Audio Processing Unit)

### Description

The Audio Processing Unit (APU) is a core hardware component of the Nintendo Entertainment System (NES) responsible for generating all sound output. It operates by reading values written to specific memory-mapped registers by the CPU and uses those values to control how audio is produced.    

### Audio Channels

The APU produces sound through five audio channels, each designed for a specific type of sound. By mixing these channels, the NES can create music, sound effects, and other audio cues used by ROMS.

**Channels:**
- Two Pulse Wave Channels: Both channels are used together to create melodies and harmonies. 
- Triangle Wave Channel: Used for bass lines. 
- Noise Channel: Used for percussion and sound effects. 
- Delta Modulation Channel: Plays sample-based audio for voice and complex sounds like recordings. 

### Registers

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

### `apu_write()` Register Interface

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

**Triangle Wave**

The current implementation supports the single triangle wave channel spanning: `0x4008-0x400B`. This channel contains:  
- 32-Step Sequencer
- Linear Counter
- Timer
- Length Counter

The switch-case statement handles writes to new values in this range and updates the channel properties accordingly.

**Noise**

The current implementation supports the single noise channel spanning: `0x400C-0x400F`. This channel contains:  
- LFSR Unit
- Envelope Unit
- Timer
- Length Counter

The switch-case statement handles writes to new values in this range and updates the channel properties accordingly.

**DMC**

The current implementation supports the delta modulation channel spanning: `0x4010-0x4013`. This channel contains:  
- Shift Register
- Output Accumulator
- Sample Buffer
- Loop/IRQ Unit
- Timer

The switch-case statement handles writes to new values in this range and updates the channel properties accordingly.

**Special Registers**

There are two special registers in the APU, `0x4015` and `0x4017` both of which are implemented. `0x4015` handles reads for the DMC. `0x4017` handles the internal timing with the frame counter.