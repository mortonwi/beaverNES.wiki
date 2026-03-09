# User Guide

## Purpose
This guide is designed to instruct users on the correct way to download, install, and use beaverNES. 

## Downloading beaverNES

1. Navigate to the main branch on the source repository ([Link](https://github.com/mortonwi/beaverNES)).

2. Click on the "Releases" tab on the right side of the page. 
![Releases Location](images/Releases.png)
*Figure 1: Releases Location on GitHub*

3. Download the latest release for your operating system under the “Assets” tab of a release. 
![Assets Location](images/Assets.png)
*Figure 2: Assets Location on GitHub*

4. Extract the `.zip` file.

## Running beaverNES with Compatible ROMs

beaverNES currently only supports NES ROMs that use either mapper0 or mapper2. Other ROM types are currently not supported. 

1. Navigate to the folder containing beaverNES. 

2. Open the folder in a terminal or command prompt. 

3. Run the following command: `./beaverNES Path/To/Rom`     
    1. Replace ‘Path/To/Rom’ with the full path to a compatible NES ROM file. 

4. If the emulator does not launch, please refer to the [Troubleshooting](#troubleshooting) section below. 

5. Enjoy emulating NES classics!

![Donkey Kong on beaverNES](images/Game.png)
*Figure 3: Donkey Kong Running on beaverNES*

## Controls

The current beaverNES control scheme maps keyboard input to the classic NES controller layout. Customizable controls are planned for a future update. 

The diagram below shows the default keyboard mapping: 

![beaverNES Control Scheme](images/Control_Layout.png)
*Figure 4: beaverNES Keyboard Control Scheme*

## Troubleshooting

BeaverNES does not start / command not found: 
- Make sure you are in the correct folder where beaverNES is located. 

ROM not loading: 
- Only mapper0 and mapper2 ROMs are supported.

Graphics or sound issues: 
- Ensure your system supports SDL2 libraries (Windows/Mac/Linux). 
