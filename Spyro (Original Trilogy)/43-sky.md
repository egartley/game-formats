# Sky

The sky is a ball of triangles around the camera. It has colors, but no textures. It moves with the camera and only turns with it.
Every level has one as a section of the [level data](21-level-data.md). A [portal](44-portals.md) of S1 and some sublevels of S3
have one too.

- **Coordinates:** The camera is at 0. Only directions are important: the unit has no relation to the ground.
- **Order:** The game draws the sky behind all other things. In the sky, a later triangle is in front of the earlier ones.

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | Size of the section |
| 0x04 | u8[4] | background | Red, green, blue, 0. Color of the picture where there is no triangle |
| 0x08 | u32 | count | Number of parts |
| 0x0C | u32[count] | offsets | Offset of each part from byte 4 of the section |

In all three games, a part starts with the same 16 bytes. Entry 8 of S1 is a sky without the field `size`.

### Start of a part

These values are in the axes of the screen for a camera that looks along x: −y, −z and x.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | center_y | −y of the center |
| 0x02 | s16 | center_z | −z of the center |
| 0x04 | s16 | limit | Smallest depth of the center at which the part is visible, see Rules |
| 0x06 | s16 | center_x | x of the center |
| 0x08 | s16 | origin_y | −y of the origin |
| 0x0A | s16 | origin_z | −z of the origin |
| 0x0C | u16 | counts | S1: `u16 vertices`. S2 and S3: `u8 vertices, u8 colors`. These are the numbers of vertices and colors |
| 0x0E | s16 | origin_x | x of the origin |

### Rest of a part, S1

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u16 | faces | Number of faces |
| 0x12 | u16 | colors | Number of colors |
| 0x14 | u8[4] | animations | 0xFF in all files. The field has no effect, because the sky has no animations. The code tests it in the same way as the field of a [part of the ground](41-ground.md) |
| 0x18 | Vertex[vertices] | | Same form as a [vertex of the ground](41-ground.md#vertex-4-bytes), factor 1 for z |
| | Color[colors] | | `u8` red, green, blue, 0x30 |
| | Face[faces] | | The part ends here |

A `Face` is two words: vertex numbers, then color numbers. Both have the first number in bits 22 to 31, the second in bits 12 to 19
and the third in bits 2 to 9. The other bits are 0.

### Rest of a part, S2 and S3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x10 | u16 | items_size | Size of `items` in bytes |
| 0x12 | u16 | starts_size | Size of `starts` in bytes. It is `4 × number of strips` |
| 0x14 | Vertex[vertices] | | Same form as in S1 |
| | Color[colors] | | Same form as in S1 |
| | u32[] | starts | One for each strip, see Strips |
| | u16[] | items | Filled to a multiple of 4 bytes |

### Strips

A strip has 1 to 8 triangles. It uses one word of `starts` and one item for each triangle.

| Word of `starts` | Contents |
|---|---|
| Bits 0 to 2 | Number of triangles behind the first one |
| Bits 3 to 9 | Color of corner `c` |
| Bits 10 to 16 | Color of corner `b` |
| Bits 17 to 23 | Color of corner `a` |
| Bits 24 to 31 | Vertex of corner `c` |

| Item | Bits 0 to 7 | Bits 8 to 14 | Bit 15 |
|---|---|---|---|
| First of a strip | Vertex of corner `b` | Vertex of corner `a`, in bits 8 to 15 | A part of the vertex number |
| Others | Vertex of the new corner `c` | Color of the new corner `c` | Which edge continues |

Each triangle has the corners `a`, `b` and `c`. Two of them come from the previous triangle:

| Bit 15 | New `a` | New `b` |
|---|---|---|
| 0 | Old `c` | Old `b` |
| 1 | Old `b` | Old `c` |

## Rules

- The position of a vertex is `origin + vertex`.
- A part is visible if the center has a depth of more than `limit` in front of the camera. `limit` is
  `length of the center × cos(angle of the part + 43°)` in S1. In S2 and S3 the angle is 45° instead of 43°. The angle of the part is the largest angle between the center and a
  vertex.
- The [visibility data](45-visibility.md) also selects parts.
- If all corners of a triangle have the same color, the game draws it with one color. This does not change the picture.
