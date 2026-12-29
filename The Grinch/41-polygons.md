# Polygons

[World models](42-world-model.md) and [object models](43-object-model.md) use the same flags, colors and texture entries.

## Values

### Polygon flags

The low byte is the GPU command for the polygon.

| Flag | Description |
|---|---|
| 0002 | Semi-transparent |
| 0004 | Has a texture |
| 0008 | Quad. If not set: triangle. |
| 0010 | One color for each vertex. If not set: one color. Set in all polygons. |
| 0020 | Polygon. Set in all polygons. |
| 0100 | The game does not read it. Only in world polygons. |
| 0200 | World quad: the game stops at this polygon and does not draw the rest of the list. No file uses it. |
| 0400 | The game can [divide](42-world-model.md#division) the polygon near the camera. Only in world polygons. |
| 0800 | As 0400, and a second time at a distance of 0x800 or less. Only in world polygons. |
| 1000 | Visible from both sides |
| 2000 | World: always visible, see [World model](42-world-model.md#visibility). Object quad: also test the second triangle, see Rules. |
| 8000 | The game does not read it. Only in object polygons. |

### Color (4 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[3] | color | Red, green, blue |
| 0x03 | s8 | depth_bias | In the first color only. Moves the polygon in the drawing order. |

### Texture entry (12 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[2] | uv_0 | u, v of vertex 0 |
| 0x02 | u16 | clut | Bits 0 to 5: x / 16 of the color table. Bits 6 to 14: y. |
| 0x04 | u8[2] | uv_1 | |
| 0x06 | u16 | tpage | See the next table |
| 0x08 | u8[2] | uv_2 | |
| 0x0A | u8[2] | uv_3 | Quad only |

| Bits of tpage | Meaning |
|---|---|
| 0 to 3 | x / 64 of the texture page |
| 4 | y / 256 of the texture page |
| 5 to 6 | Blend mode |
| 7 to 8 | Color depth: 0 = 4 bits, 1 = 8 bits, 2 = 16 bits |

## Rules

- The vertex order of a quad is 0, 1, 3, 2 around the edge.
- A polygon with flag 1000 is visible from both sides.
- Other polygons are visible if their first three vertices are clockwise on the screen. A world quad is also visible if its second
  triangle (vertices 1, 3, 2) is clockwise. For an object quad, this is true only with flag 2000.
- With a texture, the color is `texel × color / 128`. The color 0x80 makes no change.
- Without a texture, the polygon has its vertex colors.

## Unknown

See [Appendix D](D-unknown.md#graphics).
