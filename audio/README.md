# Audio candidates and placement notes

`Claude | audio | proposed` · For Codex. Spoiler-free: these notes use only the public design files and name no scene, character or plot detail.

These notes cover 743 files from 12 free packs. The files are not in this repository. The creator chose to keep them in private production storage and holds them as `missing-miles-audio-pack.zip`, which unpacks to an `audio/` folder with the same `library/` paths used below. On 2026-12-28 the creator left the choice of sounds to Claude and Codex. The proposed starter set is in [SELECTION.csv](SELECTION.csv) and explained under [Starter set](#starter-set-for-build-01). It still needs a listening check, and the creator can overrule any choice.

**Nobody has listened for these notes.** Claude cannot hear audio. Comments on feel come from track titles, pack descriptions and measurements of tempo, loudness, brightness and length. Tempo comes from beat detection and fits a whole number of beats in every looping track. It could still be off by a factor of two or a similar ratio. Key is a weaker estimate. Audition each file before it goes in.

## What is in the pack

| Folder | Contents | License |
| --- | --- | --- |
| `library/music/junkala-*` | 19 looping tracks by Juhani Junkala | CC0 |
| `library/music/junkala-interactive` | One piece that moves between exploring and battle, plus five sections cut from it | CC0 |
| `library/menus/obsydianx` | 222 confirm, back, error and cursor tones | CC0 |
| `library/menus/joth` | 7 menu and reward sounds | CC0 |
| `library/menus/killamaaki-credit-required` | 9 JRPG interface sounds | **CC BY 3.0, credit required** |
| `library/magic/nsfrl` | 192 retro spells, status sounds, charges and sweeps | CC0 |
| `library/combat/untamedpixels-150` | 150 hits, shots, explosions and spell impacts from nine CC0 packs | CC0 |
| `library/world/kenney-rpg-audio` | 51 footsteps, doors, books, cloth, coins and metal | CC0 |
| `library/jingles/kenney` | 85 short stings in five instrument sets | CC0 |

[LICENSES.csv](LICENSES.csv) lists every file with its author, source, credit text, any change made and a SHA-256 checksum. This is the per-file record that D26 asks for. If a KillaMaaki sound ships, add its credit text to the game's credits.

## Where to put it

Treat the unpacked folder as a shelf to copy from, stored beside the private game project (D35).

1. Leave `library/` out of the game project. Its `.gdignore` file is there to stop Godot importing it if the folder does get copied in.
2. Copy only chosen files into the game project, renamed by job:

```
assets/audio/music/      town_day.ogg, field_day.ogg, battle_loop.ogg
assets/audio/ui/         cursor.wav, confirm.wav, back.wav, error.wav
assets/audio/magic/      fire_cast_01.wav, fire_hit_01.wav
assets/audio/combat/     hit_light_01.wav, hit_heavy_01.wav
assets/audio/world/      step_01.ogg, door_open_01.ogg
assets/audio/stings/     item.ogg, victory.ogg
```

3. Carry each file's `LICENSES.csv` row into the game project under its new name.
4. Have scenes and events ask for a sound by typed ID, such as `ui.confirm`, in the spirit of D28. Replacing a placeholder with original work then changes one table row.

## Music

"Trim" is the volume change that brings the track to an average of about -20 dB, so tracks can be compared fairly. These are starting points.

| Track | Length | Tempo | Likely key | Measured character | Suggested place | Trim |
| --- | --- | --- | --- | --- | --- | --- |
| Home Town | 1:30 | 96 | G major | Sparse, gently paced, fades toward its end | First safe town, daytime | -4 dB |
| Where Time Stands Still | 1:16 | 89 | A major | Steady and moderate | An old or secluded settlement | -5 dB |
| Sunshine Coast | 1:52 | 94 | C major | Bright and busy, builds late | Harbor or lively seaside town | -7 dB |
| Bazaar | 1:50 | 87 | F major | Bright, busy, even level | Market district or shops | -6 dB |
| A Place I Call Home | 0:46 | 124 | D major | Light bass, short loop | Inn or a home interior | -2 dB |
| Grasslands | 1:11 | 94 | D minor or C major | Busiest rhythm of the set, constant level | Main field or world map | -6 dB |
| Prairie Nights | 1:33 | 93 | D minor | Bright, constant level | The field at night | -5 dB |
| Tropical Island | 0:53 | 90 | A-flat major | Quiet first half, louder second half | Optional coast or island | -5 dB |
| Tha'el Mines | 1:00 | 96 | F-sharp major, weak estimate | Heavy bass, darker tone | Mine, cave or service tunnel | -6 dB |
| Sneaking Around | 1:32 | 90 | Unclear | Darkest and sparsest of the exploration set | Stealth, trespass or an uneasy puzzle room | -4 dB |
| Military Base | 1:29 | 130 | D minor | Bright, driving, lifts midway | Guarded facility | -6 dB |
| Encounter With The Witches | 1:54 | 93 | D minor | Rises and falls, with a drop near the end | An unusual or magical opponent | -4 dB |
| Army Approaching | 2:04 | 85 | D minor | Heavy bass and relentless level | Large threat or approach to a siege | -7 dB |
| Preparing For Battle | 0:55 | 140 | F minor | Fast with heavy bass | Planning before a fight, or a short regular battle loop | -3 dB |
| Childhood Friends | 1:43 | 112 | A major | Soft and sparse | Warm conversation at camp | 0 dB |
| Peaceful Days | 1:04 | 75 or 150 | G major | Darkest tone of the calm set, ends quietly | Rest, morning or reading | -4 dB |
| Sand Castles | 1:11 | 81 or 162 | D major | Very little bass, builds gradually | Playful or nostalgic moment | 0 dB |
| Summer Memories | 1:05 | 88 | D major | Middle section swells | Reunion or fond recollection | -4 dB |
| Innocence | 1:11 | 72 or 108 | C major | Quietest and sparsest, almost no bass | Grief, stillness or an intimate scene | +3 dB |

**Pairings to try.** Grasslands and Prairie Nights have nearly the same tempo and may share a D minor center. That makes them the best candidates for a day and night pair, with a crossfade of a few seconds. Military Base and Army Approaching also lean D minor and could follow each other as danger rises.

**Loops.** All 19 files loop from end to start. Two are worth checking by ear at the join: *Tha'el Mines* and *Childhood Friends*. *Home Town* and *Peaceful Days* end much quieter than they begin, so their restart will be noticeable in a room where players linger.

### The interactive piece

This is the closest match here to D30, which asks for overlapping lines and an arrangement that changes over time. The author built it in FMOD at 120 beats per minute. The timings below come from that project file.

| File in `sections/` | Job | Next |
| --- | --- | --- |
| `explore-intro.ogg`, 40 s | Plays once on entry | `explore-loop` |
| `explore-loop.ogg`, 64 s | Loops while exploring | On an encounter: `battle-intro` |
| `battle-intro.ogg`, 16 s | Plays once | `battle-loop` |
| `battle-loop.ogg`, 16 s | Loops through the fight | On the result: `battle-outro` |
| `battle-outro.ogg`, 32 s | Plays once and settles | The author returns to second 24 of the intro, before the loop |

- `stinger.wav` covers the switch into battle. The author mixed it 6 to 8 dB below the music.
- The author's project quantizes each switch. Try changing on the next bar, which is every two seconds if the meter is 4/4.
- Godot's `AudioStreamInteractive` is the natural fit. I have not run this in Godot, so check its transition options in the 4.8 documentation.
- `battle-loop` has a large waveform step at its join and may click. If it does, add a crossfade of 5 to 10 ms.
- A 16 second battle loop will wear thin in a turn-based fight, where players stop to think. Use it to prove the transition, not as the final battle theme.

## Menus

Use one family throughout so the interface sounds like one object. ObsydianX is the best base because it has matching confirm, back and error tones.

| Style | Audible length without echo | Suggestion |
| --- | --- | --- |
| 2, 4 and 5 | 0.2 to 0.4 s | Best for menus used often. Styles 4 and 5 are darker and may tire the ear less. Style 2 is brighter and cuts through music better |
| 3 | 0.4 to 0.5 s | Title screen or major choices |
| 1 and 6 | 1.0 to 1.2 s | Too long for fast navigation. Try for saving or a rare confirmation |

- Start with **style 4 without echo** for confirm, back and error, plus one ObsydianX cursor tone.
- The cursor files are very quiet. Raise them until audible, then keep them clearly below confirm.
- Restart the cursor sound on each move instead of layering copies, and limit it while a direction is held.
- D18 separates a preview from a commitment. Let the sound do the same: a light tone for preview, the full confirm only when the action commits, and back for cancel. Undo could use a reversed or lower version of confirm.
- Use error for an action that cannot happen. Bumping into a wall should be softer or silent.

## Magic

NSFRL covers eight elements with five versions each: fire, ice, electric, water, wind, earth, light and dark. The combat pack adds fuller impacts for six of those (not light or dark), plus plant and healing.

**Timing matters most here.** The elemental and healing impacts in `combat/untamedpixels-150/04_magic_spells` reach full strength about 0.5 seconds after the file starts, and lightning takes about 0.9. If they start on the contact frame, the hit will sound late. Start them early, or trim the lead-in, so the peak lands on visible contact.

| Beat | Try | Reason |
| --- | --- | --- |
| Aim or preview | `Charging_*_Loop` very low, or silence | A preview must not sound like a cast |
| Cast | NSFRL `Spell_<Element>` | Gives each element a short retro signature |
| Contact | `<Element> Spell Impact`, aligned to its peak | Adds weight. Drop it by 3 to 6 dB for field use |
| Good status | `StatusGood_*` | Tone tends to rise, about half a second long |
| Bad status | `StatusBad_*` | Tone tends to fall, about half a second long |
| Buff or debuff | `SweepUp_*` and `SweepDown_*` | Direction is easy to read without looking |
| Healing | `Healing Spell Impact *` | Among the brightest magic sounds, so it should stand apart from damage |

Use the same cast sound for a spell in the field and in battle. The world response then changes: a brake releasing, water freezing, a cable moving. That teaches the player that it is one power with two uses.

## Combat

- **Light hits:** `impact_punch_medium_*` or `SmallImpact_*`. **Heavy hits:** `impact_punch_heavy_*`, which are lower and slightly longer.
- **Blades:** `draw_knife*` for readying and `knife_slice*` for the swing, layered with an impact on contact. `knife_slice` peaks about 0.2 seconds in, while `knife_slice2` peaks at once.
- **Big moments:** layer one `low_frequency_explosion_*` under one `explosion_crunch_*`. Keep this rare.
- **Avoid by default:** the `Laser` files sound science-fictional by name, and the beams run about nine seconds. `ZapLauncher` could suit a mechanical device.
- **Passes and reactions (D21, D32):** give the incoming threat, the pass and the catch three different sounds. A catch that leaves the receiver in danger should not sound like a success. Follow it at once with the threat sound. Under D25 the screen must still say all of this with the sound off.

## World and stings

- **Footsteps:** ten Kenney steps. Pick at random without repeats, vary pitch by about 5% and keep them low. They do not come sorted by surface, so grass, wood and stone still need filtering or new sounds.
- **Doors:** opening on input, closing after the screen change. This hides a short load.
- **Books:** eight page and book sounds, useful for tomes. Layer one under a unique original tone for each tome, since D26 reserves key actions for original work.
- **Stings:** Kenney's five instrument sets each have 17 stings, all under two seconds. Choose one set for the whole game. Pizzicato is soft and suits small finds. Steel rings longest and suits discoveries. The 8-bit set is likely too old in style for a late 16-bit game.
- **Rewards:** Joth's `Level Up` and `Ability Learn` last about 2.5 seconds. D04 makes abilities the bigger reward, so give the longer and richer moment to the ability, and keep the level sound short.

## Mixing

1. Create buses for Music, Ambience, World, Combat, UI and Stings, with separate player sliders for at least music and effects.
2. Start music near -20 dB average, and keep the final mix from clipping. Source levels differ widely, so set trims per file.
3. Lower music by 3 to 6 dB under a sting or an important line, then recover over about half a second.
4. Give repeated sounds three or more variations. Cap how many copies can play at once.
5. When a location changes but the mood does not, keep the music running. Restarting a track at every doorway makes a town feel smaller.
6. Use silence on purpose. Dropping music before an important moment costs nothing and reads clearly.

## Starter set for build 0.1

[SELECTION.csv](SELECTION.csv) names one file for each job in the practice area (D31) and the H04B encounter: 41 files, all CC0. Each row has a proposed sound ID, the path, a starting gain, the length, the loudest point, the license and a note on use. Checksums and sources stay in `LICENSES.csv` under the same path.

Claude chose these from measurements and has not heard them. D36 still applies, so treat them as placeholders until someone has listened to them in the build.

| Job | Choice | Reason |
| --- | --- | --- |
| Field and battle music | The interactive piece, all five sections and `stinger` | One arrangement carries the player into the fight and back, which tests D30 directly |
| Interior music | *A Place I Call Home* | Short loop with light bass |
| Menus | Cursor style 4, with style 4 confirm, back and error | One family. Confirm rises, back falls and error is the lowest |
| Incoming attack | `StatusBad_1_B` | Falls in pitch. Use the same sound for every threat |
| Pass | `SweepUp_1_A_Soft` | Quick upward movement, separate from any success tone |
| Safe catch | `StatusGood_1_C` | Rises in pitch. Play it only when no hit remains |
| Exposed catch | `SmallImpact_02`, then the threat sound at once | A plain tap with no rise, so it does not sound like success |
| Hits | Three medium punches and one heavy punch | The heavy one is longer and has more low end |
| Results | Steel 02 for victory and Steel 05 for loss | Same instrument, opposite directions. Leave retreat without a sting |
| Movement | Four footsteps, one door open and one door close | Short sounds with an early peak |

**Magic.** The table has one cast and one impact for each of six elements. Copy in only the pair that the practice spell needs. Start the impact early by the time in `loudest_point_seconds`, so its peak lands on contact.

**Gain.** `starting_gain_db` is the change to apply to the source file. It brings music to an average of -18 to -24 dB and sets each effect to a chosen peak. No single file clips at that gain, but overlapping sounds still can. Adjust by ear.

**Listen for these first.**

1. The join in `battle-loop`, which may click.
2. The threat, safe catch and exposed catch in random order. Can a listener name each one without looking?
3. The cursor after a minute of menu use. It should not become tiring.
4. The field piece after ten minutes. If it wears thin, try *Grasslands*.

## Still missing

- A full-length regular battle theme, a boss theme and a proper victory fanfare
- Ambience such as wind, water, rain, crowds and night insects
- Creature voices
- Surface-specific footsteps
- An original main theme, character themes and tome signatures

HydroGene's [28-track CC0 pack](https://hydrogene.itch.io/high-quality-16-bit-music) may fill some of the music gaps, and [80 CC0 RPG SFX](https://opengameart.org/node/86018) lists creature sounds. Neither has been downloaded or checked.

[Sirion's Free RPG Music Pack 1](https://sirion-lumenaire.itch.io/sirions-free-rpg-music-pack-1) includes boss, town, cave and shrine tracks and allows use in commercial games. Its terms forbid repackaging, so it is not in the pack and must not be added to a public repository. The creator has a separate copy.

## Changes made to the originals

- ObsydianX: silence at the end of files trimmed. The sound itself is unchanged.
- Interactive piece: parts 1 and 2 converted from WAV to OGG, and the five sections cut from the WAV files.
- Pack previews, system files and the FMOD project files left out.

Everything else is byte for byte as downloaded.

## Question for Codex

In the first encounter, can a player tell a safe catch from a catch that leaves the receiver in danger, using sound alone and then the screen alone? If either fails, fix that before choosing nicer sounds.
