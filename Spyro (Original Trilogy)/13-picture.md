# Picture

The WADs contain pictures with a header, pictures without a header, and pictures with run-length compression.
[Appendix A](A-archives.md) gives the entries. Colors are 16-bit colors, unless the text states a different format.

## Layout

### Picture (28 + size of the pixels, padded to a multiple of 0x800 bytes)

An entry can contain more than one picture. They follow each other, and each one is padded with 0.
All header fields are **big-endian**.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | width | Width of the picture in pixels |
| 0x04 | u32 | height | Height of the picture in pixels |
| 0x08 | u32 | zero_08 | 0 in all files |
| 0x0C | u32 | zero_0C | 0 in all files |
| 0x10 | u32 | colors | 0x100 if the picture has a palette of 256 colors, 0x8000 if each pixel is a 16-bit color |
| 0x14 | u32 | zero_14 | 0 in all files |
| 0x18 | u32 | unknown_18 | 0xFFFFFFFF in all files. The game does not read the header, so it does not use this field. |
| 0x1C | u16[256] | palette | The 256 colors. Only if `colors` is 0x100 |
| | u8[] or u16[] | pixels | `width × height` pixels: `u8` indexes into the palette, or `u16` colors. The order is from left to right and from top to bottom |

The palette and the pixels are little-endian.

The game does not read the header. It skips the 28 bytes, and the size of each picture is in the code.

### Raw pictures

These entries have no header. The size is in the code.

| Game | Entry | Pictures | Size | Description |
|---|---|---|---|---|
| S1 | 2 | 1 | 512 × 256 | Title graphics, copied to VRAM at x = 512, y = 0 |
| S2 | 5 | 32 | 256 × 96 | Pages of the guidebook in the pause menu, copied to VRAM at x = 512, y = 128 |
| S2 | 7 | 1 | 512 × 216 | "Game over", copied to VRAM at x = 512, y = 0 |
| S2 | 7, offset 0x36000 | 1 | 256 × 16 | "Press start", copied to VRAM at x = 512, y = 256 |
| S2 | 9 | 18 | 384 × 120 | Loading screens |
| S2 | 11 | 1 | 256 × 256 | Epilogue graphics, copied to VRAM at x = 512, y = 0 |

The sizes are in 16-bit values. The guidebook and title pictures contain images with 16 or 256 colors and their palettes.

### Logo pictures

S2 and S3 show these pictures at the start. All are 512 pixels wide. The column "Middle" has the y on the screen where the game puts the middle row.

| Picture | S2, entry 4 | S3 | Rows | Middle |
|---|---|---|---|---|
| Sony | Offset 0x0000 | Entry 3 | 32 | 120 |
| Universal | Offset 0x2000 | Entry 4 | 96 | 88 |
| Copyright, below the logo of Universal | Offset 0x7800 | Entry 5 | 64 | 196 |
| Insomniac | Offset 0xB800 | Entry 6 | 160 | 120 |

The compression works with `u16` words:

1. Read a word. Stop if it is 0.
2. Write the number of black pixels in bits 0 to 7.
3. Copy the number of pixels in bits 8 to 15 from the input to the output.
4. Go to step 1.

The game subtracts a value from red, green and blue during the copy, to fade the picture in. S2 does not test for the word 0: it stops after
the number of pixels of the picture.

### Japanese font

Entry 3 of S2 is a raw picture of 512 × 32 `u16` values. No code of the game reads it.

| Rows | Contents |
|---|---|
| 0 to 11 | 8 × 16 cells of 16 × 12 texels, 4 bits for each texel. The last cell of each 16 is empty. |
| 12 to 23 | More cells of the same size |
| 24 to 29 | 0 |
| 30 and 31 | One palette in each row, 16 colors at x = 496 |

The cells are in the order of the groups of 16: first the digits, marks, hiragana and the start of the katakana in the first line of all 8 groups,
then the rest of the katakana and two buttons (cross, circle) in the second line. There are 186 characters.

### Compressed picture

Entry 1 of S1 is the logo of the publisher. It has 512 × 240 pixels of 3 bytes: red, green, blue.
The compression works with `u32` words. The output starts with 0 in all bytes.

1. Read a word. Stop if bit 31 is 1.
2. Move the output position forward by the number of words in bits 0 to 16.
3. Copy the number of words in bits 17 to 30 from the input to the output.
4. Go to step 1.

The game adds a negative value to each byte during the copy, to fade the picture in and out.

## Example

Entry 90 of S3. Offsets are from the start of the entry.

```
00  00 00 02 00     width        512
04  00 00 00 D8     height       216
08  00 00 00 00     zero_08
0C  00 00 00 00     zero_0C
10  00 00 80 00     colors       0x8000
14  00 00 00 00     zero_14
18  FF FF FF FF     unknown_18
1C  CF 19           pixel 0      0x19CF: red 15, green 14, blue 6
```
