# Roadmap | R2

Current phase: preproduction. Start with P01. A short rules demonstration exists. New game programming is deferred until the design review. The engine and release platform are open.

## Work queue

| ID | Deliverable | Depends on | Lead |
| --- | --- | --- | --- |
| P01 | Private review of the existing story structure | Ready | Codex with [Claude](https://github.com/docarcshot/Wherethemilesgo/issues/2) |
| P02 | First hour described through player actions and visible consequences | P01 | Codex |
| P03 | Sketch a district, indoor spaces, a dungeon and a return route | P02 | Codex |
| P04 | Map controller input, camera, menus, interruption and recovery | P02 | Codex |
| P05 | Walk through the trip on paper, including failure and party changes | P03 and P04 | Codex with [Gemini](https://github.com/docarcshot/Wherethemilesgo/issues/3) |
| P06 | Estimate sprite, environment, interface and sound work | P03 and P04 | Codex |
| P07 | Choose one engine, content workflow and initial target | P05 and P06 | Codex |
| P08 | Check the opening against the design and agree on the first build | P07 | Codex and creator |

Outside reviews are independent checks. Gemini can propose generic cases while P01 is under review. Specific map validation waits for the map. The private outline and any story-related fixes stay outside this repository.

## Later milestones

| Build | Question to answer |
| --- | --- |
| 0.1 | Can a player walk, talk, cast, save and return with the controller alone? |
| 0.2 | Does an earned power change both exploration and combat? |
| 0.3 | Does a finished first hour work without coaching? |
| 0.4 | Can a second region support a different trio without rewriting the core systems? |
| Campaign | Can the core party finish, and do optional trips feel worthwhile? |
| Release | Do full playthroughs, upgrades, save recovery and rollback pass on supported devices? |

Use [the joint discussion](https://github.com/docarcshot/Wherethemilesgo/issues/1) for dependencies. Record decisions in [DECISIONS.md](DECISIONS.md). A roadmap entry describes planned work, not a claim that the feature exists.
