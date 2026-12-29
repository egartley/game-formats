# Textures

A PXT file contains one texture: a ready-made packet that uploads the palette and the mipmap levels to the GS. All PXT
files are in the texture bundles. See [Bundles](12-bundles.md).

| Subpage | Subject |
|---|---|
| [Texture node](45-texture-node.md) | `c6Texture`: the node that names a PXT file, with its sampler and UV settings |

- **Location:** the texture bundle `pxtcoag.zzz` of each CNK.
- **Name:** eight hexadecimal digits and `.PXT`, for example `56321AF4.PXT`. Texture nodes give the name. The font and the
  button pictures have other names, for example `palatinolino.pxt` and `triangle.pxt`.
- **Same name in two CNKs:** the contents can be different. Always use the texture bundle of the CNK that contains the graph.

## Layout

A PXT file is a list of 16-byte quadwords. The first quadword has VIF codes. All others are GIF tags and their data.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32[3] | nop | Three VIF NOP codes |
| 0x0C | u32 | direct | VIF DIRECT. `imm` = file size / 16 − 1. |
| 0x10 | Transfer[] | transfers | Until the end of the file |

### Transfer

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | GifTag | setup | PACKED, NLOOP 4, one register descriptor A+D (0xE) |
| 0x10 | Register[4] | registers | BITBLTBUF, TRXPOS, TRXREG, TRXDIR, in this order |
| 0x50 | GifTag | image | IMAGE, NLOOP = number of data quadwords |
| 0x60 | u8[16 × NLOOP] | data | Pixels. See [Rules](#rules). |

### GifTag (16 bytes)

Only the fields that a reader needs are in this table. `lo` is the first `u64` of the tag, and `hi`
is the second.

| Bits | Contents |
|---|---|
| `lo` 0–14 | NLOOP |
| `lo` 15 | EOP: last tag of the packet |
| `lo` 58–59 | FLG: 0 is PACKED, 2 is IMAGE |
| `hi` 0–3 | First register descriptor. 0xE is A+D. |

### Register (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u64 | value | Register value |
| 0x08 | u8 | address | 0x50 BITBLTBUF, 0x51 TRXPOS, 0x52 TRXREG, 0x53 TRXDIR |
| 0x09 | u8[7] | zero | 0 |

| Register | Bits | Contents |
|---|---|---|
| BITBLTBUF | 56–61 | DPSM: pixel format of the transfer. See [Pixel formats](#pixel-formats). |
| BITBLTBUF | 48–53 | DBW: buffer width / 64 |
| BITBLTBUF | 32–45 | DBP: VRAM address. 0 in all files. The game places textures at run time. |
| TRXREG | 0–11 | Width in pixels |
| TRXREG | 32–43 | Height in pixels |

## Values

### Pixel formats

| DPSM | Name | Bits per pixel |
|---|---|---|
| 0x00 | CT32 | 32 (red, green, blue and alpha bytes) |
| 0x13 | T8 | 8 (palette index) |
| 0x14 | T4 | 4 (palette index) |

No other formats occur.

### Texture formats

| Transfers | Format |
|---|---|
| CT32 16 × 16 palette, then T8 levels | T8 |
| CT32 8 × 2 palette, then T4 levels | T4 |
| One CT32 level, no palette | CT32 |

## Rules

### Transfers

1. Walk the file in quadwords from offset 0x10.
2. A GIF tag with FLG 0, NLOOP > 0 and descriptor 0xE starts a register list. Read NLOOP registers. Keep the last
   DPSM, width and height.
3. A GIF tag with FLG 2 and NLOOP > 0 is image data. It is one transfer of `width × height` pixels in DPSM format.
4. Skip any other quadword. The first quadword has NLOOP 0, so this rule also skips the VIF codes.

- If the first transfer is CT32 and the second is T8 or T4, the texture is indexed. The first transfer is the palette.
  The other transfers are the mipmap levels, largest first.
- Otherwise the texture is CT32, with one level.
- The texture format, size and level count agree with each PixelMap that names the file, in all files.
- Widths and heights are powers of two, from 4 to 512. Level `k` is `max(1, w >> k) × max(1, h >> k)`.
- T8 textures have 1, 3, 4, 5, 6 or 7 levels. T4 textures have 1, 4, 5 or 6 levels.
- A transfer is padded to whole quadwords. Use only the first `width × height × bits / 8` bytes.

### Pixels

- The pixels are linear, in rows. They are not swizzled, because each transfer uses the format of the texture.
- T4: two pixels in each byte, low 4 bits first.
- The image is stored bottom row first. Texture coordinate `t` = 0 reads row 0. Thus a renderer that also puts row 0 at
  `t` = 0 does not flip the image. Flip the rows only to show the image.

### Palette

- A palette entry is 4 bytes: red, green, blue, alpha.
- T8: the palette has 256 entries in GS CSM1 order. Palette index `i` reads entry
  `(i & 0xE7) | ((i & 0x08) << 1) | ((i & 0x10) >> 1)`. This swaps bits 3 and 4 of the index.
- T4: the palette has 16 entries. Index `i` reads entry `i`.

### Alpha

- Alpha uses the GS scale: 0x80 = 1.0. Convert with `min(255, 2 × a)`.
- In most indexed textures, the used palette entries have alpha from 0x00 to 0x80.
- In some indexed textures, all used entries have alpha 0xFF. In all CT32 textures, each pixel has alpha 0xFF or 0xCD.
  These textures are opaque.
- The palette entries that no pixel reads contain `CD` bytes.
- Many opaque textures have alpha 0 in all pixels. The blend operation of the shader decides whether alpha has an
  effect. See [Shaders](47-shaders.md#blend-operations).

## Example

`71d457e9.pxt` in `LOGO.CNK`, a T8 texture of 64 × 64 with one level. Offsets are from the start of the file.

```
000  00 00 00 00 00 00 00 00 00 00 00 00   VIF NOP × 3
00C  4c 01 00 50                           VIF DIRECT, imm 0x14C = 5328 / 16 − 1
010  04 00 00 00 00 00 00 10               GIF tag: NLOOP 4, FLG 0 (PACKED)
018  0e 00 00 00 00 00 00 00                 descriptor 0xE (A+D)
020  00 00 00 00 00 00 01 00  50 ...       BITBLTBUF: DBW 1, DPSM 0x00 (CT32)
030  00 00 00 00 00 00 00 00  51 ...       TRXPOS
040  10 00 00 00 10 00 00 00  52 ...       TRXREG: 16 × 16
050  00 00 00 00 00 00 00 00  53 ...       TRXDIR
060  40 00 00 00 00 00 00 08               GIF tag: NLOOP 0x40, FLG 2 (IMAGE)
068  00 00 00 00 00 00 00 00
070  ff ff ff ff 3a 3a 3a ff ...           palette: 1024 bytes, 256 entries
...  cd cd cd cd ...                       unused palette entries
470  04 00 00 00 00 00 00 10  0e ...       GIF tag: PACKED, NLOOP 4
480  00 00 00 00 00 00 02 13  50 ...       BITBLTBUF: DBW 2, DPSM 0x13 (T8)
4A0  40 00 00 00 40 00 00 00  52 ...       TRXREG: 64 × 64
4C0  00 81 00 00 00 00 00 08               GIF tag: NLOOP 0x100, EOP, FLG 2 (IMAGE)
4D0  ...                                   4096 bytes of indexes, to the end of the file at 0x14D0
```

## Unknown

See [Appendix D](D-unknown.md#textures).
