# Fonts

A font says where each character is in a texture. It is the data of a record in the table of fonts of an [EDB](12-edb.md).

| Hashcode | File | Use |
|---|---|---|
| 07000001 | `panel.edb` | Nearly all texts |
| 07000002 | `panel.edb` | Large numbers: only the digits and the colon |
| 07000003 | `credits.edb` | Credits |

## Layout

### Font

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | u32 | texture | Index in the table of textures of the file |
| 0x004 | s32[256] | pages | Relative offset of a page for each upper byte of a character, or 0 |
| 0x404 | Page[] | | Only the pages that exist |
| | Character[] | | |

### Page (1024 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x000 | s32[256] | characters | Relative offset of a character for each lower byte, or 0 |

### Character (24 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32 | u0 | Left side in the texture |
| 0x04 | f32 | v0 | Top side |
| 0x08 | f32 | u1 | Right side |
| 0x0C | f32 | v1 | Bottom side |
| 0x10 | u16 | width | In pixels |
| 0x12 | u16 | height | In pixels. The same for all characters of a font. |
| 0x14 | u16 | overlap | The next character starts at `width − overlap`. 0 in all files. |
| 0x16 | u16 | zero | 0 |

## Rules

### Texture coordinates

A coordinate is `pixel / (size of the texture − 1)`. So the left pixel is `u0 × (width of the texture − 1)`, and `u1 − u0` gives exactly `width`.

### Lines

- The next character starts at `x + (width − overlap) × scale`. A character that is not in the font has the width 0.
- A button picture has the width of the [table of buttons](72-text.md#buttons). It is in the middle of the height of the line.
- When the line is as wide as the box or wider, the game breaks it at the last space, and the space disappears.
- Lines that do not fit in the height of the box are not drawn. For example, the button text "Map Screen" on the task list shows only "Map".
- The height of a line is the height of the character `A`. If the font has no `A`, it is the height of the first character that exists from `B` to `y`, and then from `0` to `9`.
  A higher button picture makes its line higher.
- Characters stand on the bottom of the line.
- The color of the text multiplies the texture, and 128 is 1.0. A button picture keeps its own colors, except if the text is black, as in a shadow.

## Example

`panel.edb`, font 07000001. Offsets are from the start of the font.

```
0000  8E 00 00 00   texture         142
0004  00 04 00 00   pages[0]        0x04 + 0x400 = 0x404
0508  E4 11 00 00   character 41 ("A") of page 0: 0x508 + 0x11E4 = 0x16EC
16EC  A0 A0 20 3E   u0              0.1569: pixel 40 of 256
16F0  C5 62 31 3E   v0              0.1732: pixel 22 of 128
16F4  D0 D0 50 3E   u1              0.2039: pixel 52
16F8  A5 52 A9 3E   v1              0.3307: pixel 42
16FC  0C 00 14 00   width 12, height 20
1700  00 00 00 00   overlap, zero
```
