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
| `NextLevel`, `NextTransition` | 1 string | The next CNK, and the CNK of its transition (guess) |
| `CancelLevel`, `CancelTransition` | 1 string | The same, when the player cancels (guess) |
| `Duration` | number | Length in seconds (guess) |
| `LockoutDuration` | number | Seconds in which the player cannot cancel (guess) |
| `CompletionWorldFlag` | 2 numbers | [World flag](30-ai-states.md#world-flag) for a completed level (guess) |
| `ShowGemTally`, `InCinematics`, `RenderAllParticles` | 0 or 1 | Switches |
| `VCRPlay` | string, number | Recorded input of a demo, and its length (guess) |
| `Scene` | block | See Keys of `Scene` |

The extension of the CNK names in these keys is `.xxx`, for example `"THE_HUB.xxx"`.

### Keys of `Scene`

| Key | Value | Description |
|---|---|---|
| `File` | string | The root graph. See [Level assembly](23-level-assembly.md#root-graphs). |
| `WorldLightKit`, `CharLightKit`, `UILightKit` | string | See [Light kits](48-lighting.md#light-kits) |
| `SoundList`, `DialogList` | string | See [Sound lists](71-sound-lists.md). One `DialogList` line for each language. |
| `AmbientSound` | number | [Sound](72-sound-users.md) ID. The game plays the sound when the world starts. |
| `VariableSurface` | 11 numbers | See [Variable surfaces](60-collision.md#variable-surfaces) |
| `Animation_State_Amount` | number | Not always the number of `Animation_State_File` lines |
| `Animation_State_File` | string | An [AGR file](27-agr.md). One line for each file. |
| `Weapon_Definition_File` | string | A `.wdf` file |
| `Character_Dragonfly` | string | An [EDF file](26-edf.md) |
| `KillCounter`, `ChallengeCounter` | string, 2 numbers | MRB file of the icon, and a [world flag](30-ai-states.md#world-flag). See Counters. |
| `Weather_Effect` | word, string | Kind and MRB file. The only line is `Snow "snowfx.mrb"`. |
| `Damage_Jump_Factor` | number | |
| `StringDB` | string | A text list |
| `Credits` | string | The text of the credits |
| `Scripting` | string | `alex.sxe` in all files. No CNK contains it. |
| `SpecialEffects` | block | One block for each effect: `FxName`, `FxFileName` (MRB file), `FxPositionTransform` (node name), `FxMaxInstances` |
| `DecalsEffects` | block | Pairs of `DclName` (node name) and `AgeRate` |
| `ProceduralFX` | block | MRB files: `FreezeLight`, `ElectrifyLight`, `BurningLight`, `WalkableIceBox`, `NoWalkIceBox` |
| `UIElements` | block | `Text2D` (font), `Atlas`, `TimerBarMRB`, `SpyroMeterMRB`, `Inventory`, `ClockDigital`, `TimerDigital` |
| `SaveGameUI` | block | MRB files of icons: `SelectBox`, `Arrow`, `EmptyIcon`, `GameIcon`. A second name is the dark version. |
| `LanguageUI` | block | `SelectBox`, and a `Language` block for each language |

### Counters

A level has up to three counters, in file order. `CountableEnemy`, `CountableEnemy2` and `CountableEnemy3` of an
[AI definition](30-ai-states.md#layout) add a world flag to the first, second and third counter.

| Keyword | Counts | At 0 |
|---|---|---|
| `KillCounter` | Added flags that are off | The game sets the world flag of the counter on |
| `ChallengeCounter` | Added flags that are on | The game sets the world flag of the counter off |

A `KillCounter` works only while its world flag is off, and a `ChallengeCounter` only while its world flag is on.

## Rules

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
