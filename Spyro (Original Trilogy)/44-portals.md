# Portals

A portal shows a view of the level behind it. The frame of the portal is part of the ground. The place where Spyro enters is a
[surface type](60-collision.md#values) of the collision. Portals are in the [level data](21-level-data.md).

- **Coordinates:** position units of the camera and the objects.
- **Level:** `level` is a [level number](11-wad.md#entry-numbers). The view is the same data as in that level.

## Layout of Spyro 1

The portal has a complete [sky](43-sky.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | runtime_00 | 0 in all files. The game writes a pointer here |
| 0x04 | u32 | point_count | 4 or 5 |
| 0x08 | s32[3] | normal | x, y, z. Length 4096. Direction of (p1 − p0) × (p2 − p0) |
| 0x14 | s32 | ground_part | −1 in all files. Else the portal is visible only with this part of the ground |
| 0x18 | s32 | path | Number of the object that moves Spyro into the portal. Negative: none |
| 0x1C | s32 | level | |
| 0x20 | s32[3][point_count] | points | Outline |
| | u8[20] | runtime | 0. The game writes the header of the sky here |
| | Section | sky | See [Sky](43-sky.md) |

## Layout of Spyro 2 and Spyro 3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | |
| 0x04 | u32 | count | |
| 0x08 | Portal[count] | | |
| | View[count] | | |

### Portal (68 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[3][5] | points | Outline. Point 2 is the highest one |
| 0x3C | u32 | view | Offset of the view from the start of the section |
| 0x40 | u8 | range | Visible up to this distance × 1024. 0: closed |
| 0x41 | u8 | two_sided | Not 0: also visible from behind |
| 0x42 | u8 | level | |
| 0x43 | u8 | opening | 0 in all files. Spyro 3: the game sets 1 when the portal opens |

If all points are 0, the portal is not in the level. It contains the view of the level itself, and the homeworld has a copy of that view.

### View

A view is a flat picture. It has two meshes, one behind the other: a background of two triangles that fills the screen, then the picture.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | vertex_count | |
| 0x04 | u32 | vertices | Offset from the start of the mesh |
| 0x08 | u32 | color_count | |
| 0x0C | u32 | colors | Offset |
| 0x10 | u32 | face_count | |
| 0x14 | u32 | faces | Offset. The mesh ends behind the faces |

- A vertex is `s32`: y × 65536 + x, in 1/32 pixel. The screen has 512 × 240 pixels, y goes down.
- A color is `u8` red, green, blue, 0.
- A face is two words, vertices and colors. Each has three numbers of 10 bits: bits 20 to 29, 10 to 19 and 0 to 9.
  If bit 31 of the second word is set, the face has only the first color.

In Spyro 3, there is more data behind most of the views. It has only faces of another view, without
their vertices and colors. In 8 of the 23 views it is the end of the view of level 15, at the same offset. The game does not read it.

## Rules

### Spyro 1

- The game draws both sides of a portal.
- The outline cuts the sky. The sky turns slowly, independent of the camera: 2/4096 of a turn for each picture.
- Up to a distance of 0x3000, the game draws the sky. Up to 0x4000, the sky fades. Behind that, the portal has one color:
  the background with a part of white that changes with time.

### Spyro 2 and Spyro 3

- The view does not move when the camera turns. The outline cuts it.
- The front is on the right side of the direction from point 0 to point 4, seen from above.
- The picture is visible up to a distance of 0x5000, the background up to `range`. From 0x4000 to 0x5000, both fade to a light color
  near 224, 224, 192, which changes with time.
- The game does not draw a portal if the camera is nearly in its plane.
- When `opening` is not 0, it increases by 16 for each picture. The outline has the size `opening` / 256 around its center. Above 255,
  it becomes 0 and the portal has its full size.
- The game sets `range` when a portal opens or closes.
