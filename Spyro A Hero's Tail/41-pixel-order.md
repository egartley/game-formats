# Pixel order

Images with 4 and 8 bits per pixel are stored in the order of the memory of the graphics chip (GS). The game copies such an image to this memory as an image with
32 or 16 bits per pixel, and then uses it with 8 or 4 bits. A parser must do the same calculation to get the pixels from left to right.

- **Which images:** mipmap `m` of a [texture](40-textures.md) with 4 or 8 bits per pixel, if bit `m` of `reordered` is 1.
- **Other images:** the pixels are in rows, from the top left to the bottom right.

## Rules

`w` and `h` are the size of the mipmap. The offset of a pixel in the GS memory is given by the function `offset` below.

| Image | Copied as | Size of the copy |
|---|---|---|
| 8 bits per pixel | 32 bits per pixel | `w / 2` by `h / 2` |
| 4 bits per pixel | 16 bits per pixel | `w / 2` by `h / 2` |

1. Take the values of the image in file order. They are the pixels of the copy, in rows. Write each one to the GS memory at `offset(x, y)` for 32 or 16 bits,
   with the buffer width `max(1, (w / 2 + 63) / 64)`. The divisions round down.
2. Read each pixel of the image at `offset(x, y)` for 8 or 4 bits, with the buffer width `max(2, (w + 63) / 64)`.

The result is the same for all images with the same size and format, so it can be kept as a table.

### Function `offset`

The memory has pages of 8192 bytes. A page has 32 blocks of 256 bytes, and a block has 4 columns of 64 bytes. The sizes are in pixels:

| Bits per pixel | Page | Block | Column | Table of blocks |
|---|---|---|---|---|
| 32 | 64 × 32 | 8 × 8 | 8 × 2 | A |
| 16 | 64 × 64 | 16 × 8 | 16 × 2 | B |
| 8 | 128 × 64 | 16 × 16 | 16 × 4 | A |
| 4 | 128 × 128 | 32 × 16 | 32 × 4 | B |

1. The page is `(y / page height) × (buffer width × 64 / page width) + x / page width`.
2. The block comes from the table of blocks, at the row and column of the block in the page.
3. The column is the row in the block, divided by the height of a column.
4. The position in the column comes from the tables below. It counts pixels.
5. `offset in bytes = page × 8192 + block × 256 + column × 64 + position × bits per pixel / 8`. With 4 bits, an even position is the lower half of the byte.

Table A, blocks for 32 and 8 bits:

```
  0   1   4   5  16  17  20  21
  2   3   6   7  18  19  22  23
  8   9  12  13  24  25  28  29
 10  11  14  15  26  27  30  31
```

Table B, blocks for 16 and 4 bits:

```
  0   2   8  10
  1   3   9  11
  4   6  12  14
  5   7  13  15
 16  18  24  26
 17  19  25  27
 20  22  28  30
 21  23  29  31
```

Positions in a column for 32 bits, rows 0 and 1:

```
  0   1   4   5   8   9  12  13
  2   3   6   7  10  11  14  15
```

Positions in a column for 16 bits, rows 0 and 1:

```
  0   2   8  10  16  18  24  26   1   3   9  11  17  19  25  27
  4   6  12  14  20  22  28  30   5   7  13  15  21  23  29  31
```

Positions in a column for 8 bits, rows 0 and 1:

```
  0   4  16  20  32  36  48  52   2   6  18  22  34  38  50  54
  8  12  24  28  40  44  56  60  10  14  26  30  42  46  58  62
```

Positions in a column for 4 bits, row 0. Row 1 has the same values plus 16:

```
  0   8  32  40  64  72  96 104   2  10  34  42  66  74  98 106
  4  12  36  44  68  76 100 108   6  14  38  46  70  78 102 110
```

The line break is only for the page: the row has 32 values.

For 8 and 4 bits, the rows 2 and 3 of a column use the rows 0 and 1 of the table, with 1 added to each value.
Here `x` is the horizontal position in the block. Replace it by `x ^ 4` before the table is used, in these two cases:

- rows 2 and 3 of the columns 0 and 2
- rows 0 and 1 of the columns 1 and 3
