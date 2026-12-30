# Drawing of models

This page describes how the game changes the look of a [model](50-models.md): detail, shine, reflections and tints. The settings are in the
[moby](55-mobys.md).

## Distance

Distances are depths in front of the camera, in position units. `low_range` and `draw_range` are fields of the moby.

| Distance | Effect |
|---|---|
| Below `low_range` × 1024 | All faces |
| The last 4096 units before it | Colors fade to those of `low_colors`. The palettes of the textures change to the next rows, as in [Textures](40-textures.md#rules). |
| From `low_range` × 1024 | Low detail faces and vertices. If the list is empty, nothing is visible. |
| More than `draw_range` × 1024 in x, y, z or depth | Not drawn. While the moby is visible, the range is 2048 units larger (S2 and S3: 1024 or 2048). |

If `draw_range` is 0, the model is never drawn. If it is negative as s8, the moby is a part of the screen display, and its position is a position on the
screen. In S1 this is only for static models.

In levels 40 (Beast Makers) and 42 (Misty Bog) of S1, far animated models also fade to the background color of the sky of the level. The fade
starts at a depth of `low_range` × 1024 + 0x2000. From `low_range` × 1024 + 0x4000, the model has only that color. Static models do not fade.
See [Haze](41-ground.md#haze-of-s1).

## Color pairs

Faces of static models with a normal use a pair of colors, `base` and `high`. In S1 these are only the faces with flag 2, and the field `shine`
of the moby is the index. The others use a [material](#materials-of-s1). In S2 and S3 the field `mode` is the index. The game has these pairs (red, green, blue):

| Index | Pair 1 base | Pair 1 high | Pair 2 base | Pair 2 high | Use in S2 and S3 |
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

S1 has one pair for each index: 1 red, 2 green, 3 blue, 4 yellow, 5 pink. Base is 80, high is 255 in the channels of the color.

The color of the face is `base + high × I / 4096 + max(0, I − 1472) / 2`. `I` = 16 × (light · normal). The normal has the length 127. The light is
a vector in the axes of the camera (x right, y down, z forward), so it does not move with the world:

| Game | Light |
|---|---|
| S1 | (−2517, −2458, −2848) / 4096. On some screens it turns: (3966 × cos angle, 6345 × sin angle, −1024) / 4096. The angle increases by 3 for each picture, and one turn is 256. |
| S2, S3 | (−1916, −3065, −3072) / 4096 |

When the camera is near a gem (less than 4096 units), the front faces are translucent and the back faces are visible, with `base` / 2 and `I` / 4.

## Materials of S1

Two kinds of static models use a material: faces with flag 1 and without flag 2, and models with `normals`. The field `shine` of the moby is the index.
The color is `base + weight × (light · normal) / 8`. The light is that of the [color pairs](#color-pairs).

If `limit` is not 0, the game adds a highlight to all three channels: `2 × (gain − 8 × limit)`, if this is more than 0. `gain` is the part of red that comes
from the light.

| Index | Base (red, green, blue) | Weight | Limit |
|---|---|---|---|
| 0 | 128, 128, 128 | 0 | 0 |
| 1 | 96, 96, 96 | 10 | 0 |
| 2, 11 | 96, 96, 0 | 10 | 0 |
| 3 to 6 | 0, 0, 0 | 0 | 0 |
| 7 | 96, 96, 96 | 0 | 4 |
| 8 | 96, 0, 0 | 10 | 0 |
| 9 | 0, 96, 0 | 10 | 0 |
| 10 | 0, 0, 96 | 10 | 0 |
| 12 | 80, 80, 96 | 10 | 0 |
| 13 | 96, 0, 0 | 10 | 12 |
| 14 | 32, 96, 32 | 10 | 0 |
| 15 | 0, 0, 96 | 10 | 12 |
| 16 | 96, 96, 0 | 10 | 12 |
| 17 | 80, 80, 96 | 10 | 12 |
| 18 | 96, 0, 0 | 10 | 10 |
| 19 | 0, 96, 0 | 10 | 10 |
| 20 | 0, 0, 96 | 10 | 10 |
| 21 | 96, 96, 0 | 10 | 10 |
| 22 | 80, 80, 96 | 10 | 10 |
| 23 | 64, 0, 96 | 10 | 0 |

## Shine of S1

Triangles of animated models with flag 4 change their look if the field `render` of the moby has flag 80. The field `shine` of the moby selects how.

| `shine` | Effect |
|---|---|
| 0 | One color for the triangle: `base + 4 × strength × (light · normal)`. The normal comes from the corners. The light is (−2517, −2848, −2458) / 4096 in the axes of the camera. |
| 1 | Reflection of a texture. u comes from the direction around the vertical axis, v from the height. |
| 2 | Reflection of a texture. The point is in a circle around (64, 64): the angle comes from the direction, the radius from the height. |

For 0, bits 0 to 5, 6 to 11 and 12 to 17 of the field `color` are blue, green and red of the base, / 4. Bits 18 to 23 are the strength.
For 1 and 2, the direction is that from the center of the moby to the vertex: see [Angle of a reflection](#angle-of-a-reflection). The texture is the last texture reference of the
[scene header](22-scene.md#header), with 8 bits for each texel. Bits 16 to 23 of `color` are added to red and subtracted from green and blue.

## Angle of a reflection

The direction from the center of the moby to the vertex is in the axes of the world. One turn is 256 units, and the angle is the sum of:

| Part | S1 | S2, S3 |
|---|---|---|
| Direction around the vertical axis. 0 is the x axis of the world, 64 the y axis | yes | yes |
| Angle of the camera around the vertical axis, × 2. So the reflection makes two turns when the camera makes one | yes | yes |
| Angle from the middle of the view to the moby, positive to the right, × −2 | yes | |
| Distance of the moby in the direction of the view | yes | yes |

The point in the texture is `(64 + r × cos angle, 64 + r × sin angle)`. `r` is near 0 for a vertex straight above the center, and 63 (S1) or 64 for a
vertex at the height of the center or below it. For `shine` 1, u is angle / 2.

## Draw modes of S2 and S3

The field `mode` of the moby changes the look of animated models. In static models it is the index of the color pair.

| Bits | Name | Description |
|---|---|---|
| 0 to 23 | color | Red, green, blue, 8 bits each |
| 24 to 27 | weight | Strength of the effect, 0 to 15 |
| 28 to 30 | mode | See the next table |
| 31 | | In mode 0: 1 for water. In the other modes it has no effect on the look |

Modes 0 (without bit 31), 1 and 2 only change the triangles with flag 4.

| Mode | Effect |
|---|---|
| 0 | S2: colors mixed with `color`, `weight` / 16. S3: `color` × (red + green + blue of the corner) / 512 |
| 0, bit 31 set | `color` is an s24 height in the world. Positive: the part below it is not drawn. Negative: the part below −`color` has the color of water. |
| 1 | Reflection of a texture. The point is in a circle around (64, 64), as in S1. The texture is in the [scene header](22-scene.md#header). |
| 2 | One color for the triangle, from a normal: `color` + `weight` × (light · normal) / 8. The face has the [normal](51-animated-models.md#faces-of-s2-and-s3) instead of its three color numbers. Light: (−2848, −2458, −2517) / 4096 |
| 3 | All colors of the model mixed with `color`, `weight` / 16 |
| 4 to 7 | No tint. Bits 0 to 3, 8 to 11 and 16 to 19 are fractions of the three `angles` of the moby, in 1/16 of their unit. If bit 28 is 1, the model is mirrored. |
