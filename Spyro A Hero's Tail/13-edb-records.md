# EDB records

The records in the tables of an [EDB](12-edb.md). All of them start with the 16 bytes of the
[common part](12-edb.md#common-part-of-a-record-16-bytes). This page gives the fields after it.

[Scripts](30-scripts.md), [maps](20-maps.md), [particles](44-particles.md), [swooshes](45-swooshes.md) and [fonts](73-fonts.md) have only the common part.

## Layout

### Reference (16 bytes)

A reference has only the common part, and its `hashcode` is 0. It gives the section and offset of data that is not in another table.

- The zone entities of maps, and the split entities in them. The index of a reference is in the map and in the zone entity. See Zones.
- In `text.edb` and `gamestat.edb`: the [lists of texts](72-text.md), in the sections other than the first. The spreadsheet has the indexes.

### Entity (20 bytes)

The data is described in [Entities](42-entities.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u8 | level_flags | `flags` of the first DetailLevel, or 0 if there are no detail levels |
| 0x11 | s24 | levels | Signed offset of the detail levels, relative to the position of `level_flags`, or 0 if there are none |

The game reads the two fields as one s32 and shifts it to the right by 8 bits.

### DetailLevel (24 bytes)

An array of this structure is between the table of entities and the hash table of the textures. It ends with a u32 that is 0, in the place of the next `entity`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | entity | Relative offset of an entity record in the same table. The first level is the entity that has the detail levels. |
| 0x04 | f32 | start | Distance. See Detail levels. |
| 0x08 | f32 | end | Distance where the entity is no longer visible, for levels with flag 8 |
| 0x0C | f32 | morph | Second distance for flag 4. 0 in all levels. |
| 0x10 | f32 | near_fade | Distance for flag 10 |
| 0x14 | s16 | unknown_14 | −1 |
| 0x16 | u16 | flags | See Flags of a detail level |

### Animation (32 bytes)

The data is described in [Animations](51-animations.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u32 | offset_2 | Offset of the second block of data, in the same section |
| 0x14 | u32 | runtime_2 | 0. The game stores the address of the second block here. |
| 0x18 | u32 | size_2 | Size of the second block |
| 0x1C | u32 | skin | Local hashcode of the skin, or 0xFFFFFFFF. See [Skin of an animation](51-animations.md#skin-of-an-animation). |

### Skin (28 bytes)

The data is described in [Skins](50-skins.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u32 | local_hashcode | `0x8D000000 + i`, where `i` is the index of the record |
| 0x14 | u32[2] | zero | 0 |

### Animation mode (20 bytes)

The data is described in [Animation modes](52-animation-modes.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u32 | count | Number of transitions in the data. If the value is 0, `offset` is that of other data. |

More than one record can have the same `offset`.

### Animation set (20 bytes)

The data is described in [Animation modes](52-animation-modes.md#track-8--12--count-bytes).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u32 | count | Number of tracks in the data. If the value is 0, `offset` is that of other data. |

### Spreadsheet (20 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u32 | kind | 1 for texts, 2 for other values. The data is described in [Spreadsheets](70-spreadsheets.md). |

### Texture (28 bytes)

The data is described in [Textures](40-textures.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u16 | width | Same as the first u16 in the data |
| 0x12 | u16 | height | Same as the second u16 in the data |
| 0x14 | u32 | flags | Type of the surface, such as ice or lava. See [Surface flags](60-collision.md#surface-flags-of-a-texture). |
| 0x18 | u32 | render_flags | See [Render flags](40-textures.md#render-flags) |

## Values

### Flags of a detail level

| Flag | Description |
|---|---|
| 1 | The game uses the method with fading. See Detail levels. |
| 2 | Without flag 8: the game subtracts the radius from `start` |
| 4 | The game calculates a blend value from the distance, `start` and `morph`. No file uses this flag. |
| 8 | The entity fades out between `start` and `end` |
| 10 | The entity fades near the distance `near_fade`. This flag also selects the method with fading. |
| 20 | Another detail level follows |

## Rules

### Detail levels

The game calculates the distance from the position of the object to the camera (guess), and then goes through the levels.
The first level with a limit that is larger than the distance is the visible one. A limit of 0 is always sufficient.

| Flags in the first level | Limit |
|---|---|
| Neither 1 nor 10 | `start` |
| 1 or 10, and the level has flag 8 | `end + radius` |
| 1 or 10, and the level has flag 2 but not 8 | `start − radius` |
| 1 or 10, and the level has neither 2 nor 8 | `start` |

- `radius` is half the diagonal of the bounding box of the entity that has the detail levels.
- A level with flag 8 starts to fade at the distance `start − radius`. If another level follows, the game draws both levels during the fade.
- If the distance is larger than the limit of a last level with flag 8, the game does not draw the entity.

### Second block of an animation

The second block ends exactly where the next data or the section ends: `offset_2 + size_2`.

### Zones

A [map](20-maps.md) has an array of zones. Each zone has the index of a reference to its zone entity, and this entity has the indexes of references to split entities.
Each reference of a level is used exactly one time.

| Data | Offset | Type | Description |
|---|---|---|---|
| Map | 0x84 | u32 | Number of zones |
| Map | `0x88 + 0x84 × i` | u32 | Index of the reference to the zone entity of zone `i` |
| Zone entity | 0x54 | u8 | Number of split entities |
| Zone entity | `0x58 + 0x14 × k` | u32 | Index of the reference to the split entity `k` |

## Example

`chesthd.edb`, entity 3 and its detail levels. Offsets are from the start of the file.

```
0154  33 02 00 02            hashcode         0x02000233
0158  00 00                  section          0
015A  06 00                  debug_index      6
015C  90 2A 00 00            offset           0x2A90
0160  00 00 00 00            runtime          0
0164  09 18 00 00            level_flags 9, levels 0x164 + 0x18 = 0x17C
      ...
017C  D8 FF FF FF            entity           0x17C − 0x28 = 0x154: entity 3
0180  00 00 20 42            start            40.0
0184  00 00 40 42            end              48.0
0188  00 00 00 00            morph            0.0
018C  00 00 00 00            near_fade        0.0
0190  FF FF                  unknown_14       −1
0192  09 00                  flags            fade, no other level
0194  00 00 00 00            end of the detail levels
```

## Unknown

See [Appendix D](D-unknown.md#edb).
