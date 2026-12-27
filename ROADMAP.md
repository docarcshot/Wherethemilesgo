# Roadmap | R2

*Missing Miles* has an H02 practice build in Godot 4.8 and typed GDScript. Two travelers can explore connected outdoor and indoor spaces and talk to a moving resident. Windows 11 x64 device verification is open. The original rules demo is unchanged. Storefront and other targets remain open.

## Work queue

| ID | Deliverable | Depends on | Lead |
| --- | --- | --- | --- |
| P01 | Private structural review complete | Existing outline | Codex with [Claude](https://github.com/docarcshot/Wherethemilesgo/issues/2) |
| P02 | First-hour paper plan and route review complete | P01 | Codex |
| P03 | Spatial atlas and route checks complete on paper | P02 | Codex |
| P04 | Controller, camera and interruption studies complete on paper | P02 | Codex |
| P05 | Two paper walkthroughs, party changes and recovery checks complete | P03 and P04 | Codex |
| P06 | Art, framing and sound studies with scope estimates complete | P03 and P04 | Codex |
| P07 | Engine, authoring workflow, first target and recovery plan selected | P05 and P06 | Codex |
| P08 | Review complete. The creator selected one practice battle for 0.1 | P07 | Codex and creator |
| H01 | Movement test exported. Windows and physical controller verification open | P08 | Codex and creator |
| H02 | Two-room field test exported. Keyboard route and simulated controller checks passed | H01 | Codex |
| H03 | Next, test both travelers at play size through idle, walking, turning and a field action | H01 | Codex |

Two clean H02 exports, including a build restored from the source backup, produced identical Windows ZIPs. The Linux release with matching game data passed the keyboard route at 720p and 1080p. Automated tests covered 50 round trips on each input path using keyboard events and a simulated gamepad. The party kept one companion throughout. Test both input paths offline on Windows 11 x64 with a physical controller before hardware sign-off. H02 contains no campaign content or persistent saves.

For 0.1, target five to ten minutes in a separate practice area with two travelers. Add one visible turn-based encounter at H04B before persistent saves at H05. Test a risky pass, cancellation, victory, retreat and retry. Observe a fresh player without coaching at H07. At H08 compare actual room editing time, movement and performance with the estimates. Keep music direction open.

## Later milestones

| Build | Question to answer |
| --- | --- |
| 0.1 | Can a player walk, talk, cast, fight, save, quit and return with the controller alone? Watch whether players who skip the first conversation can find the clue at the obstacle. |
| 0.2 | Does a newly earned power change exploration and a rematch? Check a party change and an older practice save. |
| 0.3 | Does a finished first hour work without coaching? Observe whether repeat visits and changed lineups produce redundant dialogue. |
| 0.4 | Can a second region support a different trio without rewriting the core systems? |
| Campaign | Can the core party finish, and do optional trips feel worthwhile? |
| Release | Do full playthroughs, upgrades, save recovery and rollback pass on supported devices? |

Use [the joint discussion](https://github.com/docarcshot/Wherethemilesgo/issues/1) for dependencies. Record decisions in [DECISIONS.md](DECISIONS.md). A roadmap entry describes planned work, not a claim that the feature exists.
