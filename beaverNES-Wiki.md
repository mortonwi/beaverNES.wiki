**beaverNES Project Overview & Goals**

Original Nintendo Entertainment Systems (NES) and game cartridges degrade over time, making systems increasingly rare and expensive. As hardware continues to fail with age, the ability to play classic NES titles becomes limited. Modern computing platforms lack the support for these legacy systems, preventing players from experiencing original games as intended. 

The beaverNES project proposes the development of a PC-based NES emulator that replicates the behavior of the original NES hardware. The emulator will benefit retro gaming enthusiasts and developers by preserving compatibility with existing NES titles and by providing a reliable platform for playing and preserving classic games on modern systems.

The project is considered successful if the emulator can load and run commercial NES ROMs with accurate CPU, PPU, and APU behavior. The output should be presentable and useable on a modern PC.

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