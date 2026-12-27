# Scene

The scene is subfile 3 of a [level](20-level.md). Sublevels of Spyro 3 have their own. It has the start position, the animations of the
[ground](41-ground.md) and the objects.

## Layout

`Section` and `List` are the same as in [Level data](21-level-data.md#layout). The parts follow each other without an index.

| Spyro 1 | Spyro 2 | Spyro 3 | Description |
|---|---|---|---|
| Header (0x88 bytes) | Header (0x2C bytes) | Header (0x30 bytes) | See Header |
| | | Section sky | Size 4: the sky of the level data stays |
| Seven Lists | Seven Lists | Seven Lists | See Animation lists |
| | | Section controls | See Controls |
| | | Section camera_path | A [path](21-level-data.md#camera-paths) of the camera. Empty in all files |
| | | Section spyro_path | A path of Spyro with the same form. Only if `camera_path` has a size of 5 or more, so in no file |
| | Section speech | | [Speech](71-music.md#speech-spyro-2-8-bytes): size, then the records |
| | | Section screen_textures | See Screen pictures |
| | | Section screen_pictures | |
| Section objects | Section objects | Section objects | [Objects](55-objects.md) |
| Section object_data | Section object_data | Section object_data | [Object data](55-objects.md#object-data) |
| Section groups | Section groups | Section groups | [Groups of objects](55-objects.md#groups) |
| Section grid | | | 0x2004 bytes, only zeros after the size. See Grid |
| Pointers | Pointers | Pointers | See Pointers |
| Input | Input | Input | Only in some levels. See Input |

### Header

| Field | Type | Spyro 1 | Spyro 2 | Spyro 3 |
|---|---|---|---|---|
| start position | s32[3] | 0x00 | 0x00 | 0x00 |
| start angle | u8 | 0x0E | 0x0E | 0x0E |
| first object number | s32 | | | 0x10 |
| reflection | u16 page, u16 clut | 0x86, 0x82 | 0x10 | 0x14 |
| texture references | u8[8][] | 0x10, 15 references | 0x14, 3 references | 0x18, 3 references |

One turn is 256 units of the start angle. `reflection` is the texture that [shining models](54-drawing.md) reflect: 128 × 128 texels, 8 bits
each, from the start of the page. 0: none. In Spyro 1 it is a part of the last texture reference. The texture references have the form of [Textures](40-textures.md#reference-8-bytes).
See Header textures for their use.
The flag that an object is collected has the number `first object number` + index of the object.

### Animation lists

| Order | List | Target |
|---|---|---|
| 1 | texture frames | A texture is replaced with other textures |
| 2 | texture scroll | A texture moves |
| 3 | vertices | Vertices of a ground part |
| 4 | low vertices | Vertices of the low detail geometry of a ground part |
| 5 | collision | [Triangles of the collision](60-collision.md#collision-animation) |
| 6 | colors | Colors of a ground part |
| 7 | low colors | Colors of the low detail geometry of a ground part |

The targets are the same in all three games.
See [Ground animation](42-ground-animation.md).

### Pointers

`u32 count, u32 offsets[count]`. Each offset is the position of a word in the scene. That word contains an offset too.
Both are from the start of the scene. The game replaces the words with addresses.

### Controls

The help for the buttons that the pause menu of Spyro 3 shows. It is a series of sets, then −1 (s32).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | size | Size of this set |
| 0x04 | s32 | number | 0 to 27, see Values |
| 0x08 | s32[] | texts | Offset of a text from its own position. −1: end. Two for each line: the action and the buttons |
| | u8[] | | The texts. Each ends with 0 |

In the texts, the button signs are `<` cross, `>` square, `{` circle and `}` triangle (from the actions). If the set for the state of Spyro is not there, the game shows set 0.

### Screen pictures

Spyro 3. `screen_textures` has a [texture reference](40-textures.md#reference-8-bytes) of 8 bytes for each picture that the game draws flat
on the screen: digits, frames, signs. `screen_pictures` has these records, then −1 (s32):

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | kind | The code looks for this number |
| 0x02 | u8 | first | Index of the first picture in `screen_textures` |
| 0x03 | u8 | count | Number of pictures |
| 0x04 | u8 | play | See Values |
| 0x05 | u8 | time | Frames for each picture |
| 0x06 | u16 | | 0 |

### Grid

Memory for the lists of objects in Spyro 1: one word for each square of 8192 × 8192 position units. Index = x / 8192 + 32 × (y / 8192),
and + 1024 for some objects.

### Input

The recorded controller of a demo. The title starts the demos of a list in the executable, one after the other.

Spyro 2 and Spyro 3: `u32 count`, then one step for each frame of the game. A step is the answer of the controller:

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | status | 0 |
| 0x01 | u8 | type | 0x73: controller with two sticks |
| 0x02 | u8[2] | buttons | See Buttons. A bit is 0 if the button is pressed |
| 0x04 | u8[2] | right_stick | x, y. The center is near 0x80 |
| 0x06 | u8[2] | left_stick | x, y |

Spyro 1: only the steps, without a count. The number of steps is in the executable.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | buttons | See Buttons. A bit is 1 if the button is pressed |
| 0x02 | u8[2] | left_stick | x, y. The center is 0x7F |

| Demos | Spyro 1 | Spyro 2 | Spyro 3 |
|---|---|---|---|
| Level numbers | s32[4] at 0x8006EE7C | u8[] at 0x800647A4, 0xFF: end | u8[] at 0x80066EDC, 0xFF: end |
| Sublevel | | | u8[] at 0x80066EE4 |
| Number of steps | s32[4] at 0x8006EE8C | `count` | `count` |
| Start | s32[4] x, y, z, angle at 0x8006EE9C for each demo | Start position of the scene | Start position of the scene, or a position in the code |

- Spyro 1 stops the demo 8 steps before the number of steps. Spyro 2 and Spyro 3 start to darken the picture 18 steps before `count`.
- More steps can follow the last one. The game does not play them.
- Entry 24 of Spyro 2 has 1024 steps without a count, with the type 0x53 (an older controller with two sticks). It is not in the list, so the game never plays them.

### Scene of the credits

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | time | 0 in all files. The game uses it as a counter. |
| 0x04 | u32 | size | Size of the camera path |
| 0x08 | u8[size − 4] | path | |
| | Text | text | Only in the first credits level, and in entry 93 of Spyro 1. Else 0. |

`Text` has these parts:

| Spyro 1 | Spyro 2 and 3 | Name | Description |
|---|---|---|---|
| 0x00 | | strings | Offset of the strings + 4 |
| | 0x00 | size | |
| | 0x04 | strings | Offset of the strings |
| 0x04 | 0x08 | count | Number of lines |
| 0x08 | 0x0C | records | 12 bytes for each line. The first word is the offset of the string from the first string. |

The strings are behind the records. Each ends with 0.

### Scene of the title, intro and endings (Spyro 1)

Entries 4 to 7. All offsets are from the start of the scene.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32[3] | unknown_00 | |
| 0x0C | u32 | count | Number of models |
| 0x10 | u32 | unknown_10 | Offset |
| 0x14 | u32[count] | model_data | Offsets |

## Values

### Header textures

| Spyro 1 | Spyro 2 | Spyro 3 | Picture |
|---|---|---|---|
| 0x10 | 0x14 | 0x18 | Flame of Spyro |
| 0x18 | 0x1C | 0x20 | Shadow, a quarter of a circle |
| | 0x24 | 0x28 | A line that is bright in its center: lightning and trails |
| 0x20 | | | Not used |
| 0x28 | | | Dot. The game draws one for each step to the next extra life |
| 0x30 to 0x70 | | | 9 pictures of a turning egg, for the counter of eggs |
| 0x78 | | | The stronger flame. 0 except in High Caves and Haunted Towers |
| 0x80 | | | Contains `reflection` |

### Buttons

The two bytes of the controller. Spyro 1 has them as a `u16` with the first byte in the high bits.

| Bit | First byte | Second byte |
|---|---|---|
| 0 | Select | L2 |
| 1 | Left stick | R2 |
| 2 | Right stick | L1 |
| 3 | Start | R1 |
| 4 | Up | Triangle |
| 5 | Right | Circle |
| 6 | Down | Cross |
| 7 | Left | Square |

### Sets of controls

The game selects a set by the state of Spyro and the [level number](11-wad.md#entry-numbers).

| Set | State |
|---|---|
| 0 | All others |
| 1, 2 | At the surface of water, under water |
| 3, 4 | Speedway. 4: the second kind of game |
| 21, 22, 23, 24 | Speedway, the third kind of game, in level 15, 25, 35, 45 |
| 5, 13, 16, 17, 19, 20, 27 | Vehicles and games in single levels |
| 6, 7 | Sheila, Sgt. Byrd |
| 8, 9, 10 | Bentley. 9: in level 36. 10: boxing |
| 11, 25, 26 | Agent 9. 25: in level 33. 26: in level 44 |
| 12 | Sparx |
| 18 | Submarine |
| 14, 15 | Skateboard. 15: in levels 32 and 50 |

### Play

| Value | Pictures |
|---|---|
| 0 | One picture |
| 1 | From first to last, again and again |
| 2 | Forward, then back |
| 3 | The first picture, at random times one run forward and back |

### Kinds

| Kind | Picture |
|---|---|
| 0 | Digits 0 to 9 and 3 other signs |
| 1 | The four corners of a frame |
| 2 | Ring: the sight for a shot |
| 3 | Gem, for the counter of gems |
| 4 | Head of Spyro, then four pictures of his eye. For the counter of lives |
| 5 | Egg, for the counter of eggs |
| 6 | Bomb, in Sgt. Byrd's Base |
| 7 | Four parts of the bar with the time of a [power-up](58-behavior.md#power-up-gate-spyro-3): top, bottom, full, empty |
| 8, 9, 10 | Sign above this bar: shield (invincibility), flame (superfire), wings (superfly, and superfly with superfire) |
| 11, 12 | Blue crystal, blue ring. No code uses them |
| 110 to 510 | For one level: 10 × level number, + 0 to 9. They are the signs for its tasks, such as targets, enemies and the health of a boss |
| 150, 250, 350, 450 | Speedways: + 0 to 3 are the four kinds of targets |
| 180 to 186 | 180: Sparx. 181 to 185: his power-ups. 186: the boss of Crawdad Farm. The other levels of Sparx use 180 to 185 too |
| 1000 to 1006 | Title: frame of a saved game and the heads in it |
| 1101, 1102, 1103 | Title: large frame, two arrows, logo |
| 2000, 2001 | "Lap", and the places from "1st" on |
| 4000 | Key |
| 4001, 4002, 4003 | Blue, red and green key, for Sparx |

## Rules

- `count` can be 0: then the level does not have the picture.
- Pictures of a sublevel can be in its own [VRAM image](20-level.md#vram-image). Then they are correct only in this sublevel.
- Kind 240 is in Bamboo Terrace, kind 500 in Bugbot Factory. No code uses them. The texture reference of kind 500 is not valid.
- Entry 96 of Spyro 2 and entry 7 of Spyro 3 have no texture references. Their header is 0x18 bytes shorter. They are
  the levels of the title.

