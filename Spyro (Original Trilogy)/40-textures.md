# Textures

The textures of the ground are in the VRAM image of a [level](20-level.md). The first section of the [level data](21-level-data.md) has
references to them.

## Layout

### Section of S1

| Type | Name | Description |
|---|---|---|
| u32 | size | Size of the section |
| u32 | count | Number of textures |
| Reference[count][2] | far | Two references for each texture, see below |
| Reference[count][21] | near | 21 references for each texture, see below |

| List | Index | Use |
|---|---|---|
| far | 0 | The whole texture, for faces that fade with distance |
| far | 1 | The whole texture, for nearer faces |
| near | 0 | The whole texture |
| near | 1 to 4 | The four quarters |
| near | 5 to 20 | The 16 parts of a 4 × 4 grid |

### Section of S2 and S3

| Type | Name | Description |
|---|---|---|
| u32 | size | Size of the section |
| u32 | count | Number of textures |
| Texture[count] | textures | 48 bytes each, see below |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Reference | far | The whole texture, for faces that fade with distance |
| 0x08 | Reference | near | The whole texture, for nearer faces |
| 0x10 | Reference[4] | quarters | The four quarters |

The parts are in rows: from the left to the right, then from the top to the bottom. The game uses them for a face that it divides
because it is near the camera.

### Reference (8 bytes)

This is the form that the graphics hardware uses for the first two corners of a polygon.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | u0 | u of the corner at the top left, in texels from the start of the page |
| 0x01 | u8 | v0 | v of the same corner |
| 0x02 | u16 | clut | Position of the palette in the VRAM. Bits 0 to 5 are `x / 16`, bits 6 to 14 are y |
| 0x04 | u8 | u1 | u of a second corner. In S1 it is the corner at the top right, in S2 and S3 the corner at the bottom right |
| 0x05 | u8 | v1 | v of the second corner |
| 0x06 | u16 | page | See Bits of `page` |

### Bits of `page`

| Bits | Description |
|---|---|
| 0 to 3 | x of the page in the VRAM, divided by 64 |
| 4 | y of the page in the VRAM, divided by 256 |
| 5, 6 | Blend mode of the graphics hardware |
| 7, 8 | Bits for each texel. The value 0 is 4 bits, 1 is 8 bits and 2 is 16 bits |
| 12 to 14 | How the part is stored, see Turned parts |
| 15 | S1: 1 if the square has 32 texels, 0 if it has 16. S2 and S3: 1 if the texture is translucent, else 0, the same in all six references of the texture |

The graphics hardware does not use bits 12 to 15.

### Turned parts

The quarters and the parts of the 4 × 4 grid can be stored turned or mirrored.
The game puts the corners of the stored part in this order:

| Bits 12 to 14 | Top left | Top right | Bottom left | Bottom right | Difference from the stored part |
|---|---|---|---|---|---|
| 0 | Top left | Top right | Bottom left | Bottom right | None |
| 1 | Top right | Bottom right | Top left | Bottom left | A quarter turn to the left |
| 2 | Bottom right | Bottom left | Top right | Top left | A half turn |
| 3 | Bottom left | Top left | Bottom right | Top right | A quarter turn to the right |
| 4 | Top left | Bottom left | Top right | Bottom right | Mirrored at the diagonal from the top left |
| 5 | Top right | Top left | Bottom right | Bottom left | Left and right are exchanged |
| 6 | Bottom right | Top right | Bottom left | Top left | Mirrored at the diagonal from the top right |
| 7 | Bottom left | Bottom right | Top left | Top right | Top and bottom are exchanged |

The first four columns behind the bits are the places on the ground. The cells give the corner of the stored part. The bits are 0 in the references of a whole texture.

## Rules

- A reference is a square with an edge of `u1 − u0 + 1` texels. This is 32. In S1 it is 16 for most parts of the 4 × 4 grid.
- In S1, `v1` is always the same as `v0`. In S2 and S3, `v1` is `v0 + 31`.
- A texel with the color 0x0000 is transparent.
- The color of a pixel is `texel × vertex color / 128`, with a maximum of 255.
- For a face that fades, the game adds a step to the y of the palette. The palettes below the first one are for larger distances.
