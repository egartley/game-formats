# Use of sounds

This page tells which files and which game events play a sound. All of them use the ID from the [sound list](71-sound-lists.md) of the
CNK.

## Values

### Sources in files

ID 0 means no sound.

| File | Entry | Plays when |
|---|---|---|
| [AGR](27-agr.md) | `SOUND` in a `CALLBACK` | The clip reaches the time of `FRAME`. The sound is at the entity. |
| [EDF](26-edf.md) | `OnDie` in `SoundFX` | The container breaks, or the player collects the inventory item |
| EDF of a piece | `SoundFX` in a `DEFSTATE` line | The piece appears (`DEFSTATE_ONCREATE`), hits the ground (`DEFSTATE_BOUNCE`) or ends (`DEFSTATE_ONDIE`). The game plays nothing for `DEFSTATE_IDLE`. |
| EDF of a projectile | `LaunchSound`, `ExplodeSound` | The projectile starts, or hits something. Not at a position: the volume is the same at all distances. |
| EDF of a speedway racer or enemy | `MoveSound` | The entity is active. The sound is at the entity. |
| EDF of a sound trigger | `SoundID` | The camera is near the entity. See [Sound trigger](#sound-trigger). |
| EDF | `ClipEffectDef`, last number | The effect starts. 0 in all files. |
| [World definition](14-world-definition.md) | `AmbientSound` | The world starts. Not at a position. |
| `.wdf` | `Sound` | The weapon starts to fire. Not at a position. |
| `.scr` | Text with a string ID | The script shows the text. See [Voices](#voices). |

The game can also play sounds from `Sound_Control` of an AI state, from the `FxSoundID` entry of a world definition and from the node class
`c6Trigger`. No file uses these.

### Sounds of the executable

The game plays these IDs itself. A sound list must have the ones that its level needs.

| ID | Use |
|---|---|
| 1 | Music |
| 4, 98, 99 | Sparx. No list has 4. |
| 6, 7 | Timer |
| 24 | Player |
| 32 | Gem, gem tally |
| 70 | Dragonfly |
| 100, 101, 102 | Menu: select, back, move. Also the atlas, the inventory and conversations. |
| 104 | Level complete |
| 204 | The player goes under water |
| 300 | Manta ray |
| 599 | Timer of a speedway: one time in each of the last 10 seconds |
| 600 | Hazard |
| 601, 602, 604 | Checkpoint rings. 601 is also for slide flags, 604 for collection rings. |
| 603 | Item counter |

The other sounds of the player, such as footsteps, are in `dragon.agr`.

## Rules

- If an ID is not in the sound list of the CNK, the game plays nothing. This is common: levels share entity files, and the sound can be in
  the list of a different level only.
- Many lists have sounds that nothing plays, for example the splash sounds 19 to 23.
- A sound at a position becomes quieter with the distance. See [Volume of sounds](73-sound-volume.md).

### Sound trigger

An entity of [type 21](24-entities.md) can be a sound trigger. It has a position, `SoundID` and `ActivationDistance`.

1. The sound starts when the distance to the camera is `ActivationDistance` or less.
2. If the sound ends while the camera is in this distance, it starts again.
3. The sound stops when the distance becomes larger.

### Music

The music of a CNK is the sound with ID 1. No file names it: the game always plays ID 1 when the world runs. If the list has no ID 1,
there is no music. There are two kinds:

| Music | Format | Flags in the list | Repeat |
|---|---|---|---|
| Levels, minigames, cutscenes, title, credits | ILV, stereo | `stream` 1, `music` 1, `loop` 0 | The game starts the track again |
| Transitions between levels | VAG, mono | `stream` 0, `music` 0, `loop` 1 | The [loop flags](70-sound.md) of the blocks repeat it, without a gap |

The game does these steps for the music:

1. It waits 30 updates of the world, then starts ID 1.
2. When the track ends, it waits 10 updates.
3. It starts the track again from its first sample.

- An ILV file has no loop point. The music always repeats from the start.
- Most ILV tracks end with 2 to 5 seconds of silence. This silence is a part of the pause that the player hears.
- While the sounds are paused, the game does not start the music.
- If `InCinematics` is 1 in the world definition, the cutscene waits for the music stream before it starts. There is
  no limit for this wait: the game has a limit of 2 seconds, but its counter stays at 0. This keeps the pictures and
  the music together. `Duration` of a cutscene is a few seconds shorter than its track, so this music does not repeat.
- The `Music` section of the configuration file `SPYROCFG.CFG` is empty, and the game ignores what is in it.

### Voices

The text commands of a [conversation script](31-conversation-scripts.md) (`.scr`), such as `Say`, `Sparx`, `Player` and
`ChoiceSay`, have the ID of a string, not of a sound. Only `PlaySound` has a sound ID, and no
file uses it. The string files `strings<code>.txt` connect a string to its voice:

```
 1747     11747 :  "Look Spyro, that thief was holding a Dragonfly!"
```

| Column | Description |
|---|---|
| 1 | String ID |
| 2 | Sound ID of the voice, in the [dialog list](71-sound-lists.md). The value 0 means no voice. All other values are `string ID + 10000`. |
| 3 | `:`, then the text in quotes |

So `Sparx 1747` shows string 1747 and plays sound 11747, for example `dus11747.vag`. The game plays it only if the option
"Voice" in the sound menu is on. The option is on in a new game. The voice is not at a position.

Scripts are the only way to play a voice. Many voices in the dialog lists are in no script of the game, so the game never plays them:

- The lines "You caught" with the name of a dragonfly, string IDs 1000 to 1089.
- Full conversations and hints that were removed or replaced, for example the breath lessons in `THE_HUB` and a talk before the fight in
  `BOSS`.

Other voices are in the list of a CNK, but only a script of a different CNK plays them.

