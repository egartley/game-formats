# Ground

The ground is the fixed geometry of a level: terrain, buildings and water. It is a list of parts in the [level data](21-level-data.md).
The three games have the same structure with small differences. Spyro 2 and Spyro 3 are the same.

| Subpage | Subject |
|---|---|
| [42 Ground animation](42-ground-animation.md) | Vertices and colors that change with time |

- **Coordinates:** x and y are horizontal, z is up, and the axes are right-handed. One ground unit = 16 position units of objects and camera.
- **Detail:** Each part has high detail geometry and low detail geometry. The game selects by distance.

## Layout

### Part

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | center_y | Center of the bounding sphere |
| 0x02 | s16 | center_x | |
| 0x04 | u16 | radius | Radius and flags, see Part flags |
| 0x06 | s16 | center_z | |
| 0x08 | s16 | origin_y | Added to each vertex |
| 0x0A | s16 | origin_x | |
| 0x0C | u16 | first_face | Number of the first high face. 0xFFFF: no high faces |
| 0x0E | s16 | origin_z | |
| 0x10 | u8 | low_vertices | Number |
| 0x11 | u8 | low_colors | Number |
| 0x12 | u8 | low_faces | Number |
| 0x13 | u8 | options | Spyro 1: 0. Spyro 2 and 3: see Options |
| 0x14 | u8 | vertices | Number |
| 0x15 | u8 | colors | Number, in one set |
| 0x16 | u8 | faces | Number |
| 0x17 | u8 | low_words | Size of the low detail geometry / 4. Spyro 2 and 3: 0 if there is no high detail geometry |
| 0x18 | u8[4] | animations | 0xFF in all files. The game writes the numbers of the animations here. |
| 0x1C | Vertex[low_vertices] | | Low detail geometry |
| | Color[low_colors] | | |
| | LowFace[low_faces] | | |
| | Vertex[vertices] | | High detail geometry, at 0x1C + 4 × `low_words` |
| | Color[colors] | near_colors | |
| | Color[colors] | far_colors | |
| | Face[faces] | | The part ends here |

### Vertex (4 bytes)

| Bits | Contents |
|---|---|
| 0 to 9 | z |
| 10 to 20 | y |
| 21 to 31 | x |

Position = origin + vertex. In Spyro 1, all vertices have the same scale. In Spyro 2 and Spyro 3, multiply z before the addition:

| Vertices | Factor for z |
|---|---|
| Low detail | 2 |
| High detail | 2 |
| High detail, part with flag 1000 | 1/4 |

### Color (4 bytes)

Red, green, blue, 0. 128 is the neutral value for a texture.

### Face (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[4] | vertex | Corner 3, 2, 1, 0 |
| 0x04 | u8[4] | color | Color of corner 3, 2, 1, 0 |
| 0x08 | u32 | word_08 | See Face words |
| 0x0C | u32 | word_0C | See Face words |

The corners 0, 1, 2, 3 go around the face. If corners 2 and 3 are the same, the face is a triangle with the corners 0, 1, 2.

### LowFace (8 bytes)

| Offset | Spyro 1 | Spyro 2 and 3 | Contents |
|---|---|---|---|
| 0x00 | Bits 26 to 31, 20 to 25, 14 to 19, 8 to 13 | Bits 24 to 30, 17 to 23, 10 to 16, 3 to 9 | Vertex of corner 0, 1, 2, 3 |
| | Bit 7 | Bit 31 | The face has two sides |
| | Bits 0 to 4 | | Added to the distance when the game selects near faces |
| 0x04 | Bits 26 to 31, 20 to 25, 14 to 19, 8 to 13 | Bits 25 to 31, 18 to 24, 11 to 17, 4 to 10 | Color of corner 0, 1, 2, 3 |
| | Bits 3 to 7 | Bits 0 to 3 | Added to the depth for sorting |
| | Bit 2 | | Translucent |
| | Bits 0, 1 | | Blend mode, if translucent |

Here the corners are a strip: the triangles are 0, 1, 2 and 1, 3, 2. If corners 2 and 3 are the same, the face is a triangle.
Low faces have no texture.

## Values

### Part flags

The radius is in bits 0 to 12 (Spyro 1) or 0 to 11 (Spyro 2 and 3). The other bits are flags.

| Flag | Description |
|---|---|
| 1000 | Spyro 2 and 3: a surface that is drawn separately, almost always flat water. See Water parts. |
| 2000 | The low detail geometry is not drawn |
| 4000 | The high detail geometry is not drawn |
| 8000 | Spyro 1: the low detail geometry is drawn at all distances. Spyro 2 and 3: it is drawn from a shorter distance. |

### Water parts (Spyro 2 and 3)

| | Part with flag 1000 | Part without flag 1000 |
|---|---|---|
| Scale of z in the high detail geometry | 1/4 | 2 |
| Low detail geometry | Never. Flag 2000 is also set. | Almost always |
| [Neighbors](#neighbors) of its faces | Never | Yes |
| [Vertex animation](42-ground-animation.md) | Never | Possible |
| In the list `water` of the [effects](21-level-data.md#effects) | Always, if the level has the section | Never |

Translucent faces are also in parts without flag 1000: waterfalls and other steep surfaces, surfaces with a vertex animation, and a few pools.
All these pools have ground below the water. But many parts with flag 1000 also have ground below the water, so this is not a rule.

### Options

Spyro 2 and 3.

| Bits | Contents |
|---|---|
| 0, 1 | The low detail geometry starts nearer to the camera: 0x200 units for each step |
| 7 | The part does not change with the color of the light in the level |

### Face words

| Contents | Spyro 1 | Spyro 2 and 3 |
|---|---|---|
| Texture | `word_08`, bits 0 to 6 | `word_0C`, bits 0 to 6 |
| Translucent | `word_08`, bit 7 | In the [texture](40-textures.md#reference-8-bytes) |
| No texture | `word_08`, bits 0 to 7 are all 1. Such a face is opaque. | |
| Rotation of the texture, triangle | `word_08`, bits 8, 9 | `word_0C`, bits 12, 13 |
| Added to the depth for sorting | `word_0C`, bits 3 to 5 | `word_0C`, bits 7 to 9 |
| The visible side is the other side | `word_0C`, bit 1 | `word_0C`, bit 10 |
| The face has two sides | `word_0C`, bit 2 | `word_0C`, bit 11 |
| The color fades 0x2000 depth units later | `word_0C`, bit 0 | |
| The face is never divided into 16 parts | `word_0C`, bit 6 | |
| The face is never divided | `word_0C`, bit 7 | |

### Neighbors

Edge i is between corner i and the next corner. The neighbor is the face at the other side of the edge. 0: no neighbor.

In Spyro 1, a neighbor is a signed 12-bit number: number of the neighbor − number of this face.

| Edge | Quad | Triangle |
|---|---|---|
| 0 | `word_08`, bits 20 to 31 | `word_08`, bits 20 to 31 |
| 1 | `word_08`, bits 8 to 19 | `word_0C`, bits 8 to 19 |
| 2 | `word_0C`, bits 20 to 31 | `word_0C`, bits 20 to 31 |
| 3 | `word_0C`, bits 8 to 19 | |

In Spyro 2 and Spyro 3, a neighbor is an unsigned 13-bit number: the number of the face.

| Edge | Quad | Triangle |
|---|---|---|
| 0 | `word_08`, bits 19 to 31 | `word_08`, bits 19 to 31 |
| 1 | `word_08`, bits 6 to 18 | `word_08`, bits 6 to 18 |
| 2 | Low 6 bits: `word_08`, bits 0 to 5. High 7 bits: `word_0C`, bits 12 to 18 | Low 6 bits: `word_08`, bits 0 to 5. High 7 bits: bits 1 to 7 of the byte at 0x04 |
| 3 | `word_0C`, bits 19 to 31 | |

The byte at 0x04 is the color of corner 3, which a triangle does not have.

### Texture corners

(0, 0) is the first corner of the [texture reference](40-textures.md#reference-8-bytes).

| Face | Rotation | Corner 0 | Corner 1 | Corner 2 | Corner 3 |
|---|---|---|---|---|---|
| Quad | | 0, 0 | 31, 0 | 31, 31 | 0, 31 |
| Triangle | 0 | 0, 0 | 31, 0 | 0, 31 | |
| Triangle | 1 | 31, 0 | 31, 31 | 0, 0 | |
| Triangle | 2 | 31, 31 | 0, 31 | 31, 0 | |
| Triangle | 3 | 0, 31 | 0, 0 | 31, 31 | |

## Rules

- The high faces of a ground have numbers from 1 without a gap. The number of a face = `first_face` + its index in the part.
- The game uses the neighbors to close the gaps next to a divided face. In a part with a
  [vertex animation](42-ground-animation.md), some neighbors have the same edge only in a later frame of the animation, not in the file.
- Spyro 2 and 3: a face in a part with flag 1000 has no neighbors. A face of another part can have such a face as a neighbor.
- Spyro 2 and 3: the edges of a few neighbors have a difference of 1 or 2 ground units.
- A sublevel of Spyro 3 has its own face numbers. It uses the textures of the level.
- The game uses `near_colors` for near vertices, `far_colors` for far vertices, and a mix between them.
- All vertices are inside the bounding sphere.

## Example

Entry 11 of Spyro 1, the part at 0x26E80 of the level data. Offsets are from the start of the part.

```
00  F7 16 3D 06 A5 02 A6 01     center (1597, 5879, 422), radius 677, no flags
08  9A 15 D8 03 2D 00 C0 00     origin (984, 5530, 192), first_face 45
10  15 08 08 00                 21 low vertices, 8 low colors, 8 low faces
14  04 03 01 2D                 4 vertices, 3 colors, 1 face, 45 words of low detail
...
D0  00 98 07 75                 vertex 0      (936, 486, 0) + origin = (1920, 6016, 192)
...
E0  1A A8 F2 00                 near color 0
...
F8  03 02 01 00                 corners 0 to 3: vertices 0, 1, 2, 3
FC  02 02 01 00                 corners 0 to 3: colors 0, 1, 2, 2
100 1B F3 0F 00                 texture 27, neighbor −13 at edge 1, none at edge 0
104 18 00 00 00                 depth 3, no neighbors at edges 2 and 3
```
