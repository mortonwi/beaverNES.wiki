This page outlines the agreed-upon development standards for the beaverNES development team. These standards define how the team communicates, writes and reviews code, tests functionality, manages releases, and uses CI/CD to ensure consistency during development. 

## Team Communication Standards

The beaverNES team follows the CS 46X communication policy, with the following standards:

- Primary communiction channel: Discord
- Code and progress tracking: GitHub
- Meetings: Weekly meetings on Mondays
- Issues: Any delays, blockers, or issues must be communicated ASAP
- Decisions: Major decisions are documented in design notes and discussed in weekly meetings

## Coding Standards

To maintain a consistent and readible code base, the following code standards have been decided for the project:

- Language: C++
- Style guide: [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
- Linting: Writing and static checks should be addressed where practical
- Commenting: Public interfaces and complex logic must be commented

## Testing Plan

**What We Test**

- Unit tests: Each major component requires developer-owned tests prior to integration
- Integration tests: Performed after components are merged
- Manual tests: Used to validate complex behavior such as the UI/UX

**How to Run Tests**

```
# unit tests
TBD

# integration tests
TBD

# full test suite
TBD
```

## Branching and Release

- Branch model: GitHub-inspired
- Branch naming: Component based branches
- Development Policy: Non-functional components are developed on seperate branches and not integrated until basic functionality has been implemented

## Coding Review
- Pull requests: Required for all merges to the main branch
- Large changes: Major emulator components or changes are discussed by the team before integration.

## CI/CD Pipeline
- CI/CD plateform: GitHub Actions
- Pipeline triggers: Pull requests and merges into the main branch
- Ownership: Component developers are responsible for writing and maintaining automated tests for their code