# Texture node

A `c6Texture` node names one or more PXT files and gives the sampler, the UV transform and the animation of the
texture. See [Textures](44-textures.md) for the PXT data
and [Shaders](47-shaders.md) for the passes that use the texture.

## Layout

### c6Texture (c6Base + 63 bytes + PixelMaps)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | enum | Format | See [Format](#format) |
| 0x04 | u32 | BytesPerPixel | 4 in all files |
| 0x08 | s32 | Width | Width in pixels |
| 0x0C | s32 | Height | Height in pixels |
| 0x10 | vec2 | UVOffset | See [UV transform](#uv-transform) |
| 0x18 | vec2 | UVScale | See [UV transform](#uv-transform) |
| 0x20 | f32 | UVRotate | Angle in radians. See [UV transform](#uv-transform). |
| 0x24 | bool | UseOffsetScale | The game applies the UV transform |
| 0x25 | f32 | AnimationCycleRate | Animation cycles in each second. See [Flipbooks](#flipbooks). |
| 0x29 | s32 | AnimationFrame | 0 in all files |
| 0x2D | s32 | NumberAnimationPixelMaps | Number of PixelMaps. Usually 1. |
| 0x31 | bool | WrapU | See [Sampler](#sampler) |
| 0x32 | bool | WrapV | See [Sampler](#sampler) |
| 0x33 | enum | MinFilterMode | See [Sampler](#sampler) |
| 0x37 | enum | MagFilterMode | See [Sampler](#sampler) |
| 0x3B | bool | MipMapped | The texture has more than one level |
| 0x3C | bool | Refresh | The game uploads the pixels again at the next use of the texture. Then it sets the field to false. |
| 0x3D | bool | IsManaged | The node uses the loaded PXT file directly. If false, the node gets its own copy of the pixels. |
| 0x3E | bool | IsHighlight | See [Highlight textures](#highlight-textures) |
| 0x3F | PixelMap[NumberAnimationPixelMaps] | PixelMaps | The textures. More than one is a flipbook. |

Offsets are from the end of the `c6Base` fields.

### PixelMap (101 + name length bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | string | Name | PXT file name, for example `DF56E20C.PXT` |
| | u16 | Width | Equal to `Width` of the texture node |
| | u16 | Height | Equal to `Height` of the texture node |
| | u16 | NumQWords | Size of the PXT file / 16 |
| | u32 | TotalMainMem | Size of the PXT file in bytes |
| | u16 | TotalGsMem | VRAM size of the palette and all levels, in blocks of 256 bytes |
| | u32[7] | MipGifTagOffset | Offset in the PXT file of the setup GIF tag of each level. 0 after the last level. |
| | u64 | tex0 | GS TEX0 register. See [GS registers](#gs-registers). |
| | u64 | tex1 | GS TEX1 register |
| | u64 | miptbp1 | GS MIPTBP1 register |
| | u64 | miptbp2 | GS MIPTBP2 register |
| | u64 | clamp | GS CLAMP register |
| | u16[7] | MipGsOffset | VRAM address of each level from the start of the texture, in blocks of 256 bytes. 0 after the last level. |
| | u8 | NumMipLevels | Number of levels in the PXT file |
| | bool | HasPalette | True if the PXT file has a palette |
| | bool | OnVram | False in all files |

The game reads each `u64` register as four `u16` values, low first. The result is the same as one little-endian `u64`.

### PXH file (128 bytes)

The font and the pictures of the buttons have no texture node. Each of them has a PXH file with the same name as its PXT file, for
example `circle.pxh` and `circle.pxt`. A PXH file has the fields of a PixelMap without the name, at aligned offsets.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | Width | Width in pixels |
| 0x02 | u16 | Height | Height in pixels |
| 0x04 | u16 | NumQWords | Size of the PXT file / 16 |
| 0x06 | u8[2] | zero | 0 |
| 0x08 | u32 | TotalMainMem | Size of the PXT file in bytes |
| 0x0C | u16 | TotalGsMem | As in the PixelMap |
| 0x0E | u8[2] | zero | 0 |
| 0x10 | u32[7] | MipGifTagOffset | As in the PixelMap |
| 0x2C | u8[4] | zero | 0 |
| 0x30 | u64 | tex0 | GS TEX0 register |
| 0x38 | u64 | tex1 | GS TEX1 register |
| 0x40 | u64 | miptbp1 | GS MIPTBP1 register |
| 0x48 | u64 | miptbp2 | GS MIPTBP2 register |
| 0x50 | u64 | clamp | GS CLAMP register |
| 0x58 | u16[7] | MipGsOffset | As in the PixelMap |
| 0x66 | u8 | NumMipLevels | 1 in all files |
| 0x67 | bool | HasPalette | True in all files |
| 0x68 | u8[24] | zero | 0 |

## Values

### Format

| Value | Name |
|---|---|
| 18 | ARGB8888. All T8 and CT32 textures. |
| 22 | All T4 textures. The executable has no name for this value. |

The PXT file gives the exact format of the pixels.

### Sampler

| Field | Value | Sampler |
|---|---|---|
| `WrapU`, `WrapV` | true | Repeat |
| `WrapU`, `WrapV` | false | Clamp |
| `MagFilterMode` | 0 | Nearest |
| `MagFilterMode` | 1 | Linear |
| `MinFilterMode` | 0 | Nearest, level 0 only |
| `MinFilterMode` | 1 | Linear, level 0 only |
| `MinFilterMode` | 5 | LinearMipmapLinear: trilinear, all levels |

The files use only these combinations:

- `WrapU` false and `WrapV` false, `WrapU` true and `WrapV` true, or `WrapU` true and `WrapV` false.
- Min 1, Mag 1 and `MipMapped` false; Min 5, Mag 1 and `MipMapped` true; or Min 0, Mag 0 and `MipMapped` false.

The filter enumeration is 0 Nearest, 1 Linear, 2 NearestMipmapNearest, 3 LinearMipmapNearest, 4 NearestMipmapLinear,
5 LinearMipmapLinear. Only 0, 1 and 5 occur. `MipMapped` is true only with `MinFilterMode` 5. The `clamp` and `tex1`
registers agree with these fields.

### GS registers

Only the fields that a reader needs are in this table.

| Register | Bits | Contents |
|---|---|---|
| `tex0` | 14–19 | TBW: buffer width / 64 |
| `tex0` | 20–25 | PSM: 0x00 CT32, 0x13 T8, 0x14 T4 |
| `tex0` | 26–29 | TW: log2 of the width |
| `tex0` | 30–33 | TH: log2 of the height |
| `tex0` | 34 | TCC: 1 is use texture alpha |
| `tex0` | 35–36 | TFX: 0 is MODULATE |
| `tex0` | 51–54 | CPSM: palette format. 0 is CT32. |
| `tex0` | 55 | CSM: 0 is CSM1 |
| `clamp` | 0–1 | WMS: 0 is repeat, 1 is clamp |
| `clamp` | 2–3 | WMT: 0 is repeat, 1 is clamp |

All T4 and T8 textures have CPSM CT32 and CSM1. All textures have TCC 1 and TFX MODULATE. The VRAM addresses in `tex0`
are 0 in all files. When the game uploads the texture, it writes the addresses in `tex0`, `miptbp1` and `miptbp2`.

## Rules

### UV transform

- If `UseOffsetScale` is true, the game transforms the texture coordinates of each pass that uses the texture:
  `uv' = uv · Rot(UVRotate) · Scale(UVScale) + UVOffset`, with row vectors.
- `Rot(a)` is the matrix `[[cos a, sin a], [−sin a, cos a]]`. `Scale(s)` is the matrix `[[s.x, 0], [0, s.y]]`.
- If `UseOffsetScale` is false, the game does not change the texture coordinates.
- No texture has a rotation together with a scale that is not the same on the two axes.
- Animation curves can drive `UVOffsetU` and `UVOffsetV` to scroll a texture. See
  [Animation](50-animation.md#driven-attributes).

### Flipbooks

- A texture with more than one PixelMap is a flipbook. Flipbooks have 14, 15, 16 or 25 frames.
- The frame at time `t` is `trunc(n × AnimationCycleRate × (t − t0)) mod n`. `n` is `NumberAnimationPixelMaps`.
- `t0` is the `StartTime` of the node that the game loaded last, from any graph. The game keeps it in one global variable. Any
  constant gives the correct rate.

### Highlight textures

- Some textures have `IsHighlight` true. These also have `Refresh` true and `IsManaged` false. Their PixelMaps have
  `HasPalette` false.
- The game draws the pixels of these textures at run time and then sets `Refresh` to true. See
  [Highlight textures](47-shaders.md#highlight-textures) of the shaders.
- All other textures have `IsHighlight` false, `Refresh` false and `IsManaged` true.

## Example

The `c6Texture` node `SpotConeTexture` in `test_lights.mrb` (`LOGO.CNK`). [Scene graph](20-scene-graph.md#example)
shows the fields before `Format`. Offsets are from the start of the file.

```
02B  12 00 00 00                  Format                    18 (ARGB8888)
02F  04 00 00 00                  BytesPerPixel             4
033  40 00 00 00 40 00 00 00      Width, Height             64, 64
03B  00 00 00 00 00 00 00 00      UVOffset                  (0, 0)
043  00 00 80 3f 00 00 80 3f      UVScale                   (1, 1)
04B  00 00 00 00                  UVRotate                  0
04F  00                           UseOffsetScale            false
050  00 00 00 00                  AnimationCycleRate        0
054  00 00 00 00                  AnimationFrame            0
058  01 00 00 00                  NumberAnimationPixelMaps  1
05C  00 00                        WrapU, WrapV              false, false (clamp)
05E  01 00 00 00 01 00 00 00      MinFilterMode, MagFilterMode   1, 1 (Linear)
066  00 00 01 00                  MipMapped, Refresh, IsManaged, IsHighlight   false, false, true, false
06A  0c 00 00 00 44 46 35 ...     Name                      "DF56E20C.PXT"
07A  40 00 40 00                  Width, Height             64, 64
07E  4d 01                        NumQWords                 333
080  d0 14 00 00                  TotalMainMem              5328
084  24 00                        TotalGsMem                36
086  70 04 00 00 00 00 ...        MipGifTagOffset           0x470, 0, 0, 0, 0, 0, 0
0A2  00 80 30 99 05 00 00 20      tex0                      PSM 0x13 (T8), TW 6, TH 6, TCC 1, TFX 0
0AA  60 00 00 00 5a 0f 00 00      tex1                      MMAG 1, MMIN 1 (linear)
0B2  00 ... 00                    miptbp1, miptbp2          0, 0
0C2  05 00 00 00 00 00 00 00      clamp                     WMS 1, WMT 1 (clamp)
0CA  04 00 00 00 ...              MipGsOffset               4, 0, 0, 0, 0, 0, 0
0D8  01                           NumMipLevels              1
0D9  01                           HasPalette                true
0DA  00                           OnVram                    false
```

The PXT file `df56e20c.pxt` is a T8 texture of 64 × 64 with one level. Its level 0 setup tag is at offset 0x470.
