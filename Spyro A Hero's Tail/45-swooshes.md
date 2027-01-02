# Swooshes

A swoosh is a ribbon that follows moving points, such as the trail of a weapon. In each step of 1/60 second, the game stores the positions of two to four points of an
object, and draws a surface through the stored positions. It is the data of a record in the table of swooshes of an [EDB](12-edb.md).

- **Who uses it:** only the code of objects. Scripts have no command for it.

## Layout

### Swoosh (112 + 20 × count bytes, rounded up to a multiple of 16)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | unknown_00 | 0xFFFFFFFF |
| 0x04 | f32 | unknown_04 | 0.005, 0.25 or 0.5. Not used. |
| 0x08 | f32 | life | The swoosh ends after this time in seconds, if the code does not make it endless |
| 0x0C | f32 | u_step | Texture coordinate `u`: change for each stored position |
| 0x10 | f32 | v_size | Texture coordinate `v`: 0.0 at the first point, and this value at the last point |
| 0x14 | u32 | length | Number of stored positions. Most code gives its own number, for example 20. 0xFFFFFFFF in some swooshes. |
| 0x18 | u32 | flags | With flag 8, the color is added to the picture. With flag 10, it is subtracted. Otherwise it is mixed. 8 or 0 in all files. |
| 0x1C | u32 | taper | If the value is 1, the width changes along the ribbon. See Width. |
| 0x20 | f32 | width | |
| 0x24 | f32 | end_width | |
| 0x28 | f32 | center | Position of the center line between the first point (0.0) and the last point (1.0) |
| 0x2C | u32 | fade | If the value is 1, the alpha decreases along the ribbon |
| 0x30 | f32 | alpha | 256 is 1.0. See Color. |
| 0x34 | f32 | end_alpha | |
| 0x38 | u32 | fade_color | If the value is 1, the color decreases along the ribbon |
| 0x3C | f32[3] | color | Red, green and blue. 256 is 1.0. |
| 0x48 | f32[3] | end_color | |
| 0x54 | u32 | count | Number of points: 2 to 4 |
| 0x58 | s32 | points | Relative offset of `point_list` |
| 0x5C | s32 | colors | Relative offset of `color_list` |
| 0x60 | u32 | texture | Index in the table of textures of the file. 0 in all files. |
| 0x64 | u32[3] | zero | 0 |
| 0x70 | f32[4][count] | color_list | Red, green, blue and alpha of each point, from 0 to 255 |
| | u32[count] | point_list | Hashcode of the [shape](42-entities.md#attachments) of the object that gives the position of the point. 0xFFFFFFFF if the code gives the position. |

## Rules

### Width

The center is `first + center × (last − first)`. Without `taper`, the points stay where the game stored them.
With `taper`, each point is at `center + w × (point − center)`. `w` is `width` at the newest position, and decreases evenly to `end_width` at the oldest one.

### Color

`f` is 1.0 at the newest position, and decreases evenly to 0.0 at the oldest one.

- With `fade`, the alpha of a point is `alpha of the point × (alpha − end_alpha) / 256 × f`.
- With `fade_color`, each color is `color of the point × (color − end_color) / 256 × f`.
- So the ribbon always disappears at its end, and `end_alpha` and `end_color` only make it weaker.

### End

When the object stops giving points, the ribbon becomes shorter by one position in each step, and disappears.

## Example

`archer_s.edb`, swoosh 0. Offsets are from the start of the swoosh.

```
0000  FF FF FF FF  0A D7 A3 3B      unknown_00, unknown_04 0.005
0008  00 00 80 3F                   life                1.0
000C  00 00 80 3F  00 00 80 3F      u_step 1.0, v_size 1.0
0014  1C 00 00 00                   length              28
0018  08 00 00 00                   flags               add
001C  01 00 00 00  00 00 80 3F      taper, width 1.0
0024  00 00 00 00  00 00 00 3F      end_width 0.0, center 0.5
002C  01 00 00 00  00 00 00 43      fade, alpha 128.0
0034  00 00 00 00                   end_alpha           0.0
0038  01 00 00 00                   fade_color
003C  00 00 80 43  (3 times)        color               256.0, 256.0, 256.0
0054  02 00 00 00                   count               2
0058  38 00 00 00                   points              0x58 + 0x38 = 0x90
005C  14 00 00 00                   colors              0x5C + 0x14 = 0x70
0070  00 00 7F 43  00 00 7F 43  00 00 7F 43  00 00 FF 42     255, 255, 255, 127.5
0080  the same for the second point
0090  FF FF FF FF  FF FF FF FF      the code gives the positions
```

## Unknown

See [Appendix D](D-unknown.md#particles-and-swooshes).
