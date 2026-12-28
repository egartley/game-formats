# Spyro

The character Spyro has his own model format, because his head (in S1 also a third part) turns separately. The model is in the
[shared models](50-models.md#shared-models) as class 0. Each level has more animations for it.

## Layout

The model has the header of an [animated model](51-animated-models.md): number of animations, sounds, `data`, offsets of the animations. The
offset of an animation is 0xFFFFFFFF if the animation is not here but in the levels. The faces and the colors are the same for all animations.

### Animations in a level

They are the item with index 0 in the [model table](20-level.md) of the level. They are a series of blocks. A negative number ends it.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | number | Number of the animation |
| 0x04 | u32 | size | Size of `animation` in bytes |
| 0x08 | u8[size] | animation | The animation, in the format below |

### Animation of S1

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | frames | Number of frames |
| 0x02 | u16 | colors | Number of colors |
| 0x04 | u8 | spyro | 1 |
| 0x05 | u8[3] | zero_05 | 0 |
| 0x08 | u8 | body_end | Number of vertices of the body |
| 0x09 | u8 | part_2_end | Number of the vertex behind part 2 |
| 0x0A | u8 | part_3_end | Number of all vertices |
| 0x0B | u8 | depth_shift | Accuracy of the sort order |
| 0x0C | u32 | zero_0C | 0 |
| 0x10 | u32 | steps | Offset of the steps |
| 0x14 | u32 | faces | Offset of the faces from `data` of the shared model |
| 0x18 | u32 | color_table | Offset of the colors from `data` of the shared model |
| 0x1C | u32[2] | zero_1C | 0 |
| 0x24 | u32[frames] | frames | Bits 0 to 20 are the offset of the frame. Bits 21, 22 and 23 are for the parts 1, 2 and 3: 1 if the first vertex of the part uses a value, 0 if it uses a byte |

The offsets of the steps and of the frames are from `data` in the shared model, and from the end of the header (0x24 + 4 × `frames`) in a level.

| Offset of the frame | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[8] | shadow | See [Shadow](#shadow) |
| 0x08 | u32 | bytes | Offsets of the bytes: bits 20 to 29 part 1, 10 to 19 part 2, 0 to 9 part 3 |
| 0x0C | u16 | values_3 | Offset of the values of part 3 |
| 0x0E | u16 | values_2 | Offset of the values of part 2 |
| 0x10 | u32[2] | joints | Position of parts 2 and 3 in the body: x = s11 bits 10 to 20, y = s10 bits 0 to 9 × 2, z = s11 bits 21 to 31 |
| 0x18 | u8[] | streams | The offsets are from here. The values of part 1 are first. |

### Animation of S2 and S3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | frames | Number of frames |
| 0x01 | u8 | colors | Number of colors |
| 0x02 | u8 | body | Number of vertices of the body |
| 0x03 | u8 | high | Number of all vertices. The others are the head. |
| 0x04 | u32 | steps | Offset of the steps from `data`. In a level the steps are directly behind the frames instead |
| 0x08 | u32 | faces | Offset of the faces from `data` of the shared model |
| 0x0C | u32 | color_table | Offset of the colors from `data` of the shared model |
| 0x10 | u32 | streams | Offset of the vertices of all frames, from `data`. In a level it is from the steps |
| 0x14 | Frame[frames] | | 20 bytes for each frame, see the next table |

| Offset of the frame | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | offset | Of the values of the body, from `streams` |
| 0x02 | u16 | flags | Flag 1 if the first vertex of the body uses a value, flag 2 if the first vertex of the head uses a value |
| 0x04 | u32 | offsets | From the values of the body: bits 0 to 9 values of the head, 10 to 19 bytes of the body, 20 to 29 bytes of the head |
| 0x08 | u32 | joint | Position of the head in the body, same form as in S1 |
| 0x0C | u8[8] | shadow | See [Shadow](#shadow) |

### Vertices

They have the form of [S2 and S3](51-animated-models.md#vertices-of-s2-and-s3) in all three games, with these differences:

| Subject | S1 | S2 and S3 |
|---|---|---|
| Bit that selects the next item in a value | 14 | 0 |
| Bit for a position of its own | 15 | 1 |
| Step in a value | z + (s7 bits 7 to 13), x − (s7 bits 2 to 8), y − 8 × (s4 bits 0 to 3) | as in other models |
| Position of its own | z = s11 bits 3 to 13 of the first value. x = −(s11: bits 0 to 3 of the first value above bits 9 to 15 of the second). y = −2 × (s10 bits 0 to 9 of the second) | y is half: (s12 bits 0 to 11) / 2 |

Each part starts at the position 0 again. To put a part at its joint, add (−x, −y, z) of the joint.

### Faces

- S1: as in [animated models](51-animated-models.md#faces-of-s1). All faces have a texture.
- S2 and S3: as in [animated models](51-animated-models.md#faces-of-s2-and-s3), but all faces have texture words, and bit 31 of word 1 means: both sides.

## Shadow

The shadow of Spyro is a flat shape around his origin. `shadow` has its radius in 8 directions, in units of 4 positions.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|---|
| Direction | front (+z) | front left | left (−x) | back left | back (−z) | back right | right (+x) | front right |

- The game mixes the radii of two frames in the same way as the vertices.
- The shape has 16 points. Between two directions is a point with the average of the two radii.
- The game tests the ground at 8 points around Spyro, one point after the other. If the ground at one of them is too far above or below his feet, for
  example at an edge, all radii are × 3/4.
- The radii are a little smaller than the body: on average 0.9 of the distance of the farthest vertex to the front and to the back.

## Rules

- The game turns the head separately from the body, around the joint. It mixes frames as in other models.

### Unused second face list

At the end of the shared model is a second list of faces, then 64 colors. No animation uses it. It is for a model
with other vertices. No file has the vertices of this model.

| Subject | S1: used | S1: second list | S2, S3: used | S2, S3: second list |
|---|---|---|---|---|
| Vertices | 238 | 255 | 230 | 255 |
| Faces | 355 | 278 | 295, 296 | 253 |
| Triangles, a quad counts as 2 | 431 | 320 | 413 | 320 |
| Colors | 123 | 64 | 82 | 64 |

The second list is the same model in all three games: the 64 colors are the same. S2 and S3 only have more pairs of triangles as quads.
