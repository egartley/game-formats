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
| [BZZ archive](11-bzz.md) | Container of all level data | LZSS |
| [Level script](20-script.md) | Member 1 | Scene, Resources, Objects, States (with Movement) |
| [Behavior](30-behavior.md) | Rules that control objects | Commands, Conditions, Actions, Variables, Camera |
| [World model](42-world-model.md) | Level geometry | Polygons, Textures, Sky |
| [Object model](43-object-model.md) | Characters and items | Polygons, Textures, Sprites (with Particles) |
| [Animation](50-animation.md) | Skeletons and movement | Streams |
| [Collision](60-collision.md) | Collision mesh | Movement |
| [Sound bank](70-sound-bank.md) | Effects and speech | Sound script |
| [Text](72-text.md) | Strings in five languages | |
| [Recorded input](73-input.md) | Controller data (demos) | |

## Appendices

| Appendix | Subject |
|---|---|
| [A: Archives](A-archives.md) | Contents of each archive |
| [B: Run-time structures](B-runtime.md) | Structures in memory |
| [C: Evidence](C-evidence.md) | Code addresses and data checks |
| [D: Unknown](D-unknown.md) | Unknown fields and open questions |
