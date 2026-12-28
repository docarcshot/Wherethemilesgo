# Roadmap | R2

*Missing Miles* has an H04.1 practice build in Godot 4.8 and typed GDScript. The practice map supports two travelers, conversations, a moving resident and a field spell that changes where people can walk. Windows 11 x64 device verification is open. The original rules demo is unchanged. Storefront and other targets remain open.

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
| H04 | Field spell exported. Aiming, cancellation, undo, route changes and resident response tested | H02 | Codex |
| H04.1 | Resident arm animation corrected. All 20 poses passed alignment and silhouette checks | H04 | Codex |
| H04B | Next, add one visible turn-based practice encounter. Check pass previews, cancellation, retreat, loss, retry and victory | H03 and H04 | Codex |
| H05 | Save and reload a separate practice profile. Check safe return, interrupted writes and duplicate outcomes | H04B | Codex |
| H06 | Check held inputs, controller reconnects, remapping, text size, focus, reduced motion and repeated transitions | H03 and H05 | Codex |
| H07 | Observe a new player completing the full practice route without coaching. Resolve blockers | H06 | Codex and creator |
| H08 | Measure 50 round trips and the time to build a new room. Measure frame pacing and retain a save for migration tests | H07 | Codex |

H04 passed tests for both directions of travel, both motion settings, keyboard and simulated controller input. An illegal target preserves the selection and explains the problem. The player can preview both changes before casting and undo the transfer until first use. A resident using the result temporarily delays undo. Leaving and returning preserves the change during the session. Two clean exports produced identical Windows ZIPs. The matching Linux releases passed the keyboard route at 720p and 1080p. Windows 11 x64, a physical pad and a fresh player still need verification. The build has no campaign content or persistent saves.

H04.1 is the baseline for H04B. The animation patch leaves gameplay unchanged. The original and restored source produced matching Windows packages. Native Windows and physical controller checks remain open.

## Next handoff

For H04B, show the incoming attack, remaining command and reaction cost before confirming a pass. Compare a safe catch with one that leaves the receiver exposed. Cancel without spending anything. Clear a threat if the attacker falls first. Verify a safe return with the shortcut both open and closed. Test comprehension with the sound muted and separately with the screen hidden. Record player observations separately from automated checks.

Claude's private revision can proceed alongside H04B. Codex reviews the return before integrating changes. Keep the five-to-ten-minute practice route separate from the campaign. The [audio register](https://github.com/docarcshot/Wherethemilesgo/pull/5) has been checked against the private files. Audition and music selection remain open.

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
