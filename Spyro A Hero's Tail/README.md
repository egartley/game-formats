# Spyro: A Hero's Tail (PS2, SLUS-20884)

This reference describes the files on the disc and the data structures in them.

Review the [Conventions](01-conventions.md) and [Glossary](02-glossary.md) pages first.

## Data map

```
Disc
├── SYSTEM.CNF              start file of the console
├── SLUS_208.84             executable
├── *.PSS                   videos: MPEG program streams
├── IOPFILES/               modules for the I/O processor
└── DATA/
    ├── FILELIST.BIN        file list: names, hashcodes, locations
    └── FILELIST.000        data file: the contents of all listed files
        ├── *.edb           EDB: levels, objects, interface, text
        │   ├── header      tables of sections, references, entities, animations, skins, scripts, maps,
        │   │               animation modes, animation sets, particles, swooshes, spreadsheets, fonts, textures
        │   └── sections    the data of the records
        ├── panel.bin, titles.bin      GUIB: screens of the interface
        ├── publisherlevellist.txt     text
        └── audio\*.sfx     MUSX: music, sound banks, streams, lists of sounds
```

## Pages

| Page | Subject | Subpages |
|---|---|---|
| [Conventions](01-conventions.md) | Notation, byte order, tags | |
| [Glossary](02-glossary.md) | Terms | |
| [Disc](10-disc.md) | Files on the disc | |
| [File list](11-file-list.md) | Index of the data files, encrypted names, hashcodes | |
| [EDB](12-edb.md) | Header, sections, tables, hashcodes in an EDB | EDB records |
| [Maps](20-maps.md) | Levels: zones, portals, fog, color groups | Map objects |
| [Levels of the game](27-levels.md) | Tables in the executable: names, realms, files of each level, map screen, minigames | |
| [Triggers](22-triggers.md) | Objects of the game in the maps | Trigger types, trigger values, trigger scripts, trigger instructions |
| [Scripts](30-scripts.md) | Animations, entities, sounds and cameras together, cutscenes | Script commands |
| [Textures](40-textures.md) | Images, palettes, mipmaps, animation, render flags | Pixel order |
| [Entities](42-entities.md) | Objects and parts of levels: groups, zones, attachments, bounding volumes | Meshes |
| [Particles](44-particles.md) | Fire, smoke, water, sparks: movement, curves, colors | |
| [Swooshes](45-swooshes.md) | Ribbons behind moving objects | |
| [Skins](50-skins.md) | Skeletons, weights, vertex sets and shapes of moving models | |
| [Animations](51-animations.md) | Movement of skeletons: channels, rotations, movement of objects, sounds | |
| [Animation modes](52-animation-modes.md) | States of objects, and the animations between them | |
| [Collision](60-collision.md) | What objects collide with, surface types, shapes | |
| [Movement](61-movement.md) | Gravity and speeds, states of the player characters with their animation modes | Cameras |
| [Spreadsheets](70-spreadsheets.md) | Tables of values for the shop, tasks, enemies and others, texts in all languages, fonts | Value sheets, texts, fonts |
| [Screens](74-screens.md) | Interface: positions of pictures, texts and boxes, and their movement | |
| [Sound](75-sound.md) | MUSX files, hashcodes of sounds, distances, memory for the banks | Sound banks, music and streams |
| [Videos](78-videos.md) | Logos and trailers: MPEG streams with their sound | |

## Appendices

| Page | Subject |
|---|---|
| [C: Evidence](C-evidence.md) | Code addresses and check results |
| [D: Unknown](D-unknown.md) | Open questions |
