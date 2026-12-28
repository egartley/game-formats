# Static models

A static model has fixed vertices. See [Models](50-models.md) for axes, colors and texture words.

## Layout

### S1

These models have no textures.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | vertex_count | Number of vertices |
| 0x01 | u8 | face_count | Number of faces |
| 0x02 | u8 | shadow | Size of the shadow |
| 0x03 | u8 | mark | 0xFF |
| 0x04 | u32 | vertices | Offset of the vertices, 3 bytes each |
| 0x08 | u32 | color_table | Offset of the colors, 4 bytes each |
| 0x0C | u32 | faces | Offset of the faces, 8 bytes each |
| 0x10 | s8[vertex_count][3] | normals | Only if `vertices` is not 0x10. Order: z, x, y |

The offsets are from the start of the model. A vertex has 24 bits: z = s8 bits 0 to 7 × 4, x = s9 bits 7 to 15 × 2, y = s9 bits 15 to 23 × 2.

| Word of a face | Bits | Description |
|---|---|---|
| 0 | 0, 1 | Flags, see the next table |
| | 2 to 8, 9 to 15, 16 to 22, 23 to 29 | Vertices of `d`, `c`, `b`, `a`. If `c` and `d` are the same vertex, the face is a triangle. |
| 1 | | Without flag 1: colors of `d`, `c`, `b`, `a` in the same bits, and bits 0 and 1 move the face in the sort order |
| | | With flag 1: normal, y = s8 bits 8 to 15, x = s8 bits 16 to 23, z = s8 bits 24 to 31 |

| Flag | Description |
|---|---|
| 1 | The face has a normal instead of colors. Its one color comes from a [material](54-drawing.md#materials-of-s1) |
| 2 | Only with flag 1: the color comes from a [color pair](54-drawing.md#color-pairs) instead |

If the model has `normals`, the color numbers are numbers of normals. The game makes the color of each normal from the material.

### S2 and S3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | parts | −1 × number of parts |
| 0x04 | u8[4] | sounds | Numbers of sounds, or 0xFF for no sound |
| 0x08 | u32[2] | collision | Offsets of [collision models](50-models.md#collision-model). The second is 0 in all files. |
| 0x10 | u32 | data | Offset of the data from the start of the model |
| 0x14 | u32[] | part_offsets | Offset of each part from the start of the model |

A moby shows one part at a time. The part is in the [moby](55-mobys.md). Examples: the gems, the letters A to Z, the digits.

| Offset of the part | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | colors | Number of colors |
| 0x01 | u8 | high | Number of vertices |
| 0x02 | u8 | low | Number of vertices of the low detail faces |
| 0x03 | u8 | shadow | Size of the shadow |
| 0x04 | u8[4] | bounds | For the visibility test. `bounds[1]` is the distance of the farthest vertex from the origin / 64. The others are 5/16, 19/32 and 25/32 of it, for the indexes 0, 2 and 3 |
| 0x08 | u16 | faces | Offset of the faces from `data` |
| 0x0A | u16 | color_table | Offset of the colors from `data` |
| 0x0C | u16 | low_faces | Offset of the low detail faces from `data` |
| 0x0E | u16 | low_colors | Offset of the colors for the low detail faces from `data` |
| 0x10 | u32[high] | vertices | x = s11 bits 11 to 21, y = s12 bits 0 to 11, z = s11 bits 21 to 31, all × 2 |

The faces are as in [animated models](51-animated-models.md#faces-of-s2-and-s3), with these differences:

| Word | Bits | Description |
|---|---|---|
| 0 | 0 to 6, 7 to 13, 14 to 20, 21 to 27 | Vertices of `d`, `c`, `b`, `a` |
| | 28 to 31 | s4, moves the face in the sort order |
| 1 | 0, 1 | Flags, see the next table |
| | 7 to 14, 15 to 22, 23 to 30 | With flag 2: y, x, z of the normal, each s8 |

| Flag | Description |
|---|---|
| 1 | Only with flag 2: the face uses the first [color pair](54-drawing.md#color-pairs), not the second, and is visible from behind when it is near |
| 2 | The face has a normal instead of colors |

## Rules

- The visible side is the same as in [animated models](51-animated-models.md#visible-side), except for the quads of S1. There `a`, `b`, `c` is visible if it is
  clockwise, and `d`, `b`, `c` if it is counterclockwise.
- For the colors of faces with a normal, see [Drawing](54-drawing.md).
