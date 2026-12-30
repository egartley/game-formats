# Ground

The ground is the fixed geometry of a level: terrain, buildings and water. It is a list of parts in the [level data](21-level-data.md).
The three games have the same structure with small differences. S2 and S3 have the same structure and the same rules.

| Subpage | Subject |
|---|---|
| [42 Ground animation](42-ground-animation.md) | Vertices and colors that change with time |

- **Coordinates:** x and y are horizontal, z is up, and the axes are right-handed. One ground unit = 16 position units of mobys and camera.
- **Detail:** Each part has high detail geometry (high faces) and low detail geometry (low faces). The game selects by depth, see [Distances](#distances).
- **Depth:** The distance from the camera in the direction of view, in ground units.

## Layout

### Part

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | center_y | y of the center of the bounding sphere |
| 0x02 | s16 | center_x | x of the center |
| 0x04 | u16 | radius | Radius of the bounding sphere and flags, see Part flags |
| 0x06 | s16 | center_z | z of the center |
| 0x08 | s16 | origin_y | The game adds the origin to each vertex |
| 0x0A | s16 | origin_x | |
| 0x0C | u16 | first_face | Number of the first high face. 0xFFFF if the part has no high faces |
| 0x0E | s16 | origin_z | |
| 0x10 | u8 | low_vertices | Number of vertices of the low detail geometry |
| 0x11 | u8 | low_colors | Number of colors of the low detail geometry |
| 0x12 | u8 | low_faces | Number of low faces |
| 0x13 | u8 | options | S2 and S3: see Options. 0 in all files of S1 |
| 0x14 | u8 | vertices | Number of vertices of the high detail geometry |
| 0x15 | u8 | colors | Number of colors in `near_colors`, and also in `far_colors` |
| 0x16 | u8 | faces | Number of high faces |
| 0x17 | u8 | low_words | Size of the low detail geometry / 4. In S2 and S3, it is 0 if the part has no high detail geometry. |
| 0x18 | u8[4] | animations | 0xFF in all files. While the game runs, it writes the numbers of the [animations](42-ground-animation.md) of the part here: low vertices, low colors, vertices, colors. |
| 0x1C | Vertex[low_vertices] | | Low detail geometry starts here |
| | Color[low_colors] | | |
| | LowFace[low_faces] | | |
| | Vertex[vertices] | | High detail geometry starts here, at `0x1C + 4 × low_words` |
| | Color[colors] | near_colors | Colors for near vertices, see Colors of the high faces |
| | Color[colors] | far_colors | Colors for far vertices |
| | Face[faces] | | The part ends behind the last face |

### Vertex (4 bytes)

| Bits | Contents |
|---|---|
| 0 to 9 | z |
| 10 to 20 | y |
| 21 to 31 | x |

The three numbers are unsigned. The position of a vertex is `origin + vertex`, in ground units. In S2 and S3, multiply z of the vertex by a factor before the addition:

| Vertices | Factor for z |
|---|---|
| Low detail | 2 |
| High detail | 2 |
| High detail, part with flag 1000 | 1/4 |

### Color (4 bytes)

The bytes are red, green, blue and 0. The value 128 does not change the color of a texture.

### Face (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[4] | vertex | Index of the vertex of corner 3, 2, 1, 0 |
| 0x04 | u8[4] | color | Index of the color of corner 3, 2, 1, 0 |
| 0x08 | u32 | word_08 | See Face words |
| 0x0C | u32 | word_0C | See Face words |

The corners 0, 1, 2, 3 go around the face. If corners 2 and 3 have the same vertex, the face is a triangle with the corners 0, 1, 2.

### LowFace (8 bytes)

| Offset | S1 | S2 and S3 | Contents |
|---|---|---|---|
| 0x00 | Bits 26 to 31, 20 to 25, 14 to 19, 8 to 13 | Bits 24 to 30, 17 to 23, 10 to 16, 3 to 9 | Index of the vertex of corner 0, 1, 2, 3 |
| | Bit 7 | Bit 31 | 1 if both sides of the face are visible, else 0 |
| | Bits 5, 6 | Bits 0 to 2 | 0 |
| | Bits 0 to 4 | | 31 if the game draws the face at all depths, else 0. See Distances. |
| 0x04 | Bits 26 to 31, 20 to 25, 14 to 19, 8 to 13 | Bits 25 to 31, 18 to 24, 11 to 17, 4 to 10 | Index of the color of corner 0, 1, 2, 3 |
| | Bits 3 to 7 | Bits 0 to 3 | `sort`: moves the face back in the drawing order, see Drawing order |
| | Bit 2 | | 1 if the face is translucent, else 0 |
| | Bits 0, 1 | | Blend mode of the graphics hardware, if the face is translucent |

Here the corners are a strip: the triangles are 0, 1, 2 and 1, 3, 2. If corners 2 and 3 have the same vertex, the face is a triangle.
Low faces have no texture.

## Values

### Part flags

The radius is in bits 0 to 12 (S1) or 0 to 11 (S2 and S3). It is in ground units. The other bits are flags.

| Flag | Description |
|---|---|
| 1000 | S2 and S3: a surface of water that the game draws separately. It is almost always flat. See Water parts. |
| 2000 | The game does not draw the low detail geometry |
| 4000 | The game does not draw the high detail geometry |
| 8000 | The game draws the low detail geometry at a smaller depth than usual, see Distances. No part of S3 has this flag. |

### Water parts (S2 and S3)

| | Part with flag 1000 | Part without flag 1000 |
|---|---|---|
| Factor for z in the high detail geometry | 1/4 | 2 |
| Low detail geometry | Never. Flag 2000 is also set. | Almost always |
| Colors | All `near_colors` of a part are the same | The colors of a part can be different |
| Sides of the faces | Both sides are visible | See Face words |
| [Neighbors](#neighbors) of its faces | Never | Yes |
| [Vertex animation](42-ground-animation.md) | Never | Possible |
| In the list `water` of the [effects](21-level-data.md#effects) | Always, if the level has the section | Never |

One part of S3 is an exception: part 63 of entry 46, counted from 0. Its radius is 0x1BC9, which needs 13 bits. Bit 12 is therefore not a flag there, but the game reads it as flag 1000
and uses the radius 0xBC9. This has no effect on the drawing of its faces, because the part has only low faces.

Translucent faces are also in parts without flag 1000: waterfalls and other steep surfaces, surfaces with a vertex animation, and a few pools.
All these pools have ground below the water. But many parts with flag 1000 also have ground below the water, so this is not a rule.

### Options

S2 and S3.

| Bits | Contents |
|---|---|
| 0, 1 | `step`: the low faces start `0x200 × step` ground units nearer to the camera, see Distances. It is 0 in parts without flag 8000. |
| 2 to 6 | 0 |
| 7 | 1 if the part does not change with the color of the light in the level, else 0 |

### Face words

An empty cell means that the game does not have this information. If the contents are a condition, the bit is 1 if the condition is true, else 0.

| Contents | S1 | S2 and S3 |
|---|---|---|
| Index of the [texture](40-textures.md) | `word_08`, bits 0 to 6 | `word_0C`, bits 0 to 6 |
| The face is translucent | `word_08`, bit 7 | In the [texture](40-textures.md#reference-8-bytes) |
| The face has no texture | `word_08`, bits 0 to 7 are all 1. Such a face is opaque. | |
| Rotation of the texture of a triangle, see Texture corners | `word_08`, bits 8, 9 | `word_0C`, bits 12, 13 |
| `sort`: moves the face back in the drawing order, see Drawing order | `word_0C`, bits 3 to 5 | `word_0C`, bits 7 to 9 |
| The visible side is the other side | `word_0C`, bit 1 | `word_0C`, bit 10 |
| Both sides of the face are visible | `word_0C`, bit 2 | `word_0C`, bit 11 |
| The color changes 0x800 ground units later, see Colors of the high faces | `word_0C`, bit 0 | |
| The game never divides the face into 16 parts | `word_0C`, bit 6 | |
| The game never divides the face | `word_0C`, bit 7 | |

### Neighbors

Edge `i` is between corner `i` and the next corner. The neighbor is the face at the other side of the edge. If the value is 0, the edge has no neighbor.

In S1, a neighbor is a signed 12-bit number: the number of the neighbor minus the number of this face.

| Edge | Quad | Triangle |
|---|---|---|
| 0 | `word_08`, bits 20 to 31 | `word_08`, bits 20 to 31 |
| 1 | `word_08`, bits 8 to 19 | `word_0C`, bits 8 to 19 |
| 2 | `word_0C`, bits 20 to 31 | `word_0C`, bits 20 to 31 |
| 3 | `word_0C`, bits 8 to 19 | |

In S2 and S3, a neighbor is an unsigned 13-bit number: the number of the face.

| Edge | Quad | Triangle |
|---|---|---|
| 0 | `word_08`, bits 19 to 31 | `word_08`, bits 19 to 31 |
| 1 | `word_08`, bits 6 to 18 | `word_08`, bits 6 to 18 |
| 2 | Low 6 bits: `word_08`, bits 0 to 5. High 7 bits: `word_0C`, bits 12 to 18 | Low 6 bits: `word_08`, bits 0 to 5. High 7 bits: bits 1 to 7 of the byte at 0x04 |
| 3 | `word_0C`, bits 19 to 31 | |

The byte at 0x04 is the color of corner 3, which a triangle does not have. In S1, it is the same as the color of corner 2.
Bits that are not in these tables or in Face words are 0.

### Texture corners

The table gives u, v in texels. The corner 0, 0 is the first corner of the [texture reference](40-textures.md#reference-8-bytes).

| Face | Rotation | Corner 0 | Corner 1 | Corner 2 | Corner 3 |
|---|---|---|---|---|---|
| Quad | | 0, 0 | 31, 0 | 31, 31 | 0, 31 |
| Triangle | 0 | 0, 0 | 31, 0 | 0, 31 | |
| Triangle | 1 | 31, 0 | 31, 31 | 0, 0 | |
| Triangle | 2 | 31, 31 | 0, 31 | 31, 0 | |
| Triangle | 3 | 0, 31 | 0, 0 | 31, 31 | |

## Rules

### Distances

`d` is the depth of the center of a part and `r` is its radius. The average depth of a triangle counts corner 2 two times.

| The game draws | S1 | S2 and S3 |
|---|---|---|
| Low detail geometry of a part | If `d + r > 0x700` | If `d + r > 0x760` |
| The same, if the part has flag 8000 | Always | If `d + r > 0x160` |
| High detail geometry of a part | If `d − r < 0x800` | If `d − r < 0x7C0` |
| The same, if the part has flag 1000 | | If `d − r < 0x600` |

The game then tests each face:

| The game draws | S1 | S2 and S3 |
|---|---|---|
| A low face | If its average depth is 0x700 or more. Also if the average is more than 0x600 and one corner has 0x700 or more | If one corner has a depth of `0x760 − 0x200 × step` or more |
| A high face | If its average depth is less than 0x800 | If its average depth is less than 0x7C0. Also if the average is less than 0x880 and one corner has less than 0x7C0 |
| A high face in a part with flag 1000 | | If its average depth is less than 0x600 |

- In S1, the game adds 64 ground units to the depth for each step of bits 0 to 4 of a low face. The value 31 is sufficient to draw the face at all depths.
- The game divides a high face into 4 parts if its average depth is less than 0x200. It divides the face into 16 parts if one corner also has a depth of less than 0x50.

### Colors of the high faces

| | S1 | S1, face with bit 0 of `word_0C` | S2 and S3 |
|---|---|---|---|
| Only `near_colors` up to a depth of | 0x400 | 0xC00 | 0x3C0 |
| Only `far_colors` from a depth of | 0x800 | 0x1000 | 0x7C0 |

- Between the two depths, the game mixes the two colors in a linear way. It does this for each corner.
- A divided face uses only `near_colors`.
- In a part with flag 1000, a face that is not divided has the first color of `near_colors`. The color goes to black between the depths 0x400 and 0x600.
  Such a face is always translucent.

### Haze of S1

In levels 40 (Beast Makers) and 42 (Misty Bog), far things take the background color of the [sky](43-sky.md) of the level:

- **Ground:** The parts have no low faces, and the game does not draw low detail geometry. All `far_colors` are the background color, with a
  difference of 1 or less in each of red, green and blue. The ground thus has the color of the background where it ends, at a depth of 0x800.
- **Animated models:** See [Drawing of models](54-drawing.md#distance).
- **Portals:** See [Portals](44-portals.md#s1).

The game selects these levels by their number. No field in the files turns the haze on.

### Drawing order

The game draws far faces first. It sorts the faces by their average depth plus a number:

| Face | Added to the depth, in ground units |
|---|---|
| High face | `32 × sort` |
| Low face of S1 | `64 × sort` |
| Low face of S2 and S3, quad | `64 × sort` |
| Low face of S2 and S3, triangle | `8 × sort` |

### Other rules

- The high faces of a ground have numbers from 1 without a gap. The number of a face is `first_face` + its index in the part.
- The game uses the neighbors to close the gaps next to a divided face. If the neighbor is not divided, the game draws extra triangles at the edge.
- In a part with a [vertex animation](42-ground-animation.md), some neighbors have the same edge only in a later frame of the animation, not in the file.
- S2 and S3: a face in a part with flag 1000 has no neighbors. A face of another part can have such a face as a neighbor.
- S2 and S3: the edges of a few neighbors have a difference of 1 or 2 ground units.
- A sublevel of S3 has its own face numbers. It uses the textures of the level.
- All vertices are inside the bounding sphere, with an error of up to 3 ground units. The only exception is the part in entry 46 of S3, see Water parts.

## Example

Entry 11 of S1, the part at 0x26E80 of the level data. Offsets are from the start of the part.

```
00  F7 16 3D 06 A5 02 A6 01     center (1597, 5879, 422), radius 677, flags 0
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
104 18 00 00 00                 sort 3, no neighbors at edges 2 and 3
```
