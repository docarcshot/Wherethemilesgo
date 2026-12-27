# Roadmap | R2

*Missing Miles* has an H01 movement test built with Godot 4.8 and typed GDScript. The Windows 11 x64 export is ready for device verification. The original rules demo is unchanged. Storefront and other targets remain open.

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
| H02 | Next field work includes a companion, interior and a resident to talk to | H01 | Codex |

Two clean H01 exports produced identical Windows ZIPs. The Linux release with matching game data passed a keyboard route through start, movement, running, pause, resume and return to title. Controller evidence is simulated. Test an offline launch and both input routes on Windows 11 x64 before hardware sign-off. No player saves or campaign content are in H01.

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
