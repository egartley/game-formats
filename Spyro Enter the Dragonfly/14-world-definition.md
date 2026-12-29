# World definition

The world definition is a text file that sets up a level, transition, cutscene or screen. It names the root graph, the
lights, the sound lists, the animation states and the elements of the user interface.

- **Location:** member `<cnk>.txt` of each [CNK](10-cnk.md), for example `l_2_cc.txt` in `L_2_CC.CNK`.

## Layout

A line has the form `key: value`. Some lines have no `:`. Strings are in quotes. A block has the form `key { ... }`. `#` starts a comment that
goes to the end of the line.

### Keys outside a block

| Key | Value | Description |
|---|---|---|
| `NextLevel` | string | The CNK that the game loads next |
| `NextTransition` | string | The CNK of the transition to the next level. The game shows it during the load. |
| `CancelLevel`, `CancelTransition` | string | The game uses these in place of `NextLevel` and `NextTransition` if the player cancels |
| `Duration` | number | Length in seconds. See Duration. |
| `LockoutDuration` | number | Seconds from the start in which the player cannot skip or cancel. 0 if the key is absent. |
| `CompletionWorldFlag` | world flag | The game sets this [world flag](30-ai-states.md#world-flag) on when the player has 100 percent of the level |
| `ShowGemTally` | number | 0 if the game does not show the screen with the number of gems in this transition. 1 if the key is absent. |
| `InCinematics` | number | 1 in cutscenes. The game then leaves out a part of its preparation of a level. 0 if the key is absent. |
| `RenderAllParticles` | number | 1 in cutscenes. See Particles. 0 if the key is absent. |
| `VCRPlay` | string, number | Recorded input of a demo, and its length in seconds. The game plays the input, and ends the demo 2 seconds before this time. |
| `Scene` | block | See Keys of `Scene` |

The extension of the CNK names in these keys is `.xxx`, for example `"THE_HUB.xxx"`. The game replaces it with `.TXT`, the extension of the
world definition.

The game also knows the keys `VCRRecord` and `TimeScaleFactor`. No file uses them.

### Keys of `Scene`

| Key | Value | Description |
|---|---|---|
| `File` | string | The root graph. See [Level assembly](23-level-assembly.md#root-graphs). |
| `WorldLightKit`, `CharLightKit`, `UILightKit` | string | See [Light kits](48-lighting.md#light-kits) |
| `SoundList`, `DialogList` | string | See [Sound lists](71-sound-lists.md). One `DialogList` line for each language. |
| `AmbientSound` | number | [Sound](72-sound-users.md) ID. The game plays the sound when the world starts. |
| `VariableSurface` | 11 numbers | See [Variable surfaces](60-collision.md#variable-surfaces) |
| `Animation_State_Amount` | number | The number of `Animation_State_File` lines, but wrong in some files. Count the lines. |
| `Animation_State_File` | string | An [AGR file](27-agr.md). One line for each file. |
| `Weapon_Definition_File` | string | A `.wdf` file |
| `Character_Dragonfly` | string | An [EDF file](26-edf.md) |
| `KillCounter`, `ChallengeCounter` | string, 2 numbers | MRB file of the icon, and a [world flag](30-ai-states.md#world-flag). See Counters. |
| `Weather_Effect` | word, string | Kind and MRB file. The kind is `Snow` or `Rain`. The only line is `Snow "snowfx.mrb"`. |
| `Damage_Jump_Factor` | number | Factor for the jump of the player after damage from the ground. 1.0 if the key is absent. |
| `StringDB` | string | A text list |
| `Credits` | string | The text of the credits |
| `Scripting` | string | `alex.sxe` in all files. No CNK contains this file. |
| `SpecialEffects` | block | One block for each effect: `FxName`, `FxFileName` (MRB file), `FxPositionTransform` (node name), `FxMaxInstances` |
| `DecalsEffects` | block | Pairs of `DclName` (node name) and `AgeRate` |
| `ProceduralFX` | block | MRB files: `FreezeLight`, `ElectrifyLight`, `BurningLight`, `WalkableIceBox`, `NoWalkIceBox` |
| `UIElements` | block | `Text2D` (font), `Atlas`, `TimerBarMRB`, `SpyroMeterMRB`, `Inventory`, `ClockDigital`, `TimerDigital` |
| `SaveGameUI` | block | MRB files of icons: `SelectBox`, `Arrow`, `EmptyIcon`, `GameIcon`. A second name is the dark version. |
| `LanguageUI` | block | `SelectBox`, and one `Language` block for each language: `Code`, `LanguageString` and `PromptString` (string IDs), `LightIcon`, `DarkIcon` (MRB files). Only in `LANG_SEL`. |

### Counters

A level has up to three counters, in file order. `CountableEnemy`, `CountableEnemy2` and `CountableEnemy3` of an
[AI definition](30-ai-states.md#layout) add a world flag to the first, second and third counter.

| Keyword | Counts | At 0 |
|---|---|---|
| `KillCounter` | Added flags that are off | The game sets the world flag of the counter on |
| `ChallengeCounter` | Added flags that are on | The game sets the world flag of the counter off |

A `KillCounter` works only while its world flag is off, and a `ChallengeCounter` only while its world flag is on.

## Rules

### Duration

- These rules are only for files with the key `Duration`.
- If the file also has `NextLevel`, the game fades out when 1 second is left, then it loads the next level.
- After `LockoutDuration`, the player can end the scene. One button goes to `NextLevel`, a different one goes to `CancelLevel`. If the file
  has no `CancelLevel`, this second button does nothing.

### Particles

Normally the game does not update a [particle shape](49-particles.md) that it did not draw in the last frame. If `RenderAllParticles` is 1, it
updates all shapes, also those that the camera does not see.

### Files

- The light kits come before `File`, and `UIElements` comes after it.
- The files that the text names are members of the same CNK, with these exceptions: `Scripting`, the name `NULL_SOUNDLIST` for
  no sound list, and `djj_du.txt` in one `DialogList` line.

## Example

`logo.txt` in `LOGO.CNK`, with comments and empty lines removed:

```
Duration:           25.0
LockoutDuration:    25.0
NextLevel:          "TITLE.xxx"
NextTransition:     "T_S_TITL.xxx"
CancelLevel:        "TITLE.xxx"
CancelTransition:   "T_S_TITL.xxx"
Scene {
    Scripting: "alex.sxe"
    WorldLightKit:  "test_lights.mrb"
    File: "logos.mrb"
    UIElements
        { Text2D: "PalatinoLino" }
    SoundList:  "NULL_SOUNDLIST.txt"
}
```

## Unknown

See [Appendix D](D-unknown.md#world-definition).
