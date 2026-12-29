# World model

A world model is the visible geometry of one [world section](21-scene.md#world-section-group-20). [Skies](46-sky.md) use the same format.

| Subpage | Subject |
|---|---|
| [Polygons](41-polygons.md) | Flags, colors, texture entries |
| [Textures](40-textures.md) | Images, fog rows |
| [Sky](46-sky.md) | Skies |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | corner | Minimum x, maximum y, minimum z of the bounding box |
| 0x06 | u16[3] | extent | Size of the bounding box in x, y, z |
| 0x0C | u16 | xy | Offset of the vertex x, y table |
| 0x0E | u16 | z | Offset of the vertex z table, from `xy` |
| 0x10 | u32 | textures | Offset of the texture entries, from `xy` |
| 0x14 | u32 | lists | Offset of the polygon lists, from `xy` |
| 0x18 | u32 | polygons | Offset of the polygons, from `xy` |
| 0x1C | u32 | portals | Offset of the [portals](#portals), from `xy`. All models have a list, but its count can be 0. |
| 0x20 | Node[] | nodes | Octree. The first node is the root. |

The number of vertices is `z / 4`.

### Vertex

A vertex is in two tables:

| Table | Type | Contents |
|---|---|---|
| xy | s16[2] | x, y |
| z | s16 | z |

### Node

An inner node has 28 bytes. A leaf has 24 bytes.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | type | See the next table |
| 0x01 | u8 | zero | 0 |
| 0x02 | u16 | parent | Node index. The root has 0xFFFF. |
| 0x04 | s16[3] | center | Bounding sphere |
| 0x0A | s16 | radius | Bounding sphere |
| 0x0C | u16[8] | children | Inner node: node indexes. An empty place has 0. |
| 0x0C | u8[4] | counts | Leaf: number of near triangles, near quads, far triangles, far quads |
| 0x10 | u16[4] | starts | Leaf: start of each list |

| Type | Node |
|---|---|
| 0 | Inner node |
| 1 | Leaf |
| 3 | Leaf with polygons that are visible at all distances (flag 2000) |

### Polygon list

| List | Contents |
|---|---|
| Near | u16 `always_count`, then u16 polygon indexes |
| Far | u16 polygon indexes |

The first `always_count` polygons of a near list have polygon flag 2000.

| Index | Unit | Base |
|---|---|---|
| Node | word | 0x20 |
| List start | u16 | `lists` |
| Polygon | word | `polygons` |
| Vertex | byte | z table. Vertex number = value / 2. |
| Texture | byte | `textures` |

### Polygon

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | flags | See [Polygon flags](41-polygons.md#polygon-flags) |
| 0x02 | u8 | stamp | 0 in the file. The game uses it to draw a polygon only one time in a frame. |
| 0x03 | u8 | zero | 0 |
| 0x04 | u16[4] | vertices | Vertex indexes. Triangle: the last one is 0, and the game does not read it. |
| 0x0C | [Color](41-polygons.md#color-4-bytes)[] | colors | 1, 3 or 4 colors |
| | u16 | far_texture | Only with flag 0004. [Texture entry](41-polygons.md#texture-entry-12-bytes) of the image with half the size. |
| | u16 | near_texture | Only with flag 0004. Texture entry of the full image. |

### Portals

A portal is an opening to a different section. The list is `u32 count`, then `count` portals.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | unknown_00 | 0x0208 in all portals. The renderer does not read it. |
| 0x02 | u8 | zero | 0 |
| 0x03 | u8 | section | Number of the section on the other side |
| 0x04 | s16[2] | xy_0 | x, y of corner 0 |
| 0x08 | s16 | z_0 | |
| 0x0A | s16 | z_1 | |
| 0x0C | s16[2] | xy_1 | |
| 0x10 | s16[2] | xy_2 | |
| 0x14 | s16 | z_2 | |
| 0x16 | s16 | z_3 | |
| 0x18 | s16[2] | xy_3 | |
| 0x1C | s16[2] | xy_4 | Point in front of the center of the opening |
| 0x20 | s16 | z_4 | |
| 0x22 | u16 | zero | 0 |

## Rules

### Visibility

The distances are in the [draw settings](21-scene.md#drawsettings-14-bytes). The distance of a polygon is the depth of its farthest vertex.
If the projection distance of the camera is not 400 (zoom), the game multiplies `near_distance`, `draw_distance`, `near_texture_distance`
and `fog_distance` by `projection distance / 400`. No result is more than the stored `draw_distance`.

| Distance from the camera | Visible polygons |
|---|---|
| Less than `near_distance` | Near polygons |
| From `near_distance` − 0x400 to `draw_distance` | Far polygons |
| Less than `draw_distance` | Near polygons with flag 2000 |

From `near_texture_distance` on, the game uses the far texture.

### Division

The game divides a polygon into smaller polygons if all of these are true:

- It has flag 0400 or 0800, and not flag 2000.
- It is nearer than `subdivide_distance`.
- The game divided less than 96 polygons of this model in this frame.

### Fog

- The game adds the fog row to the y position of the color table. See [Fog rows](40-textures.md#fog-rows).
- The row increases from 0 at `fog_distance` to `fog_levels − 1` at the end distance.
- For near polygons, the end distance is `near_distance`. For far polygons, it is `draw_distance`.
- Polygons without a texture, and polygons with flag 2000, have no fog.

### Portals

The game projects the 5 points of a portal to a rectangle on the screen. It draws the other section only in this rectangle.
If two portals lead to the same section, only the first one counts.

### Drawing order

The depth of a world model is 128 more than its real depth, and far polygons get 128 more. The unit is that of the depth bias.

## Example

Section 1 of `WVDT01`, member 4. Offsets are from the start of the model at 0x77C.

```
Header
00000  88 E3  EE 02  C8 D9      corner       -7288, 750, -9784
00006  11 6A  75 16  4B 5D      extent       27153, 5749, 23883
0000C  B4 23                    xy           0x23B4
0000E  DC 26                    z            0x26DC, 2487 vertices
00010  4C 3A 00 00              textures     0x3A4C
00014  CC 8F 00 00              lists        0x8FCC
00018  2C E3 00 00              polygons     0xE32C
0001C  84 75 02 00              portals      0x27584

Root node
00020  00 00  FF FF             inner node, no parent
00024  82 18  F4 CD  8C 0F      center       6274, -12812, 3980
0002A  C2 5B                    radius       23490
0002C  07 00  81 02  76 05 ...  children     7, 0x281, 0x576, ...

First polygon
106E0  3C 0C                    flags        quad, 4 colors, texture, can be divided
106E4  00 00  02 00  04 00  06 00   vertices     0, 1, 2, 3
106EC  4D 2B 21 00              color 0
106FC  0C 00  00 00             far texture entry 1, near texture entry 0

First texture entry
05E00  15 87                    uv_0         21, 135
05E02  8D 74                    clut         208, 466
05E04  47 7F                    uv_1         71, 127
05E06  02 00                    tpage        x 128, y 0, 4 bits
```

## Unknown

See [Appendix D](D-unknown.md#graphics).
