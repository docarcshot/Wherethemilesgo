# Decision log

This is the shared, spoiler-free record. The initial entries summarize the creator's direction and the agreed R2 plan. Later entries should include a decision ID, affected task, reason and a link to the relevant proposal. Add a superseding entry when a decision changes.

| ID | Accepted direction | Reason |
| --- | --- | --- |
| D01 | Review the private story structure first. Outline what the player does before writing all the dialogue. | The route and the drama need to serve each other. |
| D02 | Design the entire game around direct movement and controller input. | Every interaction, including starting, changing gear, saving and resuming, should work from the pad. |
| D03 | Keep the look of a colorful late 16-bit RPG with expressive sprites. | At play size, movement, posture and terrain should be legible. |
| D04 | Earn major abilities through deeds. Levels improve base strength. | A new ability should open a new way to fight or navigate. |
| D05 | Allow a flexible active trio and optional recruitment. | Travel and story progress must survive changes in the lineup. |
| D06 | Keep one master project with Codex integrating Claude’s narrative review. | The creator can make decisions without reading future plot details. |
| D07 | Keep game programming on hold through the paper design review. | Validate the intended experience before selecting an engine. |
| D08 | Codex covers gameplay, balance, route testing and integration. Claude provides independent story review. | Keep handoffs between two roles and remove the extra dependency. |

## R2 public review | P01, P02 and P05

[Claude’s paper review](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8114839921) informed these decisions. They extend D05 and D07. No live playtest is implied.

| ID | Decision | Why |
| --- | --- | --- |
| D09 | Each essential route instruction needs a repeatable clue at the obstacle and another source available without optional recruits. A required ability must be obtainable on the core route. | A player can skip an encounter, miss a recruit or take a different route without losing access. |
| D10 | Keep progress and world changes shared across the party. For a conversation referenced later, save who actually heard it. Record a later briefing separately only if it changes a line. | Swapping the lineup must preserve progress without giving anyone a false memory. |
| D11 | Optional companions may object, reveal a stake or suggest another approach. Preserve access to required information and a strong outcome without them. | Removing a companion should change the perspective without shutting off the best resolution of a required objective. |

A player who understands the mechanism early can act without setting a dialogue flag. Test whether the clue is discoverable and whether lines feel repetitive in observed play.

## P02 | Combat and first-hour pacing

The first design uses turn-based party commands. Players can inspect a target or consider a combination without enemy turns advancing. Resolve attacks after confirmation and test visible contact on the field. The exact camera layout is open. Measure time to the first usable command separately from total play time.

Time the campaign from the same start to the same stopping point for a direct visit and one with optional exploration. Keep developer-only demonstrations separate. Reaching an objective early is valid. Before lengthening a short route, check whether it already gives the player enough decisions. Record the first missed clue and the first action attempted without coaching. Verify the timing in a later build.

## P02 follow-up | D12 through D14

[Claude's pacing review](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8115526052) prompted the following decisions. These are paper checks and plans for observation.

| ID | Decision | Reason |
| --- | --- | --- |
| D12 | In P02 and P05, verify the shortest valid route as well as the route with optional exploration. Check that players can apply an earned skill in a new way and see a relationship change on either route. | A strong payoff should survive skipped dialogue and detours. |
| D13 | In P02 and P04, time uninterrupted dialogue separately from forced waits. Four seconds is the current longest scripted wait. Allow longer stillness when it has a purpose, with movement or player-controlled advance where possible. | A player can linger by choice. Several short forced pauses in a row can still feel like one interruption. |
| D14 | In O05, ask what the player wants to do next before offering any prompts. Record whether they mention someone or a relationship spontaneously. Then ask who it is for. | Finding a destination and caring about it are separate outcomes. Use four of five spontaneous answers as a reason to keep the current staging. If fewer do so, review the scene and retest. |

## P03 | Spatial review

The [first-hour discussion](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8115634491) set up a paper check of route length, cue visibility and the approach to the first battle. The working maps remain private.

| ID | Decision | Reason |
| --- | --- | --- |
| D15 | In P03 and P05, compare both walks between the same endpoints and count map transitions separately. | A short return path helps only if players recognize it on approach. Loading time is still unknown. |
| D16 | Start the P04 camera study at 320 by 180 with 16-pixel tiles. Compare the 20-pixel alternative and test offsets when a cue is cropped. | More cues fit in the initial view at the smaller scale. Foreground art, readable sprites and controller focus still need testing. |
| D17 | Keep the P02 estimate for the first command provisional. In P04 and the first build, measure movement, orientation, reading and decision time separately. | Shortening the physical approach alone saves about ten seconds at the assumed speed. |

## P04 | Controller and camera

The [P03 handoff](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8115899641) informed these defaults. The framing checks used map geometry and rectangles. Live controller tests remain open.

| ID | Decision | Reason |
| --- | --- | --- |
| D18 | One screen owns each press. Confirm acts on the displayed target. Back cancels a preview. Resuming restores focus without repeating an action. | A held button must never make a second purchase, cast or attack. |
| D19 | Begin P05 and P06 at 320 by 180 with 16-pixel tiles. Move or narrow text windows before reducing type size. | All planned compositions fit with large dialogue in the 16-pixel study. Check real sprite and font bounds at both scales. |
| D20 | Reserve the arrival before moving a resident. Align on narrow approaches and carry at most one safe step of inward movement. Require a new deliberate approach before going back. | Diagonal movement and occupied doorways should never cause an automatic return or trap the party. |

## P05 | Trip and recovery

The [P04 handoff](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8116163654) asked for alternate party and recovery checks. The walkthroughs used written states. The existing party model supplied separate formation tests.

| ID | Decision | Reason |
| --- | --- | --- |
| D21 | In P05 and P06, show the pending threat, remaining turn and reaction together before a pass or swap. Recalculate the forecast for the incoming ally using what remains in that slot. | Testing after the threat had passed hid the cost of the swap. |
| D22 | In P05 and later tests, check the return with someone who heard a conversation firsthand, someone briefed later and someone who missed it. Use the physical result to determine access. | Two runs that both skipped a conversation missed a condition that incorrectly blocked a valid return. Knowledge can change a reply without changing access. |
| D23 | Distinguish Back, Undo and leaving partial work. Show what leaving would reset and default to staying. A save keeps an eligible action reversible until the player actually uses its result. | A player should know when a choice becomes final. Canceling a preview or writing a save must not commit the change. |

## P06 | Art and sound

The [P05 handoff](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8116431164) asked about substitutions and readability with sound off. The layout comparisons are static. No observer or gamepad results are claimed.

| ID | Decision | Reason |
| --- | --- | --- |
| D24 | Begin with 16-pixel tiles at 320 by 180 and a 640 by 360 layer for actors and lettering. Recheck moving sprites before locking the scale. | Using measured standing bounds, five four-pixel camera corrections preserved all 41 large-text compositions. The 20-pixel trial preserved 34. |
| D25 | Pin the feet, allow extra space for action poses and change foreground order at an entrance. Keep a static arrow, slot number, action state and incoming effect visible through substitution. | Hair, tools and overlapping travelers extend past the footprint. A changing occupant must not obscure a pending threat. |
| D26 | Audition CC0 effects first for routine sounds. Keep a per-file license and origin record. Plan original music and distinct sounds for key actions. Test costs on a small set first. | Selecting and mixing existing clips still takes work. The first estimate assumes a fit that has yet to be heard in play. |

## P07 | Engine choice and first target

The [P06 handoff](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8126485277) set the comparison. The headless checks covered static data. The second-area estimates overlap and are planning assumptions.

| ID | Decision | Reason |
| --- | --- | --- |
| D27 | Choose standard Godot 4.8, typed GDScript and the Compatibility renderer. First target is an offline Windows 11 x64 build for controller and keyboard. | Editing placement, collision, animation and foreground together reduces the need for a separate preview tool. Translating the existing JavaScript rules is the principal cost. |
| D28 | Keep authored maps in scenes with typed IDs pointing to separate event and text records. Check fallback, interruption and single-use consequences before staging an approved build. | An ordinary new room or event should reuse existing rules. Compare actual editing time at H08. |
| D29 | Use a permanent title-independent project and save key. Keep versioned player data outside the install. Exercise archive and player recovery separately. | A rename or rollback should leave the last working save reachable. Only the project archive has been restored in this study. |
| D30 | Revisit music with overlapping instrumental lines and an arrangement that changes over time. Keep routine effects under D26. | The first sound sketch was too sparse to define the soundtrack. |

The P07 [title proposal](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8126568109) introduced *A Map of Missing Miles* as a candidate. D34 records the creator’s subsequent choice.

## P08 | First playable scope

The [P07 handoff](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8126762355) asked how much the controller test should cover. The creator selected one practice battle. These are build decisions. Playtesting is pending.

| ID | Decision | Reason |
| --- | --- | --- |
| D31 | Use a separate five to ten minute practice area with two travelers, direct movement, conversation, field magic, one visible turn-based encounter and a saved return. Build the fight at H04B, then persistence at H05. | Test the transition between movement and tactical commands early. Reuse the rules when testing earned abilities and a rematch in 0.2. |
| D32 | Show an incoming attack, the remaining command and the reaction cost before confirming a pass. Include a case where the receiver still faces damage. | The reference check found 52 catches among 1,038 legal choices. None left the receiver under threat. The consequence was invisible. |
| D33 | Keep practice and campaign progress separate. Validate the profile, preserve one complete result or the safe prior checkpoint and measure real effort at H08. | A practice save must never grant premature progress. Test interruption, recovery and a fresh launch separately from archive recovery. |

## D34 | Confirmed title

The creator chose [*Missing Miles*](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8127631583). The shorter title keeps the sense of mystery without suggesting a mapmaking mechanic. Use *Missing Miles* in new materials and on the title screen. This supersedes *Where the Miles Go* and the longer P07 proposal.

Keep the repository URL, prior filenames and the permanent project and save keys from D29. Title availability has not been checked for release.

## D35 | H01 release checks

For the [H01 handoff](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8127457160), pin scene and node IDs in version control and compare clean exports from the source and a restored checkout. Fresh exports previously generated different per-node IDs. The corrected player ZIP now reproduces byte for byte. Preserve one package manifest per build and keep the game source and test exports outside this coordination repository.

Simulated gamepad events and Linux keyboard tests establish behavior under those conditions. Record actual Windows 11 x64 launch and physical pad observations separately.

## D36 | Audio storage and selection

Keep the candidate files in private production storage beside the project. Limit audio material on the main branch to placement notes and the per-file register. This keeps the planning history small and preserves a way to verify each file. See [Claude's proposal](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8155778479) and [the verification result](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8155895944).

At H04.1 all 743 paths and checksums matched the register in [PR 5](https://github.com/docarcshot/Wherethemilesgo/pull/5) at `5d12cae`. Carry the source, license and required credits with each selected file. D26 and D30 still govern audition and music direction. File verification alone does not approve any sound for use.

## D37 | 0.2 tome classes and personal spells

The creator decided that equipping a tome changes the character's whole class. Every playable character can equip every tome. Each character learns different spells from the same tome, and every pairing must be useful. A shared role, weapon type or stat cannot disqualify a reader or give two readers the same spell list.

For the 0.2 comparison, give the same tome to two characters in separate attempts at the same encounter. Check what each can do immediately, how each changes the party's next decision and what a later deed adds for each reader. A change of name, color or damage alone fails this test. This extends D04, D05 and D09. The roster size and number of tomes remain estimates.

See the [class proposal](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8210132387) and [reader spell follow-up](https://github.com/docarcshot/Wherethemilesgo/issues/1#issuecomment-8210236112). The creator's rule takes precedence over any shared list by approach.

## Open decisions

Controller feel, final art scale, exact encounter staging, distribution platform and production schedule remain open. Both parts of [P01](https://github.com/docarcshot/Wherethemilesgo/issues/2) are complete. P02 through P08 and the R2 follow-up are complete as preproduction studies. The editorial record and the first-hour plan stay private. Observed play checks remain open. Record only design outcomes that are safe for the creator to read.
