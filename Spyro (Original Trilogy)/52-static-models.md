# Static models

A static model has fixed vertices. See [Models](50-models.md) for axes, colors and texture words.

## Layout

### Spyro 1

These models have no textures.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | vertex_count | |
| 0x01 | u8 | face_count | |
| 0x02 | u8 | shadow | Size of the shadow |
| 0x03 | u8 | mark | 0xFF |
| 0x04 | u32 | vertices | |
| 0x08 | u32 | color_table | |
| 0x0C | u32 | faces | |
| 0x10 | s8[vertex_count][3] | normals | Only if `vertices` is not 0x10. Order: z, x, y |

A vertex has 24 bits: z = s8 bits 0 to 7 × 4, x = s9 bits 7 to 15 × 2, y = s9 bits 15 to 23 × 2.

| Word of a face | Bits | Description |
|---|---|---|
| 0 | 0, 1 | Flags: 1 = one color from the normal, 2 = strong shine |
| | 2 to 8, 9 to 15, 16 to 22, 23 to 29 | Vertices d, c, b, a. If c = d, the face is a triangle. |
| 1 | | Without flag 1: colors of d, c, b, a in the same bits, and bits 0 and 1 move the face in the sort order |
| | | With flag 1: normal, y = s8 bits 8 to 15, x = s8 bits 16 to 23, z = s8 bits 24 to 31 |

If the model has `normals`, the color numbers are numbers of normals.

### Spyro 2 and Spyro 3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | parts | −1 × number of parts |
| 0x04 | u8[4] | sounds | 0xFF: none |
| 0x08 | u32[2] | collision | Offsets of [collision models](50-models.md#collision-model). The second is 0 in all files. |
| 0x10 | u32 | data | |
| 0x14 | u32[] | part_offsets | From the start of the model |

An object shows one part at a time. The part is in the [object](55-objects.md). Examples: the gems, the letters A to Z, the digits.

| Offset of the part | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | colors | Number of colors |
| 0x01 | u8 | high | Number of vertices |
| 0x02 | u8 | low | Number of vertices of the low detail faces |
| 0x03 | u8 | shadow | Size of the shadow |
| 0x04 | u8[4] | bounds | For the visibility test: 0.31, 1, 0.59 and 0.78 × distance of the farthest vertex / 64, approximately |
| 0x08 | u16 | faces | These four offsets are from `data` |
| 0x0A | u16 | color_table | |
| 0x0C | u16 | low_faces | |
| 0x0E | u16 | low_colors | |
| 0x10 | u32[high] | vertices | x = s11 bits 11 to 21, y = s12 bits 0 to 11, z = s11 bits 21 to 31, all × 2 |

The faces are as in [animated models](51-animated-models.md#faces-of-spyro-2-and-spyro-3), with these differences:

| Word | Bits | Description |
|---|---|---|
| 0 | 0 to 6, 7 to 13, 14 to 20, 21 to 27 | Vertices d, c, b, a |
| | 28 to 31 | s4, moves the face in the sort order |
| 1 | 0, 1 | 2 = shine: the face has a normal. 1 (with 2) = the first color pair, and visible from behind when it is near |
| | 7 to 14, 15 to 22, 23 to 30 | With flag 2: normal y, x, z, s8 |

## Rules

- The visible side is the same as in [animated models](51-animated-models.md#visible-side), except for the quads of Spyro 1. There a, b, c is visible if it is clockwise, and d, b, c if it is counterclockwise.
- For the colors of faces with a normal, see [Drawing](54-drawing.md).
