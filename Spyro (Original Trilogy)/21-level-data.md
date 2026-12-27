# Level data

Level data is subfile 1 of a [level](20-level.md). It is a series of sections. The game stores no index of them: each section is behind
the previous one.

## Layout

A `Section` starts with `u32 size`. The size includes these 4 bytes. The next section is at the start of the section + `size`.
A `List` is a section with a list of offsets, see List. Parts with a different type have no size field.

### Spyro 1

| Type | Name | Description |
|---|---|---|
| Section | textures | [Textures](40-textures.md) |
| List | ground | [Ground](41-ground.md). Offsets of the parts |
| Section | visibility | [Visibility](45-visibility.md). Not in short level data |
| List | surfaces | [Surface types](60-collision.md#surfaces). Not in short level data |
| Section | collision | [Collision](60-collision.md). Not in short level data |
| Section | sky | [Sky](43-sky.md) |
| u32 | portal_count | This and all parts below are not in short level data |
| Portal[portal_count] | portals | [Portals](44-portals.md) |
| Section | class_data | See Class data |
| Section | sounds | [Sounds](70-sounds.md) |

Short level data is in the title, the intro, the endings (entries 4 to 7) and the credits levels (entries 83 to 102).

### Spyro 2 and Spyro 3

| Type | Spyro 2 | Spyro 3 | Description |
|---|---|---|---|
| Section | textures | textures | [Textures](40-textures.md) |
| Section | ground | ground | See Ground section |
| Section | ground_visibility | | [Visibility](45-visibility.md). In Spyro 3 in subfile 2 |
| Section | sky_visibility | | In Spyro 3 in subfile 2 |
| List | surfaces | surfaces | [Surface types](60-collision.md#surfaces) |
| Section | effects | effects | See Effects |
| s32[3] | water_color | water_color | Red, green, blue × 16. See Water color |
| Section | collision | collision | [Collision](60-collision.md) |
| Section | sky | sky | [Sky](43-sky.md) |
| Section | portals | portals | [Portals](44-portals.md) |
| Section | class_data | class_data | See Class data |
| Section | | characters | See Characters (Spyro 3) |
| Section | camera_paths | camera_paths | See Camera paths |
| u8[32] | level_sounds | level_sounds | See Level sounds |
| Section | sounds | sounds | [Sounds](70-sounds.md) |

The credits levels (Spyro 2: entries 188 to 197, Spyro 3: 184 to 195) have a shorter form: textures, ground, the two
visibility sections, and the sky. Only the first credits level then has the sounds.

### List

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | count | |
| 0x08 | u32[count] | offsets | From byte 4 of the section |

### Ground section

This is the form of Spyro 2 and Spyro 3. In Spyro 1, the ground is a List.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | records_size | 4 + 28 × number of records |
| 0x08 | MovingPart[] | moving_parts | See Moving ground parts |
| | u32 | count | At 0x04 + `records_size` |
| | u32[count] | offsets | From byte 4 of the section |

### Moving ground parts

Some parts of the [ground](41-ground.md) move together, for example a platform. The code of the level moves a group to a position. (28 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | ground_part | Number of the part |
| 0x02 | s16 | group | |
| 0x04 | s32[3] | origin | x, y, z. Origin of the part, from the position of the group. z is in units of 2 ground units. |
| 0x10 | s32[3] | center | x, y, z. Center of the bounding sphere, from the position of the group |

The position of the group is not in the record. In the file, all parts of a group give the same position.

### Effects

Data for light and movement of the ground. No code reads this section: the loader only stores its address. So it has no effect in the game, and the
code does not show the meaning of `value` and `size`. Values from 64 to 127 are the most frequent in `water` and `sway`. Vertices at the same place have the
same value, and the values of near vertices are a little more similar than those of other vertices.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | water | Offset of the list `water` from byte 4 of the section |
| 0x08 | u32 | sway | Offset of the list `sway` from byte 4 |
| 0x0C | u32 | light_count | |
| 0x10 | u8[4] | light_color | Red, green, blue, 0 |
| 0x14 | EffectPart[light_count] | light | Then the items |
| | u32, EffectPart[] | water | Count, parts, items |
| | u32, EffectPart[] | sway | Count, parts, items |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | ground_part | Number of the part |
| 0x01 | u8 | count | Number of items |
| 0x02 | u16 | first | Position of the first item, in words of 4 bytes. `light`: from `light_count`. Others: from the count of the list. |

| List | Items of a part | Item |
|---|---|---|
| light | One for each color of the part | u8[3] near color of the part, u8 value |
| water | One for each vertex of the high detail geometry. The part has flag 1000. | u8 value, u8 vertex, u16 size: 124 to 448, mostly 128 and mostly the same in a part |
| sway | Some vertices of the high detail geometry. The part does not have flag 1000. | u8 value, 0, u8 vertex, 0, then the 4 bytes of the vertex in the part |

### Water color

If the camera is below the surface of the water, the game mixes this color with that of the sky background. It is also the color of particles in some levels.

### Camera paths

Recorded flights of the camera. The code of the level plays them.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | count | |
| 0x08 | s32[count] | offsets | Each offset is from its own position |

Zeros can follow the offsets. A path has `u32 count` and then the steps, one for each frame of the camera (12 bytes):

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16[3] | position | x, y, z, in units of 4 position units |
| 0x06 | s16[3] | angles | Around the view axis, up or down, around the vertical axis. 4096 is one turn. |

### Level sounds

Objects that make the sound of a place (water, wind) have an index in this table. The value is the index of a [sound](70-sounds.md). 0xFF: none.

### Class data

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | count | |
| 0x08 | Block[count] | | |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | class | Class of an object |
| 0x02 | s16 | size | Size of `data` |
| 0x04 | u8[size] | data | Depends on the class |

### Characters (Spyro 3)

The names of the dragons that come out of the eggs. See [Characters](27-characters.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | room | Offset of the free space from byte 4 of the section |
| 0x08 | Character[8] | | |
| 0x68 | u8[] | names | Text, each name ends with 0 |
| | u8[] | free space | The game loads one of subfiles 12 to 17 here. The size is that of the largest one. |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | name | Offset from byte 4 of the section |
| 0x04 | u8[3] | | 0x80 in all files. Not read |
| 0x07 | s8 | kind | 1 to 5: the look of the dragon, mostly its colors. 0: 48 dragons with different looks. The game only reads −1: there is no dragon in the egg. |
| 0x08 | u8[3] | | 0x80 in all files. Not read |
| 0x0B | u8 | name_side | Side of the name on the text box. Usually 0; 1 is the other side. |

Record `i` belongs to subfile `12 + i`. The records without a subfile contain random data.

## Rules

- After the last section, the subfile contains only zeros.

