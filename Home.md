## What is beaverNES?

beaverNES is a Nintendo Entertainment System (NES) emulator designed for PC. It accurately replicates the behavior of the original NES hardware on modern systems. The project focuses on recreating thr NES's core components which include the CPU, PPU, and APU so users can experience classic games as closely as possible to how they originally ran on real hardware. 

By accurately emulating the orignal hardware, beaverNES aims to provide a faithful and reliable NES gaming experience while remaining as accessible as possible.

## What is beaverNES for?

beaverNES is designed to do the following:

- Allow users to run original NES game ROMS on modern hardware
- Preserve classic games
- Allow users to easily pause and resume previous game sessions

## What probblem does beaverNES solve?

The original NES systems and game cartridges are old and are degrading over time. This makes acquiring and maintaining functioning systems increasingly rare and expensive. As hardware continues to fail with age, the ability to play classic titles becomes more limited. Modern plateforms do not natively support NES softare, preventing users from experiencing these games as originally intended.

beaverNES addresses these problems by offering an emulation plateform that preserves compatitbility with existing NES titles while running on modern hardware. This ensures that classic NES games remain playable and accissible to users in the future.

## What does success look like?

This project will be considered successful if the emulator can load and run commercial NES ROMs with accurate CPU, PPU, and APU behavior. The output should be presentable and useable on a modern PC.

Functionality Checklist:
- [ ] CPU
- [ ] PPU
- [ ] APU
- [ ] UI
- [ ] ROM Loading
- [ ] Input Handling
- [ ] Mapper Support
 
**Team Standards for Development**

The following headers outline our teams agreed-upon standards for CS 46X.

**Team Communication Standards** 
- Group communication will take place over Discord.
- All code changes will be documented in GitHub.
- Teammates will partcipate in weekly meetings (Mondays @ 5pm)
- Team members are expected to communicate about any projects delays or issues ASAP.

**Coding Standards** 
- The emulator will be C++ based.
- Expected to follow the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).

**Testing Plan & How to Run Tests** 
- Each major compoenent will have developer-owned unit tests prior to integration.
- Integration testing will be performed after compoenents are merged.
- Manual testing will be used to validate UI behavior and input responsiveness.

**Branching & Release** 
- Git flow, versioning, tagging, release checklist.
- Each non-functional or in-progress component will be developed on its own branch and merged when it meets basic functionality.
- Versioning and tagging will be used to mark stable milestons and releases. 

**Coding Review**
- Pull requests will be reviewed by another team member prior to integration. 
- Merge requests for large emulator components will be discussed by the development team before integration.
- Code reviews can be requested on a case-by-case basis.

**CI/CD**
- This project uses the GitHub Actions CI/CD pipeline to conduct automated testing.
- Automated tests run on every pull request and main branch merge.
- Component developers write and maintain tests for their own code.

**Requirements & Scope**

Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

**System Design (with diagrams)**

The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

**Developer Setup & Project Conventions**

[TBD] Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

**Decision Log (short design notes)**

**10/3/2025**
- Question: What language should we use?
- Options: Rust, Python, C++
- Decision: C++
- Author: Team
- Reasoning: There are a lot of well documented examples of NES emulators that use C++. If we ever get really stuck, this gives us the ability to explore solutions referencing the same language.

**Release Plan & Notes (milestones/demos)**

[TBD] For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

**Handoff, Reflection, and Future Work**

[TBD] Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.