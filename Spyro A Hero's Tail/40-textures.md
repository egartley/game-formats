# Textures

A texture has one or more images with the same size, pixel format and palette. It is the data of a texture record in an [EDB](12-edb.md).

- **Location:** the field `offset` of the [texture record](13-edb-records.md#texture-28-bytes).
- **Colors:** R, G, B and alpha. An alpha of 0x80 is 1.0.

| Subpage | Subject |
|---|---|
| [Pixel order](41-pixel-order.md) | Order of the pixels in images with 4 and 8 bits per pixel |

## Layout

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | width | Width in pixels, a power of 2 |
| 0x02 | u16 | height | Height in pixels, a power of 2 |
| 0x04 | u16 | depth | 1. The game multiplies `height` by this value. |
| 0x06 | u16 | flags | Same as `flags` in the record |
| 0x08 | s16 | scroll_u | Movement of the texture in the direction u. See Animation. |
| 0x0A | s16 | scroll_v | Movement of the texture in the direction v |
| 0x0C | u8 | frame_count | Number of frames of the animation, 1 if there is no animation |
| 0x0D | u8 | image_count | Number of images |
| 0x0E | u8 | frame_rate | Frames per second. It has no effect if `frame_count` is 1. |
| 0x0F | u8 | zero | 0 |
| 0x10 | u8 | unknown_10 | 0. Probably the length of the list at `unknown_1E` (guess). |
| 0x11 | u8 | unknown_11 | 0. Probably the length of the list at `unknown_22` (guess). |
| 0x12 | u8 | mip_count | Number of sizes of each image, including the full size |
| 0x13 | u8 | format | See Formats |
| 0x14 | f32 | mip_bias | Added to the detail level. See Mipmaps. |
| 0x18 | u8[4] | color | Color that represents the texture, usually the average of its pixels (guess). In this field, an alpha of 0xFF is 1.0. |
| 0x1C | s16 | frames | [Relative offset](01-conventions.md#offsets) of a u8 for each frame: the index of its image. 0 if `frame_count` is 1. |
| 0x1E | s16 | unknown_1E | Relative offset of the packets |
| 0x20 | s16 | zero | 0 |
| 0x22 | s16 | unknown_22 | Relative offset of the packets |
| 0x24 | s16 | packets | Relative offset of the packets. See Packets. |
| 0x26 | u8 | reordered | Bit `m` is 1 if mipmap `m` has the special [pixel order](41-pixel-order.md) |
| 0x27 | u8 | zero | 0 |
| 0x28 | s32 | palette | Relative offset of the palette, or 0 if there is none |
| 0x2C | s32[image_count] | images | Relative offset of each image. Each value counts from its own position. |
| | u8[] | | Frames, `frame_count` bytes. Only if `frame_count` is larger than 1. |
| | u8[] | zero | 0, up to a multiple of 16 bytes from the start of the texture |
| | u8[] | packets | 0 |
| | Image[image_count] | | |
| | u32[] | palette | 16 or 256 colors, 4 bytes for each color |

### Packets

The game writes the commands for the graphics chip in this part. It is 0 in all files.
Its size is `0x80 × n + 0x10` bytes, where `n` is `mip_count`, plus 1 if there is a palette.

### Image

An image has `mip_count` mipmaps, directly after each other. Mipmap 0 is the full size.

| Value | Formula |
|---|---|
| Width of mipmap `m` | `width >> m` |
| Height of mipmap `m` | `(height × depth) >> m` |
| Size in bytes | `width of m × height of m × bits per pixel / 8`, rounded up to a multiple of 16 |

## Values

### Formats

| Format | Bits per pixel | Description |
|---|---|---|
| 0, 1 | 4 | Index in a palette of 16 colors. The lower 4 bits are the first pixel. No file uses format 0. |
| 2, 3 | 8 | Index in a palette of 256 colors. No file uses format 2. |
| 4 | 16 | 5 bits for R, 5 for G, 5 for B and 1 for alpha, from the lowest bit. Only in `realm1b.edb`. |
| 5 | 32 | R, G, B, alpha |

### Render flags

These flags are in `render_flags` of the [texture record](13-edb-records.md#texture-28-bytes).
Only the known flags are in this table. The others are in [Appendix D](D-unknown.md#textures).

| Flag | Description |
|---|---|
| 8000 | The texture also writes its alpha to the frame buffer. Without this flag, it writes only the color. |
| 10000 | Environment map: the game adds the normal of each vertex, rotated to the view of the camera, to the texture coordinates. It looks like a reflection. |
| 40000 | With flag 10000: the normal does not change u. No file uses this flag. |
| 80000 | With flag 10000: the normal does not change v |
| 100000 | The texture does not repeat in the direction u |
| 200000 | The texture does not repeat in the direction v |
| 1000000 | The animation can stop at the first frame. No file uses this flag. |
| 2000000 | The animation can stop at the last frame. No file uses this flag. |
| 4000000 | Linear filter. It is set in all records. |
| 8000000 | Linear filter between mipmaps |
| 20000000 | The pixels are either visible or transparent (guess) |
| 40000000 | The texture has pixels that are partly transparent (guess) |

## Rules

### Palette

- In a palette of 16 colors, color `i` is at position `i`.
- In a palette of 256 colors, the bits 3 and 4 of the index are exchanged. Color `i` is at position
  `(i & 0xE7) | ((i & 8) << 1) | ((i & 16) >> 1)`.

### Animation

- The image of frame `f` is `images[frames[f]]`. After the last frame, the animation starts again. All images use the same palette.
- In each tick of 1/60 second, the game adds `scroll_u / 30000` and `scroll_v / 30000` to the texture coordinates.
  The unit is the size of the texture. Thus the speed is `scroll / 500` textures per second.
- A texture is in the list `animated_textures` of the EDB if it has more than one frame, or if it moves.

### Mipmaps

- Each mipmap is a smaller version of the one before it.
- The game gives this constant to the graphics chip (field K of the register TEX1, in units of 1/16 level):
  `−16 / 1.5 × log2(4096 / ((width + height) / 2)) + 16 × mip_bias`.

## Example

`realm4c.edb`, texture 8. Offsets are from the start of the texture at 0x3A7D90.

```
00  10 00 10 00        width, height    16 × 16
04  01 00              depth            1
06  00 00              flags            0
08  00 00 00 00        scroll_u, scroll_v   0
0C  04 04 0F 00        frame_count 4, image_count 4, frame_rate 15
10  00 00 01 01        mip_count 1, format 1
14  00 00 00 00        mip_bias         0.0
18  00 00 00 FF        color            black
1C  20 00              frames           0x1C + 0x20 = 0x3C
1E  22 00 00 00 1E 00  unknown_1E, zero, unknown_22
24  1C 00              packets          0x24 + 0x1C = 0x40
26  01 00              reordered        mipmap 0
28  28 03 00 00        palette          0x28 + 0x328 = 0x350
2C  24 01 00 00        images[0]        0x2C + 0x124 = 0x150
30  A0 01 00 00        images[1]        0x30 + 0x1A0 = 0x1D0
34  1C 02 00 00        images[2]        0x34 + 0x21C = 0x250
38  98 02 00 00        images[3]        0x38 + 0x298 = 0x2D0
3C  00 01 02 03        frames           images 0, 1, 2, 3
```

Each image has 16 × 16 × 4 / 8 = 0x80 bytes. The palette ends at 0x350 + 0x40 = 0x390.

## Unknown

See [Appendix D](D-unknown.md#textures).
