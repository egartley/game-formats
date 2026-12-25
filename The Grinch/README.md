# The Grinch (PS1, SLUS-01197)

This reference describes the files, formats and data structures of the game data.

Credit for reverse-engineering the BZZ format:

- [https://problemkaputt.de/psx-spx.htm#cdromfilecompressionbzz](https://problemkaputt.de/psx-spx.htm#cdromfilecompressionbzz)
- [https://github.com/Yavin7/python-bzz](https://github.com/Yavin7/python-bzz)

## Data map

```
Disc
├── SLUS_011.97             executable
├── *.BZZ                   archives
│   ├── member 1            level script: scene, objects, states, behavior
│   ├── member 3            sound samples, text, textures
│   ├── member 4            sound bank header, world models, object models,
│   │                       sprites, animations, collision, recorded input
│   └── members 5 to B      speech, one member for each language
├── TIM/*.TIM               images
├── XA/SPEECHES.XA          speech and streamed animations
├── XA/MUSIC.XA             music
└── DUMMY.DAT               all zeros
```

The level script gives the offset and size of the data in the other members.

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
| [Recorded input](73-input.md) | Controller data | |

## Appendices

| Appendix | Subject |
|---|---|
| [A: Archives](A-archives.md) | Contents of each archive |
| [B: Run-time structures](B-runtime.md) | Structures in memory |
| [C: Evidence](C-evidence.md) | Code addresses and data checks |
| [D: Unknown](D-unknown.md) | Unknown fields and open questions |
