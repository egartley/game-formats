# Spyro (Original Trilogy) (PS1, NTSC-U)

This reference describes the game data of all three games.

| Short name | Game | Product code |
|---|---|---|
| Spyro 1 | Spyro the Dragon | SCUS-94228 |
| Spyro 2 | Spyro 2: Ripto's Rage! | SCUS-94425 |
| Spyro 3 | Spyro: Year of the Dragon | SCUS-94467 |

Review the [Conventions](01-conventions.md) and [Glossary](02-glossary.md) pages first.

## Data map

```
disc
├── SCUS_xxx.xx        executable
├── WAD.WAD            archive of all other game data
│   ├── overlay        code of one level or one part of the game
│   ├── level          VRAM image, sound, level data, models, objects
│   ├── cutscene       models and chunks of timed data (Spyro 2 and 3)
│   ├── picture        loading screens, logos, epilogue, atlas
│   └── others         shared models, travel scenes, sounds, skybox
├── PETEXA0..5.STR     XA audio (Spyro 1)
├── SPEECH.STR         XA audio (Spyro 2 and 3)
└── others             filler, and demos of other games
```

## Pages

| Page | Subject | Subpages |
|---|---|---|
| [01 Conventions](01-conventions.md) | Notation, addresses | |
| [02 Glossary](02-glossary.md) | Terms | |
| [10 Disc](10-disc.md) | Files on the discs, XA sectors | |
| [11 WAD archive](11-wad.md) | Entry table, entry numbers of levels and overlays | 12 Overlay, 13 Picture |
| [14 Copy protection](14-protection.md) | Checks of the console and of the code (Spyro 3) | |
| [20 Level](20-level.md) | Container of a level | 21 Level data, 22 Scene |
| [25 Cutscene](25-cutscene.md) | Container of a cutscene | |
| [26 Travel scenes](26-travel.md) | Between two levels (Spyro 2 and 3) | |
| [27 Characters](27-characters.md) | Baby dragons from the eggs (Spyro 3) | |
| [40 Textures](40-textures.md) | Textures of the ground | |
| [41 Ground](41-ground.md) | Fixed geometry of a level | 42 Ground animation |
| [43 Sky](43-sky.md) | Triangles around the camera | |
| [44 Portals](44-portals.md) | Views of other levels | |
| [45 Visibility](45-visibility.md) | Which parts of the ground and the sky to draw | |
| [50 Models](50-models.md) | Shapes of objects, collision of objects | 51 Animated models, 52 Static models, 53 Spyro, 54 Drawing |
| [55 Objects](55-objects.md) | Gems, enemies and other things in a level | |
| [56 Gems, containers and eggs](56-items.md) | Data of these objects, treasure of each level | |
| [57 Dialogue](57-dialogue.md) | Texts of the characters (Spyro 2 and 3) | |
| [58 Behavior of objects](58-behavior.md) | Paths, areas and other blocks of enemies and other objects | |
| [60 Collision](60-collision.md) | Triangles that Spyro and objects touch, surface types | |
| [70 Sounds](70-sounds.md) | List of sounds, samples | |
| [71 Music and speech](71-music.md) | Tracks in the XA files | |

## Appendices

| Page | Subject |
|---|---|
| [A Archives](A-archives.md) | Contents of each WAD |
| [C Evidence](C-evidence.md) | Code addresses, results of data checks |
| [D Unknown](D-unknown.md) | Open questions |
| [E Classes](E-classes.md) | Names of the object classes |
| F Object data | Fields of each class: [Spyro 1](F1-object-data.md), [Spyro 2](F2-object-data.md), [Spyro 3](F3-object-data.md) |
