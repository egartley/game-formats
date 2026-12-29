# Object model

An object model is the shape of a character or an item. The nodes of a [skeleton](22-resources.md#kinds) move its vertex groups.
An empty model has 8 bytes.

| Subpage | Subject |
|---|---|
| [Polygons](41-polygons.md) | Flags, colors, texture entries |
| [Textures](40-textures.md) | Images |
| [Sprites](44-sprites.md) | Flat images |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | private | 1 if the vertex slots are private. 0 if models share the slots. |
| 0x01 | u8 | zero | 0 in the file. The game uses it. |
| 0x02 | u16 | group_count | Number of vertex groups. An empty model has 0. |
| 0x04 | u32 | polygons | Offset of the polygon block |
| 0x08 | Group[group_count] | groups | |

### Group (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | vertices | Offset of the vertices, from 0x08 of the model |
| 0x04 | u32 | count | Number of vertices |

### Vertex (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16[3] | position | x, y, z in the space of the skeleton node |
| 0x06 | u16 | slot | Bits 0 to 14: slot number. Bit 15: joint. |

### Polygon block

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | wide_triangles | Number of triangles with 16-bit slots |
| 0x02 | u16 | wide_quads | Number of quads with 16-bit slots |
| 0x04 | u8 | triangles | Number of triangles with 8-bit slots |
| 0x05 | u8 | quads | Number of quads with 8-bit slots |
| 0x06 | u16 | quads_offset | Offsets are from the start of the block |
| 0x08 | u16 | wide_triangles_offset | |
| 0x0A | u16 | wide_quads_offset | |
| 0x0C | Polygon[] | | Triangles with 8-bit slots, then the other lists |

### Polygon

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | flags | See [Polygon flags](41-polygons.md#polygon-flags) |
| 0x02 | u16 | size | Size of this polygon in bytes |
| 0x04 | u8[4] or u16[4] | slots | Triangle: the game does not read the last one |
| | [Color](41-polygons.md#color-4-bytes)[] | colors | 1, 3 or 4 colors |
| | [Texture entry](41-polygons.md#texture-entry-12-bytes) | texture | Only with flag 0004 |

## Rules

- Each skeleton node moves one vertex group.
- The game puts each transformed vertex in its slot. Polygons use slot numbers, not vertex numbers.
- Joint: if a vertex has bit 15, the slot already has a point from an earlier vertex. The game puts the average of the two points in the
  slot. It uses the positions on the screen and the depths.
- A model with shared slots can use vertices of a different model.

## Example

First object model of `WVDT01`, member 4. Offsets are from the start of the model at 0x2A0B8.

```
000  01                         private slots
002  01 00                      1 vertex group
004  10 00 00 00                polygon block at 0x10
008  CC 01 00 00  11 00 00 00   group 0: vertices at 0x1D4, 17 vertices
010  00 00  00 00               no polygons with 16-bit slots
014  0A  0A                     10 triangles, 10 quads
016  D4 00  C4 01  C4 01        offsets of the other lists
01C  30 00  14 00               first triangle: 3 colors, no texture, 20 bytes
020  05 0D 0C 00                slots 5, 13, 12
024  49 58 10 00                color 0
```

## Unknown

See [Appendix D](D-unknown.md#graphics).
