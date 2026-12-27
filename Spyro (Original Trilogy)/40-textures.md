# Textures

The textures of the ground are in the VRAM image of a [level](20-level.md). The first section of the [level data](21-level-data.md) has
references to them.

## Layout

### Section of Spyro 1

| Type | Name | Description |
|---|---|---|
| u32 | size | |
| u32 | count | Number of textures |
| Reference[count][2] | far | Index 0: for faces that fade with distance. Index 1: for nearer faces. |
| Reference[count][21] | near | Index 0: the whole texture. 1 to 4: the four quarters. 5 to 20: the 16 parts of a 4 × 4 grid. |

### Section of Spyro 2 and Spyro 3

| Type | Name | Description |
|---|---|---|
| u32 | size | |
| u32 | count | Number of textures |
| Texture[count] | | 48 bytes each |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Reference | far | For faces that fade with distance |
| 0x08 | Reference | near | For nearer faces |
| 0x10 | Reference[4] | quarters | The four quarters |

The parts are in rows: from the left to the right, then from the top to the bottom. The game uses them for a face that it divides
because it is near the camera.

### Reference (8 bytes)

This is the form that the graphics hardware uses for the first two corners of a polygon.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | u0 | First corner |
| 0x01 | u8 | v0 | |
| 0x02 | u16 | clut | Bits 0 to 5: x of the palette / 16. Bits 6 to 14: y of the palette |
| 0x04 | u8 | u1 | Spyro 1: the corner at the top right. Spyro 2 and 3: the corner at the bottom right. |
| 0x05 | u8 | v1 | |
| 0x06 | u16 | page | Bits 0 to 3: x / 64. Bit 4: y / 256. Bits 5, 6: blend mode. Bits 7, 8: 0 = 4 bits, 1 = 8 bits, 2 = 16 bits for each texel. Bit 15 (Spyro 2 and 3): translucent |

## Rules

- A reference is a square. `u1` − `u0` + 1 is its size: 32 texels, and in Spyro 1 also 16 for the parts of the 4 × 4 grid.
- A texel with the color 0x0000 is transparent.
- Color of a pixel = texel × vertex color / 128, with a maximum of 255.
- For a face that fades, the game adds a step to the y of the palette. The palettes below the first one are for larger distances.
