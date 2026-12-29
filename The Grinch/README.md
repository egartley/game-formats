# The Grinch (PS1, SLUS-01197)

This reference describes the files, formats and data structures of the game data. Most of this was derived from the disassembled game executable. 

Review the [Conventions](01-conventions.md) and [Glossary](02-glossary.md) pages first.

Credit for reverse-engineering the BZZ format:

- [https://problemkaputt.de/psx-spx.htm#cdromfilecompressionbzz](https://problemkaputt.de/psx-spx.htm#cdromfilecompressionbzz)
- [https://github.com/Yavin7/python-bzz](https://github.com/Yavin7/python-bzz)

## Data map

```
Disc
├── CC/*.BZZ                compressed archives for cutscenes
├── LEVEL/*.BZZ             compressed archives for levels
│   └── */CC/*.BZZ          compressed archives for level-specific cutscenes
├── LOADING/*.BZZ           compressed archives for loading screens
├── TIM/*.TIM               textures (only a few here, most are in the archives)
├── XA/SPEECHES.XA          speech and streamed, cutscene-only animations
├── XA/MUSIC.XA             music data
├── DUMMY.DAT               zero-filled data
├── SLUS_011.97             main executable
└── SYSTEM.CNF              start file
```

The level script gives the offset and size of the data in the other archive entries.

## Pages

| Page | Subject | Subpages |
|---|---|---|
| [Conventions](01-conventions.md) | Number types, scales, axes, evidence | |
| [Glossary](02-glossary.md) | Terms | |
| [Disc](10-disc.md) | Files, level numbers, music | |
| [BZZ archive](11-bzz.md) | Container of all level data | [LZSS](12-lzss.md) |
| [Level script](20-script.md) | Member 1 | [Scene](21-scene.md), [Resources](22-resources.md), [Objects](23-objects.md), [States](24-states.md), [Movement of states](25-state-movement.md) |
| [Behavior](30-behavior.md) | Rules that control objects | [Commands](31-commands.md), [Conditions](32-conditions.md), [Actions](33-actions.md), [Variables](34-variables.md), [Camera](35-camera.md) |
| [World model](42-world-model.md) | Level geometry | [Polygons](41-polygons.md), [Textures](40-textures.md), [Sky](46-sky.md) |
| [Object model](43-object-model.md) | Characters and items | [Sprites](44-sprites.md), [Particles](45-particles.md) |
| [Animation](50-animation.md) | Skeletons and movement | [Streams](51-streams.md) |
| [Collision](60-collision.md) | Collision mesh | [Movement and collision](61-movement.md) |
| [Sound bank](70-sound-bank.md) | Effects and speech | [Sound script](71-sound-script.md) |
| [Text](72-text.md) | Strings in five languages | |
| [Recorded input](73-input.md) | Controller data | |

## Appendices

| Page | Subject |
|---|---|
| [A: Archives](A-archives.md) | Contents of each archive |
| [B: Run-time structures](B-runtime.md) | Structures in memory |
| [C: Evidence](C-evidence.md) | Code addresses and data checks |
| [D: Unknown](D-unknown.md) | Unknown fields and open questions |
