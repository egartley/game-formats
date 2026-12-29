# Textures

Textures are TIM images in member 3. The TIM format is a PlayStation standard. The psx-spx documentation describes it.
This page gives only the differences and the use in the game.

- **Location:** [script](20-script.md) group 28 gives the images in load order. A later image replaces an earlier one at the same position.

## Values

### Image types

| Color depth | Colors | Stored color rows | Rows after loading |
|---|---|---|---|
| 4 bits | 16 | 1 | 1 |
| 4 bits | 16 | 1 | 16 |
| 4 bits | 16 | 1 | 20 |
| 4 bits | 16 | 1 | 32 |
| 8 bits | 256 | 1 | 1 |
| 16 bits | None | | |

## Rules

### Differences from the standard

- The height in the color table block is the number of rows after loading. The file contains only the first row, and the block size is correct for one row.
- Some images have 2 more bytes at the end.

### Loading

1. Colors 0x0000 and 0x8000 become 0x0000, which is transparent.
2. All other colors get bit 15, which makes them semi-transparent on polygons with flag 02.
3. If the table has more than one row, the game calculates the other rows for the fog.

### Fog rows

Each row is a mix of the first row and the fog color. In the table, `r` is the row and `h` is the number of rows. The fog color is op 66 of the [scene settings](21-scene.md#scene-settings-group-3a).

| Row | Part of fog color |
|---|---|
| 0 | 0 |
| `r` | `r / h + 1 / 16` |

With more than 16 rows, the part of the last rows is a little more than 1. The game limits each color component to its range.
Transparent colors do not change.

### Position

A polygon gives the position with a texture page and a color table address. See [Texture entry](41-polygons.md#texture-entry-12-bytes).
Archives of levels load 192 × 96 images ([blueprints](44-sprites.md)) to the position (64, 0) many times. The last one stays.

### Animated textures

Some polygons use a position in video memory where member 3 loads no image. The game copies an image to this position at run time.
An [object](23-objects.md) of type 02 or 14 controls the copy:

| Data | Source |
|---|---|
| Position of the image and of its color table | Ops 0B and 0C of the object. They agree with the texture entries of the polygons. |
| Pictures | The [sprite](44-sprites.md) of the object, its resource of kind 17. All pictures of the sprite have the same size. |
| Order and time, type 02 | The [states](24-states.md) of the object. Each state selects a [sprite animation](44-sprites.md#sprite-animation). |
| Order and time, type 14 | Op 41 of the object. In the files, the game copies only the first picture. |

- The game copies the image, then one row of colors: 16 or 256, from the color depth of the picture.
- A polygon can use only a part of the image.
- World sections and object models have such polygons. In a world section, the near image is always a copy.
  The far image is an image from member 3 for most of these polygons, and the same copy for the others.
- A program that shows a level without behavior can show the picture with which the object starts. For type 02, this is the first frame of the sprite animation of the start state.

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
