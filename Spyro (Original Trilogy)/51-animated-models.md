# Animated models

An animated model has a series of animations. Each has its own vertices for each frame, faces and colors. There is no skeleton.
See [Models](50-models.md) for axes, colors and texture words.

## Layout

| Offset, S1 | Offset, S2 and S3 | Type | Name | Description |
|---|---|---|---|---|
| 0x00 | 0x00 | u32 | count | Number of animations |
| 0x04 | 0x04 | u8[16] | sounds | Sounds that the frames start |
| 0x14 | 0x14 | u32[8] | collision | Offset of each [collision model](50-models.md#collision-model), or 0 if there is none |
| | 0x34 | u32 | patch_table | Offset of the table of [patches](#patches) |
| 0x34 | 0x38 | u32 | data | Offset of the data |
| 0x38 | 0x3C | u32[count] | animations | Offset of each animation |

These offsets are from the start of the model. All other offsets are from `data`.

### Animation of S1

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | frames | Number of frames |
| 0x02 | u16 | colors | Number of colors |
| 0x04 | u8 | spyro | 0 here. It is 1 in the format of [Spyro](53-spyro.md) |
| 0x05 | u8 | shift | Position = vertex << `shift` |
| 0x06 | u8 | step_shift | A step is shifted by `step_shift` + 1 |
| 0x07 | u8 | radius | Distance of the farthest vertex from the origin / 64, rounded |
| 0x08 | u8 | high | Number of vertices |
| 0x09 | u8 | low | Number of vertices that the low detail faces use. In all files it is equal to `high` |
| 0x0A | u8 | zero_0A | 0 in all files |
| 0x0B | u8 | depth_shift | Accuracy of the sort order |
| 0x0C | u8 | speed | Progress in each 1/30 second, see [Playback](#playback) |
| 0x0D | u8[7] | zero_0D | 0 in all files |
| 0x14 | u32 | faces | Offset of the faces |
| 0x18 | u32 | color_table | Offset of the colors, 4 bytes each |
| 0x1C | u32 | low_faces | Offset of the low detail faces |
| 0x20 | u32 | low_colors | Offset of the colors for the low detail faces |
| 0x24 | Frame[frames] | | 8 bytes for each frame, see the next table |

| Bits of the frame | Name | Description |
|---|---|---|
| 0 to 20 | vertices | Offset of the vertices |
| 21 to 23 | collision | Index in `collision` |
| 24 to 31 | sound | s8. Index in `sounds` of the sound that starts with the frame, or −1 if there is none |
| 32 to 47 | patches | Offset of the [patches](#patches) / 4, or 0 if the frame has none |
| 48 to 55 | shadow | Size of the shadow |
| 56 to 63 | words | Number of words in the vertices |

### Animation of S2 and S3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | frames | Number of frames |
| 0x01 | u8 | colors | Number of colors |
| 0x02 | u8 | shift | Position = vertex << `shift` |
| 0x03 | u8 | depth_shift | Accuracy of the sort order |
| 0x04 | u8 | high | Number of vertices |
| 0x05 | u8 | low | Number of vertices that the low detail faces use. They are the first ones |
| 0x06 | u8 | unused_06 | 2, but 0 in a few models of S2. The game does not read it. In S1 `step_shift` is here |
| 0x07 | u8 | radius | Distance of the farthest vertex from the origin / 64, rounded |
| 0x08 | u8 | bound_radius | Radius / 32 of a second sphere for the visibility test. If this field and `bound_center` are 0, there is no second sphere |
| 0x09 | s8[3] | bound_center | z, y, x of the center of this sphere / 32 |
| 0x0C | u32 | steps | A step for each vertex. All frames use it. |
| 0x10 | u32 | faces | Offset of the faces |
| 0x14 | u32 | color_table | Offset of the colors, 4 bytes each |
| 0x18 | u32 | low_faces | Offset of the low detail faces |
| 0x1C | u32 | low_colors | Offset of the colors for the low detail faces. It can be the same as `color_table` |
| 0x20 | u32 | streams | Offset of the vertices of all frames |
| 0x24 | Frame[frames] | | 8 bytes for each frame, see the next table |

| Bits of the frame | Name | Description |
|---|---|---|
| 0 to 15 | values | Offset of the values / 2, from `streams` |
| 16 to 24 | bytes | Offset of the bytes / 2, from the values |
| 25 | first | 1 if the first vertex uses a value, 0 if it uses a byte |
| 26 to 30 | patches | Index in the patch table |
| 31 | no_patches | 1 if the frame has no patches |
| 32 to 40 | time | Time of the frame in units of 1/30 second, see [Playback](#playback) |
| 41 to 44 | duration | Length of the frame, see [Playback](#playback) |
| 45 to 47 | collision | Index in `collision` |
| 48 to 55 | sound | s8. Index in `sounds` of the sound that starts with the frame, or −1 if there is none |
| 56 to 63 | shadow | Size of the shadow |

### Vertices of S1

A frame has two streams: first `words` values of 32 bits, then steps of 16 bits. The first vertex is a word. Bit 0 of each item shows
where the next vertex is: 0 = the next word, 1 = the next step.

| Coordinate | Word | Step |
|---|---|---|
| x | s11, bits 11 to 21 | x − (s5, bits 6 to 10) << (`step_shift` + 1) |
| y | s12, bits 0 to 11, × 2 | y − (s5, bits 1 to 5) << (`step_shift` + 1) |
| z | s11, bits 21 to 31 | z + (s5, bits 11 to 15) << (`step_shift` + 1) |

The fields of the word overlap by one bit. A step is relative to the previous vertex.

### Vertices of S2 and S3

`steps` has one word for each vertex: x = s11 bits 10 to 20, y = s10 bits 0 to 9 × 2, z = s11 bits 21 to 31. A frame has bytes and
values of 16 bits. The vertices are in a chain: the position starts at 0, and each vertex changes it. Bit 0 of each item shows what the next
vertex uses: 0 = a byte, 1 = a value.

| Item | New position |
|---|---|
| Byte | x − sx, y − sy, z + sz. The word is `steps` + `correction[byte >> 1]`, added as a whole word of 32 bits |
| Value, bit 1 clear | x − sx − (s7 bits 4 to 10), y − sy − 4 × (s5 bits 1 to 5), z + sz + (s7 bits 9 to 15) |
| Value, bit 1 set, and a second value | A position that does not depend on others. In the 32 bits of both: x = s11 bits 11 to 21, bit 11 is 0; y = s12 bits 0 to 11, bits 0 and 1 are 0; z = s11 bits 21 to 31 |

`sx, sy, sz` is the step of the vertex. `correction` is a table of 125 words in the executable. For the index
`25 × a + 5 × b + c`, x is `6 × (b − 2)`, y is `3 × (a − 2)` before the × 2, and z is `6 × (c − 2)`. They are in the same bits as in a step.

### Faces of S1

`u32 size`, then `size` bytes of faces.

| Kind | Condition | Size |
|---|---|---|
| Triangle | Bit 31 of word 0 is clear | 2 words, + 3 texture words with flag 2 |
| Quad | Bit 31 set, flag 4 clear | 3 words, + 3 texture words with flag 2 |
| Sprite | Bit 31 set, flag 4 set | 2 words + 3 texture words |

| Word | Bits | Description |
|---|---|---|
| 0 | 0 to 3 | Flags, see the next table |
| | 4 to 12, 13 to 21, 22 to 30 | Vertices of `c`, `b`, `a` |
| 1 | 0 | 1 if the face is translucent |
| | 1 to 9, 10 to 18, 19 to 27 | Colors of `c`, `b`, `a`. In a sprite: height, width, color |
| | 28 to 31 | s4, moves the face in the sort order |
| 2 | 2 to 10, 11 to 19 | Only in a quad: vertex and color of `d` |

| Flag | Description |
|---|---|
| 1 | The face is visible from both sides |
| 2 | The face has a texture |
| 4 | In a triangle: the face can [shine](54-drawing.md#shine-of-s1). With bit 31 set: the face is a sprite |
| 8 | The face is hidden |

A sprite faces the camera. Its center is vertex `a`, its size is 2 × width and 2 × height. The texture corners are top left, top right, bottom left, bottom right.

### Faces of S2 and S3

`u32 size`, then `size` bytes of faces. A face has 2 words, and 3 texture words if bit 31 of word 1 is set.

| Word | Bits | Description |
|---|---|---|
| 0 | 0 to 7, 8 to 15, 16 to 23, 24 to 31 | Vertices of `d`, `c`, `b`, `a`. If `c` and `d` are the same vertex, the face is a triangle. |
| 1 | 0 to 2 | s3, moves the face in the sort order |
| | 3 to 9 | In a quad: color of `d`. In a triangle: bits 3 to 5 are flags, see the next table |
| | 10 to 16, 17 to 23, 24 to 30 | Colors of `c`, `b`, `a` |
| | 31 | 1 if the face has a texture |

| Flag of a triangle | Description |
|---|---|
| 1 | The face is visible from both sides |
| 2 | The face is a sprite. No file has this flag |
| 4 | The [draw mode](54-drawing.md#draw-modes-of-s2-and-s3) of the moby changes the face |

A triangle with flag 4 can have a normal instead of the three colors: y is s8 bits 7 to 14, x is s8 bits 15 to 22, z is s8 bits 23 to 30.
Draw mode 2 uses it. Each triangle with flag 4 has valid color numbers, or a normal with a length of about 127.

A face with a texture is translucent if bit 15 of `page` is set.

### Patches

Patches change words in the face list for one frame. In S2 and S3, `patch_table` has the offsets of the patches from itself.

A series of patches is `u32 head`, then words. Bits 0 to 15 of `head` are the offset in the face list, bits 24 to 30 the number of words.
The game copies the words there. The last patch has bit 31 of `head` set. Patches change colors, texture words and flags, but not the vertices of a
face. The low detail faces have no patches.

## Rules

### Visible side

The game draws a triangle if its corners `a`, `b`, `c` are clockwise on the screen. A quad is two triangles: `a`, `b`, `c` is visible if it is
**counterclockwise**, and `d`, `b`, `c` if it is clockwise. The game tests both, so it can draw only a half of a quad.

### Playback

- After the last frame comes frame 0.
- S1: in each 1/30 second, the game adds `speed` to a counter. At 64 the next frame starts. If `speed` is 0, the code of the moby moves the counter.
- S2 and S3: a frame lasts `duration` + 1 units of 1/60 second. If `duration` is 0, the frame stays.
- S2 and S3: `time` does not control the playback. Code of mobys reads it, plus the time since the start of the frame, to find how far the animation is.
  From one frame to the next it increases by the length of the frame. The first frame often has the time 1, not 0.
- Between two frames, the game mixes the positions of each vertex (linear). Faces and colors come from the current frame.
- The game can also mix the current frame with frame 0 of a new animation.
