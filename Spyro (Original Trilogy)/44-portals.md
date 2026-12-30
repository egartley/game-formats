# Portals

A portal shows a view of the level behind it. The frame of the portal is part of the ground. The place where Spyro enters is a
[surface type](60-collision.md#values) of the collision. Portals are in the [level data](21-level-data.md).

- **Coordinates:** position units of the camera and the mobys.
- **Level:** `level` is a [level number](11-wad.md#entry-numbers). The view is the same data as in that level.

## Layout of S1

The portal has a complete [sky](43-sky.md).

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | runtime_00 | 0 in all files. The game writes a pointer here |
| 0x04 | u32 | point_count | 4 or 5 |
| 0x08 | s32[3] | normal | x, y, z. Its length is 4096. It has the direction of the cross product of `points[1] − points[0]` and `points[2] − points[0]` |
| 0x14 | s32 | ground_part | −1 in all files. With another value, the portal is only visible if this part of the ground is visible |
| 0x18 | s32 | path | Number of the moby that moves Spyro into the portal. The code also allows a negative number for no moby, but no file has it |
| 0x1C | s32 | level | Level behind the portal |
| 0x20 | s32[3][point_count] | points | x, y, z of the corners of the outline |
| | u8[20] | runtime | 0 in all files. The game writes the header of the sky here |
| | Section | sky | See [Sky](43-sky.md) |

## Layout of S2 and S3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | size | Size of the section |
| 0x04 | u32 | count | Number of portals |
| 0x08 | Portal[count] | portals | See Portal |
| | View[count] | views | See View |

### Portal (68 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[3][5] | points | x, y, z of the corners of the outline. Point 2 is the highest one, except in 3 portals of S3 |
| 0x3C | u32 | view | Offset of the view from the start of the section |
| 0x40 | u8 | range | The portal is visible up to a distance of `range × 1024`. If the value is 0, the portal is closed |
| 0x41 | u8 | two_sided | 1 if the portal is also visible from behind, else 0 |
| 0x42 | u8 | level | Level behind the portal |
| 0x43 | u8 | opening | 0 in all files. In S3 the game sets 1 when the portal opens, see Rules |

If all points are 0, the portal is not in the level. It contains the view of the level itself, and the homeworld has a copy of that view.

### View

A view is a flat picture. It has two meshes, one behind the other: a background of two triangles that fills the screen, then the picture.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | vertex_count | Number of vertices |
| 0x04 | u32 | vertices | Offset of the vertices from the start of the mesh |
| 0x08 | u32 | color_count | Number of colors |
| 0x0C | u32 | colors | Offset of the colors from the start of the mesh |
| 0x10 | u32 | face_count | Number of faces |
| 0x14 | u32 | faces | Offset of the faces from the start of the mesh. The mesh ends behind the faces |

- A vertex is an `s32` with the value `y × 65536 + x`. x and y are in 1/32 pixel. The screen has 512 × 240 pixels, y goes down.
- A color is `u8` red, green, blue, 0.
- A face is two words, vertices and colors. Each has three numbers of 10 bits: bits 20 to 29, 10 to 19 and 0 to 9.
  If bit 31 of the second word is set, the face has only the first color.

In S3, there is more data behind most of the views. It has only faces of another view, without
their vertices and colors. In some of these views it is the end of the view of level 15, at the same offset. The game does not read it.

## Rules

### S1

- The game draws both sides of a portal.
- The outline cuts the sky. The sky turns slowly, independent of the camera: 2/4096 of a turn for each picture.
- The distance is the one from the camera to `points[0]`. Up to 0x3000, the game draws the sky. From 0x3000 to 0x4000, the sky fades. Behind that, the portal
  has one color: the background with a part of white that changes with time.
- In levels 40 (Beast Makers) and 42 (Misty Bog), the color of a far portal also depends on the distance. From a distance of 0x4000 to 0x8000,
  it changes gradually to the background color of the sky of the level that Spyro is in, not of the level behind the portal.
  From 0x8000, it has only that color. This is visible only in level 40, because level 42 has no portals. It is a part of the [haze](41-ground.md#haze-of-s1) of these levels.

### S2 and S3

- The view does not move when the camera turns. The outline cuts it.
- The front is on the right side of the direction from point 0 to point 4, seen from above.
- The distance is the depth of the portal in the direction of the view. The game measures it 0x540 below point 2.
- The picture is visible up to a distance of 0x5000, the background up to `range`. From 0x4000 to 0x5000, both fade to a light color.
  Its red and green change with time between 208 and 240, its blue is 192.
- The game does not draw a portal if the camera is nearly in its plane.
- S3: when `opening` is not 0, it increases by 16 for each picture. The outline has the size `opening / 256` around its center. If the new value is
  above 255, it becomes 0 and the portal has its full size.
- The game sets `range` when a portal opens or closes.
