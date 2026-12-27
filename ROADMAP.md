# Roadmap | R2

*Missing Miles* has an H03 practice build in Godot 4.8 and typed GDScript. The companion can travel beside the player, fall into line in narrow areas, join conversations and look at nearby objects without activating them. Windows 11 x64 device verification is open. The original rules demo is unchanged. Storefront and other targets remain open.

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
| H02.5 | Free companion movement exported. Route, proximity, interruption and recovery tests passed | H02 | Codex |
| H03 | Both travelers animated. Field gestures, alignment and interruption checks passed | H01 | Codex |
| H04 | Next, test field spell aiming, preview, cancel, commit and undo on the practice map | H02 | Codex |

In H03 both travelers walk, idle, turn and signal. Scout briefly marks nearby interactions in the direction the player faces. Nothing activates on its own. All 108 poses passed foot alignment checks. A movement test covered 435 stops. The travelers can still overlap briefly when passing. Two clean exports produced identical Windows ZIPs. A keyboard route on Linux with matching game data passed at 720p and 1080p. The field suite ran 100 round trips split between keyboard and simulated controller events. Hardware checks remain open for offline launch on Windows 11 x64, keyboard and a physical pad. This test area contains no campaign content or persistent saves.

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
