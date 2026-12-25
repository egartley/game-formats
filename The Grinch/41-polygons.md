# Polygons

[World models](42-world-model.md) and [object models](43-object-model.md) use the same flags, colors and texture entries.

## Values

### Polygon flags

The low byte is the GPU command for the polygon.

| Flag | Meaning | World polygons | Object polygons |
|---|---|---|---|
| 0002 | Semi-transparent | 374 | 4662 |
| 0004 | Has a texture | 62660 | 47342 |
| 0008 | Quad. If not set: triangle. | 55650 | 66097 |
| 0010 | One color for each vertex. If not set: one color. | 78616 | 107081 |
| 0020 | Polygon | 78616 | 107081 |
| 0100 | Unknown | 11972 | 0 |
| 0400 | The game can divide the polygon near the camera | 49886 | 0 |
| 0800 | As 0400, and again when it is nearer than 0x800 | 52705 | 0 |
| 1000 | Visible from both sides | 5425 | 18668 |
| 2000 | World: always visible, see [World model](42-world-model.md#visibility). Object quad: also test the second triangle for visibility. | 425 | 30927 |
| 8000 | Unknown | 0 | 19489 |

The world count is for near polygons. The files have 78616 near polygons and 107081 object polygons.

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
- A polygon is visible if its first three vertices are clockwise on the screen, or if it has flag 1000.
- With a texture, the color is `texel × color / 128`. The color 0x80 makes no change.
- Without a texture, the polygon has its vertex colors.

## Unknown

See [Appendix D](D-unknown.md#graphics).
