# Meshes

A mesh is an [entity](42-entities.md) of class 601. It has triangle strips, vertices and, in many cases, a collision mesh.

## Layout

### Mesh (116 + 4 × n bytes)

`n` is the number of bits that are set in `block_types`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Entity | | See [Entity](42-entities.md#entity-84-bytes) |
| 0x54 | s32 | textures | Relative offset of a u16 with the number of textures, then a u16 for each index of a texture record. 0 if the mesh is empty. |
| 0x58 | s32 | strips | Relative offset of the first strip |
| 0x5C | s32 | vertices | Relative offset of the vertices. They start where the last strip ends. |
| 0x60 | s32 | collision | Relative offset of the collision mesh, or 0 if there is none |
| 0x64 | u32 | runtime | 0. The game stores the address of the normals of the collision mesh here. |
| 0x68 | u16 | strip_count | |
| 0x6A | u16 | vertex_count | |
| 0x6C | u16 | hidden_count | Number of entries in all strips with the bits 1000 and 4000 |
| 0x6E | u16 | texture_changes | Number of strips with a different texture than the strip before. The first strip counts too. |
| 0x70 | u16 | state_changes | Number of strips with different flags than the strip before. The first strip counts too. |
| 0x72 | u16 | block_types | One bit for each type of extra block |
| 0x74 | Block[n] | | |

### Block (4 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | type | See Extra blocks |
| 0x01 | s24 | data | Offset of the data, relative to the position of `type` |

### Strip (48 + 16 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | Number of triangles, with the hidden ones |
| 0x02 | u16 | texture | Index of a texture record. With entity flag 1: index in `textures`. |
| 0x04 | u16 | flags | See Strip flags |
| 0x06 | u16 | blend | See Blend modes |
| 0x08 | u32[2] | zero | 0 |
| 0x10 | StripEntry[count + 2] | | |

### StripEntry (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[2] | uv | Texture coordinates. 1.0 is the size of the texture, and v = 0 is its first row. |
| 0x08 | u16 | index | Bits 0 to 11: index of a vertex. Bits 12 to 15: see Entry bits. |
| 0x0A | u16 | unused | Not used. 0, except in `hogwarts.edb`. |
| 0x0C | u8[4] | color | R, G, B, alpha. For R, G and B, 0x80 is the unchanged color of the texture. 0x7F is the highest alpha. |

### Vertex (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | position | |
| 0x0C | u8[3] | normal | z, y, x, in this order. `(value − 128) / 127` |
| 0x0F | u8 | zero | 0 |

### Collision mesh

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | unknown_00 | Same as `group_count`, except in two files |
| 0x02 | u16 | group_count | |
| 0x04 | u32 | triangle_count | Number of triangles in all groups |
| 0x08 | Group[group_count] | | |

### Group (4 + 8 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | texture | Index of the texture record of the triangles. It also gives the [surface flags](60-collision.md#surface-flags-of-a-texture). |
| 0x02 | u16 | count | Number of triangles |
| 0x04 | CollisionTriangle[count] | | |

### CollisionTriangle (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | indexes | Three indexes of vertices: bits 0 to 9, 10 to 19 and 20 to 29 |
| 0x04 | u16 | flags | Flags of the surface. See [Triangle flags](60-collision.md#triangle-flags). |
| 0x06 | u16 | entry | Position of the same triangle in the strips. See Collision. |

### Color sets, block 5

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | count | Number of sets |
| 0x04 | s32[count] | sets | Relative offset of each set |

A set has a color of 4 bytes for each strip entry, in the order of the strips. The first set is the same as the colors in the strips.

### Blend shapes, block 4

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | format | 0 in all files: each vertex has 16 bytes. The code also has the formats 1 and 2, with 4 and 8 bytes. |
| 0x01 | u8 | zero | 0 |
| 0x02 | u16 | count | Number of shapes |
| 0x04 | s32[count] | shapes | Relative offset of each shape: `Vertex[vertex_count]`. The first one is `vertices`. |

### Vertex sets, block 2

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | zero | 0 |
| 0x04 | s32[] | sets | Relative offset of each set: `Vertex[vertex_count]`. The number of sets is in the [skin](50-skins.md#skinsets-16-bytes). The list is filled with zeros. |

The sets have the differences from `vertices`. See [Skins](50-skins.md#types-of-vertex-sets).

### Cloth, block 3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | point_count | |
| 0x02 | u16 | copy_count | |
| 0x04 | u16 | link_count | 0 in all files |
| 0x06 | u16 | zero | 0 |
| 0x08 | s32 | copies | Relative offset of `copy_count` pairs of u16: a vertex, and another vertex that gets the same position |
| 0x0C | s32 | links | Relative offset of `link_count` structures of 20 bytes |
| 0x10 | s32[point_count] | points | Relative offset of each ClothPoint |

### ClothPoint (10 + 2 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | count | Number of neighbors |
| 0x02 | u16 | vertex | Index of the vertex |
| 0x04 | u16[2] | unknown_04 | |
| 0x08 | u16 | flags | 8000 if the point does not move (guess) |
| 0x0A | u16[count] | neighbors | Vertices that are connected to this one. Zeros fill the space to a multiple of 4 bytes. |

## Values

### Entry bits

| Flag | Description |
|---|---|
| 1000 | The triangle that ends with this entry is not in the collision mesh |
| 2000 | The triangle that ends with this entry has the opposite order of corners. See Strips. |
| 4000 | The triangle that ends with this entry is hidden. The game does not draw it. |
| 8000 | The entry before this one has bit 4000 |

### Strip flags

| Flag | Description |
|---|---|
| 1 | Additional layer. The strip has the same vertices as the strip before it, with other texture coordinates, colors and texture. |
| 2 | The game adds the lights of the scene. It multiplies the result with the color of the entry. |
| 4 | Transparent, for the blend modes 1 and 2 |
| 8 | Transparent, with all values of alpha. Without this flag and in blend mode 0, pixels with an alpha lower than 0x20 are not visible, and the others are opaque. |
| 10 | The game does not draw the strip. No file uses this flag. |
| 40 | Both sides are visible. It has priority over flag 80. |
| 80 | Only the front side is visible |
| 100 | The triangles are not in the collision mesh |
| 200 | Dynamic lights do not change the strip |
| 400 | The strip does not show the projected texture of entity flag 4000 |
| 800 | Unknown. The code that prepares the strips does not test it. |

### Blend modes

| Mode | Result |
|---|---|
| 0 | `source × alpha + old × (1 − alpha)` |
| 1 | `old + source × alpha` |
| 2 | `old − source × alpha` |

### Extra blocks

| Type | Contents |
|---|---|
| 2 | Vertex sets: changes of the shape, controlled by an animation |
| 3 | Cloth: points that the game moves with physics (guess) |
| 4 | Blend shapes: the game shows a mixture of two of them |
| 5 | Color sets: the game shows a mixture of two of them |

## Rules

### Strips

- Triangle `i` of a strip has the entries `i`, `i + 1` and `i + 2`. Its bits are in the entry `i + 2`.
- Without bit 2000, the corners are in the order `i`, `i + 1`, `i + 2`. With it, the order is `i + 1`, `i`, `i + 2`.
  Then `(b − a) × (c − a)` points to the front side.
- Do not calculate the order from the position in the strip: the bits do not always alternate.
- The first two entries have no bits.
- A strip flagged as a layer uses the bits of the strip before it.

### Color

The visible color is `texture × color / 128`, limited to 255.

### Collision

- `entry` counts units of 16 bytes from the start of the first strip, with the headers of the strips. It is the position of entry `i` of the triangle.
- The order of the corners is the same as in the strips, but it can start with another corner.
- The collision mesh has the triangles of all strips that are not layers, without the triangles that have the bits 1000 or 4000.

### Meshes that are only for collision

- The entity of an [attachment](42-entities.md#attachments) of type 0, 1 or 2 can have `strip_count` 0. The game does not draw it.
- From `strips` to `vertices`, it has strip entries without strip headers. The color is 0x80, 0x80, 0x80, 0x7F, and there is no mark where a new strip starts.
- `entry` in its collision mesh counts the entries from `strips`.

## Example

`archer_s.edb`, entity 1: a square. Offsets are from the start of the file.

```
24F54  BC 00 00 00            textures          0x24F54 + 0xBC = 0x25010
24F58  28 00 00 00            strips            0x24F80
24F5C  74 00 00 00            vertices          0x24FD0
24F60  00 00 00 00            collision         none
24F68  01 00 04 00            strip_count 1, vertex_count 4
24F6C  00 00 01 00 01 00      hidden_count 0, texture_changes 1, state_changes 1
24F72  00 00                  block_types       none
      ...
24F80  02 00 01 00 04 00 01 00    count 2, texture 1, flags 4, blend 1
24F90  00 00 00 00 00 00 80 3F 00 00 00 00 80 80 80 7F    u 0, v 1, vertex 0
24FA0  00 00 00 00 00 00 00 00 01 00 00 00 80 80 80 7F    u 0, v 0, vertex 1
24FB0  00 00 80 3F 00 00 80 3F 02 00 00 00 80 80 80 7F    u 1, v 1, vertex 2: triangle 0, 1, 2
24FC0  00 00 80 3F 00 00 00 00 03 20 00 00 80 80 80 7F    u 1, v 0, vertex 3: triangle 2, 1, 3
24FD0  00 00 C0 BE 00 00 C0 BE 00 00 00 00 01 80 80 00    position −0.375, −0.375, 0; normal 0, 0, −1
      ...
25010  01 00 01 00            one texture: 1
```

## Unknown

See [Appendix D](D-unknown.md#entities).
