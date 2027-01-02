# Map objects

The objects in a [map](20-maps.md): placed entities, paths and sounds. All offsets are relative. [Triggers](22-triggers.md) have their own page.

## Layout

### Placement (60 bytes)

A placement shows an entity at a position.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | 0xFFFFFFFF, or a hashcode of an entity. The game copies it to the placed object. |
| 0x04 | f32[3] | position | |
| 0x10 | u32 | unknown_10 | 0, 0x40000000 or 0x80000000 |
| 0x14 | f32[3] | rotation | Angles around x, y and z, in radians. See Position of a placement. |
| 0x20 | f32[3] | scale | |
| 0x2C | u16 | flags | See Placement flags |
| 0x2E | u16 | zone | Zone of the placement |
| 0x30 | u32 | entity | Local hashcode of the entity |
| 0x34 | u16 | color_set | Index of the [color set](43-meshes.md) |
| 0x36 | s16 | color_group | Index of the color group, or −1. See Color sets. |
| 0x38 | u8 | sequence_types | 1 if the placement has a color sequence, else 0 |
| 0x39 | s24 | sequence | Offset of a SequenceEntry, relative to 0x38 |

| Structure | Offset | Type | Name | Description |
|---|---|---|---|---|
| SequenceEntry | 0x00 | u8 | type | 0 |
| SequenceEntry | 0x01 | s24 | sequence | Offset of a ColorSequence, relative to the position of `type` |

### ColorSequence (8 + 2 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | |
| 0x02 | u8 | repeat | See Repeat modes |
| 0x03 | u8 | blend | See Blend curves |
| 0x04 | f32 | speed | Steps in the array per second (guess: the unit of time) |
| 0x08 | u16[count] | color_sets | Indexes of color sets |

### Path (80 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | `0x0B000000 + number`, or 0xFFFFFFFF |
| 0x04 | u32[3] | zero | 0 |
| 0x10 | u32 | unknown_10 | Flags (guess) |
| 0x14 | u32 | unknown_14 | A color with 5 bits for each component (guess) |
| 0x18 | u8 | value_types | One bit for each value. See Path values. |
| 0x19 | s24 | values | Offset of a u32 array, relative to 0x18 |
| 0x1C | s16[2] | type | 0 in all files. The search for the nearest path ignores paths with the first value 2. |
| 0x20 | f32[3] | box_min | Lowest corner of all points |
| 0x2C | u32 | zero | 0 |
| 0x30 | f32[3] | box_max | Highest corner of all points |
| 0x3C | u32 | zero | 0 |
| 0x40 | s32 | count_40 | 0 in all files |
| 0x44 | s32 | unknown_44 | Relative offset of an empty array |
| 0x48 | s32 | point_count | |
| 0x4C | s32 | points | Relative offset of the PathPoint array |

### PathPoint (40 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | position | |
| 0x0C | f32 | unknown_0C | 0.0 in nearly all points |
| 0x10 | f32 | unknown_10 | 0.0 in nearly all points |
| 0x14 | u32 | unknown_14 | 0 in nearly all points |
| 0x18 | u16 | unknown_18 | 0 in nearly all points |
| 0x1A | u16 | speed | Speed at the point × 100, or 0 for the speed of the path. One type of object reads it. |
| 0x1C | u32 | flags | The search for the nearest path can ignore points with some of these flags |
| 0x20 | f32 | distance | Length of the path from the first point to this one, in straight lines |
| 0x24 | u32 | zero | 0 |

### Sound (44 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | 0xFFFFFFFF in all files |
| 0x04 | f32[3] | position | |
| 0x10 | u32 | flags | See Sound flags |
| 0x14 | u32 | sound | Hashcode. Its highest byte gives the kind, see Kinds of sounds. 0xFFFFFFFF if there is none. |
| 0x18 | u8[4] | unknown_18 | A color. It has one value for nearly all sounds of one kind (guess: for the editor). |
| 0x1C | u8 | volume | Percent. For the kind 1C, the strength of the reverb. |
| 0x1D | u8 | fade_in | Kind 1B: time to fade in the new music, in units of 0.1 seconds. See [Change of music](77-music.md#change-of-music). |
| 0x1E | u8 | fade_out | Kind 1B: time to fade out the old music |
| 0x1F | u8 | runtime | 0. The game stores `kind` of the [sound list](75-sound.md#sounddetail-12-bytes) here. |
| 0x20 | f32 | near | Distance. If `far` is 0, the game takes both distances from the [sound list](75-sound.md#sounddetail-12-bytes). |
| 0x24 | f32 | far | Distance where the sound stops |
| 0x28 | u32 | zone | Zone of the sound |

## Values

### Placement flags

| Flag | Description |
|---|---|
| 1, 2, 4 | See [Appendix D](D-unknown.md#maps). Flag 4 sets an option in a collision test. |
| 8 | The collision tests use the placement. The entity has [flag 100](42-entities.md#entity-flags). |
| 10 | The game draws the placement without a test of its box and zone |
| 20 | The placement has a color sequence |

### Repeat modes

| Value | Description |
|---|---|
| 0 | Stops at the last color set |
| 1 | Starts again |
| 2 | Goes back and forth |

### Blend curves

| Value | Description |
|---|---|
| 0 | Linear |
| 1 | Slow near each color set |
| 2 | Linear, but slow near the first and the last color set |

### Paths that the code finds by their hashcode

Triggers and scripts name all other paths.

| Hashcode | Use | Files |
|---|---|---|
| 0B000041, 0B000042 | [Camera on a path](62-cameras.md#camera-on-a-path) | `playroom` |
| 0B0000CC | Path through the level in the levels of Sparx | `mr1_spx` to `mr4_spx` |
| 0B000100 | LizHard | `realm4b` |
| 0B000116 | Upper edge of a wall: Hunter climbs down there | `realm1c`, `realm3b` |
| 0B000141 | TurtleHunterBird | `mr2_spy` |
| 0B00022B | The player slides along it, see [surface flag 8](60-collision.md#surface-flags-of-a-texture) | `realm3c` |
| 0B00023F, 0B000240 | Ineptune | `realm2z` |
| 0B000267 | Red | `realm3z` |

The same numbers can be in other files, without this use.

### Path values

The values are in the order of the bits in `value_types`, from the lowest. Only the known bit is in this table.

| Bit | Description |
|---|---|
| 3 | Speed × 100, for points with the speed 0. Without it, the speed is 8.0. One type of object reads it. |

### Sound flags

| Flag | Description |
|---|---|
| 1 | The sound is in a ChannelSound list of a zone. Without this flag, it is in the sound list of a zone. |
| 2, 80 | See [Appendix D](D-unknown.md#maps) |
| 40 | The sound plays also if its zone is not visible. No file uses this flag. |
| 10000 | Kind 1B: see [Change of music](77-music.md#change-of-music). No map uses this flag. |

### Kinds of sounds

| Highest byte | Description |
|---|---|
| 1A | [Sound effect](76-sound-banks.md) or speech |
| 1B | [Music](77-music.md) |
| 1C | Strength of the reverb, in `volume` |

## Rules

### Position of a placement

The game turns the entity around y, then around x, then around z. Then it scales along the axes of the map, and adds `position`.
For a column vector `v`, with the usual matrices for a positive angle (the matrix for z turns x toward y, the one for x turns y toward z,
and the one for y turns z toward x):

`result = scale · (Rz · Rx · Ry · v) + position`

### Color sets

- The color set of a placement is `color_set` plus the value of its color group. The value is a run-time number that the code of the game changes. Its start value is 0.
- If the sum is between two color sets, the game mixes them.
- Flag 20 in `flags` replaces this with the color sequence.

### Placements and zones

- `zone` is the zone with the position in nearly all placements. Objects such as distant scenery can be outside all zone boxes.
- A placement can be in the lists of more than one zone.

## Example

`credits.edb`, placement 0 of the only map. Offsets are from the start of the map.

```
0560  FF FF FF FF                            hashcode     none
0564  BD 7C 59 43 58 D5 65 C0 8E 09 79 42    position     217.49, −3.59, 62.26
0570  00 00 00 00                            unknown_10   0
0574  00 00 00 00 00 00 00 80 00 00 00 80    rotation     0.0, −0.0, −0.0
0580  00 00 80 3F 00 00 80 3F 00 00 80 3F    scale        1.0, 1.0, 1.0
058C  09 00 00 00                            flags 9, zone 0
0590  01 00 00 82                            entity       local hashcode, entity 1
0594  00 00 FF FF                            color_set 0, color_group −1
0598  00 00 00 00                            no color sequence
```

## Unknown

See [Appendix D](D-unknown.md#maps).
