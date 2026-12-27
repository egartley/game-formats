# Drawing of models

This page describes how the game changes the look of a [model](50-models.md): detail, shine, reflections and tints. The settings are in the
[object](55-objects.md).

## Distance

Distances are depths in front of the camera, in position units. `low_range` and `draw_range` are fields of the object.

| Distance | Effect |
|---|---|
| Below `low_range` × 1024 | All faces |
| The last 4096 units before it | Colors fade to those of `low_colors`. The palettes of the textures change to the next rows, as in [Textures](40-textures.md#rules). |
| From `low_range` × 1024 | Low detail faces and vertices. If the list is empty, nothing is visible. |
| More than `draw_range` × 1024 in x, y, z or depth | Not drawn. The range is a little larger while the object is visible. |

If `draw_range` is negative (as s8), the object is a part of the screen display, and its position is a position on the screen.

## Color pairs

Static models with a normal use a pair of colors, `base` and `high`. The game has these pairs (red, green, blue):

| Index | Pair 1 base | Pair 1 high | Pair 2 base | Pair 2 high | Use in Spyro 2 and 3 |
|---|---|---|---|---|---|
| 0 | 0, 0, 0 | 0, 0, 0 | 0, 0, 0 | 0, 0, 0 | |
| 1 | 64, 0, 0 | 255, 0, 32 | 64, 64, 80 | 128, 128, 160 | Gem of value 1 |
| 2 | 8, 72, 16 | 0, 255, 32 | 64, 64, 0 | 160, 160, 0 | Gem of value 2 |
| 3 | 32, 0, 72 | 128, 0, 255 | 0, 192, 64 | 0, 255, 128 | Gem of value 5 |
| 4 | 102, 80, 0 | 255, 192, 0 | 80, 64, 0 | 192, 160, 0 | Gem of value 10 |
| 5 | 52, 0, 36 | 192, 0, 128 | 80, 64, 0 | 192, 160, 0 | Gem of value 25 |
| 6 | 72, 56, 0 | 255, 96, 32 | 80, 64, 0 | 192, 160, 0 | |
| 7 | 224, 224, 224 | 16, 16, 16 | 16, 16, 16 | 16, 16, 16 | |
| 8 | 0, 0, 80 | 32, 32, 255 | 80, 64, 0 | 192, 160, 0 | |

Spyro 1 has one pair for each index: 1 red, 2 green, 3 blue, 4 yellow, 5 pink. Base is 80, high is 255 in the channels of the color.

The color of the face is `base + high × I / 4096 + max(0, I − 1472) / 2`. `I` = 16 × (light · normal). The normal has the length 127, and the light is
(−1916, −3065, −3072) / 4096 in the axes of the camera (x right, y down, z forward). The light does not move with the world.

When the camera is near a gem (less than 4096 units), the front faces are translucent and the back faces are visible, with `base` / 2 and `I` / 4.

## Shine of Spyro 1

Triangles of animated models with flag 4 change their look if the field `render` of the object has flag 80. The field `shine` of the object selects how.

| `shine` | Effect |
|---|---|
| 0 | One color for the triangle: base + 4 × strength × (light · normal). The normal comes from the corners. The light is (−2517, −2848, −2458) / 4096 in the axes of the camera. |
| 1 | Reflection of a texture. u comes from the direction around the vertical axis, v from the height. |
| 2 | Reflection of a texture. The point is in a circle around (64, 64): the angle comes from the direction, the radius from the height. |

For 0, bits 0 to 5, 6 to 11 and 12 to 17 of the field `color` are blue, green and red of the base, / 4. Bits 18 to 23 are the strength.
For 1 and 2, the direction is that from the center of the object to the vertex: see [Angle of a reflection](#angle-of-a-reflection). The texture is the last texture reference of the
[scene header](22-scene.md#header), with 8 bits for each texel. Bits 16 to 23 of `color` are added to red and subtracted from green and blue.

## Angle of a reflection

The direction from the center of the object to the vertex is in the axes of the world. One turn is 256 units, and the angle is the sum of:

| Part | Spyro 1 | Spyro 2, 3 |
|---|---|---|
| Direction around the vertical axis. 0 is the x axis of the world, 64 the y axis | yes | yes |
| Angle of the camera around the vertical axis, × 2. So the reflection makes two turns when the camera makes one | yes | yes |
| Angle from the middle of the view to the object, positive to the right, × −2 | yes | |
| Distance of the object in the direction of the view | yes | yes |

The point in the texture is (64 + r × cos angle, 64 + r × sin angle). `r` is near 0 for a vertex straight above the center, and 63 (Spyro 1) or 64 for a
vertex at the height of the center or below it. For `shine` 1, u is angle / 2.

## Draw modes of Spyro 2 and Spyro 3

The field `mode` of the object changes the look of animated models. In static models it is the index of the color pair.

| Bits | Name | Description |
|---|---|---|
| 0 to 23 | color | Red, green, blue |
| 24 to 27 | weight | |
| 28 to 30 | mode | |
| 31 | | Mode 0: water. Else no effect on the look |

Modes 0 (without bit 31), 1 and 2 only change the triangles with flag 4.

| Mode | Effect |
|---|---|
| 0 | Spyro 2: colors mixed with `color`, `weight` / 16. Spyro 3: `color` × (red + green + blue of the corner) / 512 |
| 0, bit 31 set | `color` is an s24 height in the world. Positive: the part below it is not drawn. Negative: the part below −`color` has the color of water. |
| 1 | Reflection of a texture. The point is in a circle around (64, 64), as in Spyro 1. The texture is in the [scene header](22-scene.md#header). |
| 2 | One color for the triangle, from a normal: `color` + `weight` × (light · normal) / 8. The three color numbers of the face are the normal, as in [static models](52-static-models.md#spyro-2-and-spyro-3). Light: (−2848, −2458, −2517) / 4096 |
| 3 | All colors of the model mixed with `color`, `weight` / 16 |
| 4 to 7 | No tint. Bits 0 to 3, 8 to 11 and 16 to 19 are the fractions of the three angles of the object. Bit 28: the model is mirrored. |
