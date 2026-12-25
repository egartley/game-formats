# Textures

Textures are TIM images in member 3. The TIM format is a PlayStation standard. The psx-spx documentation describes it.
This page gives only the differences and the use in the game.

- **Location:** [script](20-script.md) group 28 gives the images in load order. A later image replaces an earlier one at the same position.
- **Count:** 15218 images in 41 archives.

## Values

### Image types

| Color depth | Colors | Stored color rows | Rows after loading | Images |
|---|---|---|---|---|
| 4 bits | 16 | 1 | 1 | 13996 |
| 4 bits | 16 | 1 | 16 | 711 |
| 4 bits | 16 | 1 | 20 | 54 |
| 4 bits | 16 | 1 | 32 | 94 |
| 8 bits | 256 | 1 | 1 | 360 |
| 16 bits | None | | | 3 |

## Rules

### Differences from the standard

- The height in the color table block is the number of rows after loading. The file contains only the first row, and the block size is correct for one row.
- 150 images have 2 more bytes at the end.

### Loading

1. Colors 0x0000 and 0x8000 become 0x0000, which is transparent.
2. All other colors get bit 15, which makes them semi-transparent on polygons with flag 02.
3. If the table has more than one row, the game calculates the other rows for the fog.

### Fog rows

Row r of h rows is a mix of the first row and the fog color. The fog color is op 66 of the [scene settings](21-scene.md#scene-settings-group-3a).

| Row | Part of fog color |
|---|---|
| 0 | 0 |
| r | r / h + 1 / 16, maximum 1 |

### Position

A polygon gives the position with a texture page and a color table address. See [Texture entry](41-polygons.md#texture-entry-12-bytes).
Archives of levels load 192 × 96 images (status display) to the position (64, 0) many times. The last one stays.

### Missing images

Some polygons use an image that no archive member contains. The image and its color table are always missing together.
Their positions in video memory are free: no other image of the archive uses them.

| Polygons | With a texture | Near image missing | Far image also missing |
|---|---|---|---|
| World sections | 62660 | 583 | 74 |
| Object models | 47342 | 2160 | Not applicable |

- 25 archives have such polygons. They use 144 missing color tables.
- The far images that are present show normal pictures. Thus the near images had contents, and the build of the game omitted them (guess).
- Many of these polygons are near the floor or in objects that are present from the start. The player can see them.
- The game does not clear the texture area when it loads an archive. These polygons show the data that earlier archives left there.
- The three screens at the start of the game fill the full texture area. Where no later archive wrote, the last screen leaves black.

## Example

First image of `WVDT01`, member 3:

```
725D4  10 00 00 00              TIM
725D8  08 00 00 00              4 bits, with a color table
725DC  2C 00 00 00              size of the color block: 12 + 16 * 2
725E0  F0 01  FF 01             position 496, 511
725E4  10 00  01 00             16 colors, 1 row
725E8  EF 3D  00 80  00 80 ...  colors
72608  14 00 00 00              size of the image block
7260C  FF 01  FB 01             position 511, 507
72610  01 00  04 00             width 1 word (4 pixels), height 4
```

## Unknown

See [Appendix D](D-unknown.md#graphics).
