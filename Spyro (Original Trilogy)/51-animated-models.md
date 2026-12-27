# Animated models

An animated model has a series of animations. Each has its own vertices for each frame, faces and colors. There is no skeleton.
See [Models](50-models.md) for axes, colors and texture words.

## Layout

| Offset, Spyro 1 | Offset, Spyro 2 and 3 | Type | Name | Description |
|---|---|---|---|---|
| 0x00 | 0x00 | u32 | count | Number of animations |
| 0x04 | 0x04 | u8[16] | sounds | Sounds that the frames start |
| 0x14 | 0x14 | u32[8] | collision | Offsets of [collision models](50-models.md#collision-model). 0: none |
| | 0x34 | u32 | patch_table | See Patches |
| 0x34 | 0x38 | u32 | data | Start of the data |
| 0x38 | 0x3C | u32[count] | animations | Offsets. 0xFFFFFFFF: none |

These offsets are from the start of the model. All other offsets are from `data`.

### Animation of Spyro 1

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | frames | Number of frames |
| 0x02 | u16 | colors | Number of colors |
| 0x04 | u8 | spyro | 0. Not 0: the format of [Spyro](53-spyro.md) |
| 0x05 | u8 | shift | Position = vertex << `shift` |
| 0x06 | u8 | step_shift | A step is shifted by `step_shift` + 1 |
| 0x07 | u8 | radius | Distance of the farthest vertex / 64, rounded |
| 0x08 | u8 | high | Number of vertices |
| 0x09 | u8 | low | Number of vertices of the low detail faces: the first ones |
| 0x0A | u8 | unknown_0a | 0 in all files |
| 0x0B | u8 | depth_shift | Accuracy of the sort order |
| 0x0C | u8 | speed | See Playback |
| 0x0D | u8[7] | unknown_0d | 0 in all files |
| 0x14 | u32 | faces | |
| 0x18 | u32 | color_table | |
| 0x1C | u32 | low_faces | 0: none |
| 0x20 | u32 | low_colors | |
| 0x24 | Frame[frames] | | 8 bytes each |

| Bits of the frame | Name | Description |
|---|---|---|
| 0 to 20 | vertices | Offset of the vertices |
| 21 to 23 | collision | Index in `collision` |
| 24 to 31 | sound | s8. Index in `sounds`, −1: none. The sound starts with the frame. |
| 32 to 47 | patches | Offset of the patches / 4. 0: none |
| 48 to 55 | shadow | Size of the shadow |
| 56 to 63 | words | Number of words in the vertices |

### Animation of Spyro 2 and Spyro 3

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | frames | |
| 0x01 | u8 | colors | Number of colors |
| 0x02 | u8 | shift | Position = vertex << `shift` |
| 0x03 | u8 | depth_shift | Accuracy of the sort order |
| 0x04 | u8 | high | Number of vertices |
| 0x05 | u8 | low | Number of vertices of the low detail faces: the first ones |
| 0x06 | u8 | unused_06 | 2. In all animations of 4 models of Spyro 2: 0. The game does not read it. In Spyro 1 `step_shift` is here |
| 0x07 | u8 | radius | Distance of the farthest vertex / 64, rounded |
| 0x08 | u8 | bound_radius | Second sphere for the visibility test, / 32. All 4 bytes 0: none |
| 0x09 | s8[3] | bound_center | z, y, x of its center / 32 |
| 0x0C | u32 | steps | A step for each vertex. All frames use it. |
| 0x10 | u32 | faces | |
| 0x14 | u32 | color_table | |
| 0x18 | u32 | low_faces | |
| 0x1C | u32 | low_colors | 0: same as `color_table` |
| 0x20 | u32 | streams | |
| 0x24 | Frame[frames] | | 8 bytes each |

| Bits of the frame | Name | Description |
|---|---|---|
| 0 to 15 | values | Offset of the values / 2, from `streams` |
| 16 to 24 | bytes | Offset of the bytes / 2, from the values |
| 25 | first | The first vertex uses a value |
| 26 to 30 | patches | Index in the patch table |
| 31 | no_patches | |
| 32 to 40 | time | Start of the frame in ticks of 1/30 second |
| 41 to 44 | duration | See Playback |
| 45 to 47 | collision | Index in `collision` |
| 48 to 55 | sound | s8. Index in `sounds`, −1: none |
| 56 to 63 | shadow | Size of the shadow |

### Vertices of Spyro 1

A frame has two streams: first `words` values of 32 bits, then steps of 16 bits. The first vertex is a word. Bit 0 of each item shows
where the next vertex is: 0 = the next word, 1 = the next step.

| Coordinate | Word | Step |
|---|---|---|
| x | s11, bits 11 to 21 | x − (s5, bits 6 to 10) << (`step_shift` + 1) |
| y | s12, bits 0 to 11, × 2 | y − (s5, bits 1 to 5) << (`step_shift` + 1) |
| z | s11, bits 21 to 31 | z + (s5, bits 11 to 15) << (`step_shift` + 1) |

The fields of the word overlap by one bit. A step is relative to the previous vertex.

### Vertices of Spyro 2 and Spyro 3

`steps` has one word for each vertex: x = s11 bits 10 to 20, y = s10 bits 0 to 9 × 2, z = s11 bits 21 to 31. A frame has bytes and
values of 16 bits. The vertices are in a chain: the position starts at 0, and each vertex changes it. Bit 0 of each item shows what the next
vertex uses: 0 = a byte, 1 = a value.

| Item | New position |
|---|---|
| Byte | x − sx, y − sy, z + sz. The word is `steps` + `correction[byte >> 1]`, added as a whole word of 32 bits |
| Value, bit 1 clear | x − sx − (s7 bits 4 to 10), y − sy − 4 × (s5 bits 1 to 5), z + sz + (s7 bits 9 to 15) |
| Value, bit 1 set, and a second value | A position that does not depend on others. In the 32 bits of both: x = s11 bits 11 to 21, bit 11 is 0; y = s12 bits 0 to 11, bits 0 and 1 are 0; z = s11 bits 21 to 31 |

`sx, sy, sz` is the step of the vertex. `correction` is a table of 125 words in the executable. For the index 25a + 5b + c, its fields are
x: 6 (b − 2), y: 3 (a − 2) (before the × 2), z: 6 (c − 2), in the same bits as a step.

### Faces of Spyro 1

`u32 size`, then `size` bytes of faces.

| Kind | Condition | Size |
|---|---|---|
| Triangle | Bit 31 of word 0 is clear | 2 words, + 3 texture words with flag 2 |
| Quad | Bit 31 set, flag 4 clear | 3 words, + 3 texture words with flag 2 |
| Sprite | Bit 31 set, flag 4 set | 2 words + 3 texture words |

| Word | Bits | Description |
|---|---|---|
| 0 | 0 to 3 | Flags: 1 = both sides, 2 = texture, 4 = see [Drawing](54-drawing.md#shine-of-spyro-1), 8 = hidden |
| | 4 to 12, 13 to 21, 22 to 30 | Vertices c, b, a |
| 1 | 0 | Translucent |
| | 1 to 9, 10 to 18, 19 to 27 | Colors of c, b, a. Sprite: height, width, color |
| | 28 to 31 | s4, moves the face in the sort order |
| 2 | 2 to 10, 11 to 19 | Quad: vertex and color of d |

A sprite faces the camera. Its center is vertex a, its size is 2 × width and 2 × height. The texture corners are top left, top right, bottom left, bottom right.

### Faces of Spyro 2 and Spyro 3

`u32 size`, then `size` bytes of faces. A face has 2 words, and 3 texture words if bit 31 of word 1 is set.

| Word | Bits | Description |
|---|---|---|
| 0 | 0 to 7, 8 to 15, 16 to 23, 24 to 31 | Vertices d, c, b, a. If c = d, the face is a triangle. |
| 1 | 0 to 2 | s3, moves the face in the sort order |
| | 3 to 9 | Quad: color of d. Triangle: flags: 1 = both sides, 2 = sprite (no file has it), 4 = [draw mode](54-drawing.md#draw-modes-of-spyro-2-and-spyro-3) |
| | 10 to 16, 17 to 23, 24 to 30 | Colors of c, b, a |
| | 31 | Texture |

A face with a texture is translucent if bit 15 of `page` is set.

### Patches

Patches change words in the face list for one frame. In Spyro 2 and Spyro 3, `patch_table` has the offsets of the patches from itself.

A series of patches is `u32 head`, then words. Bits 0 to 15 of `head` are the offset in the face list, bits 24 to 30 the number of words.
The game copies the words there. The last patch has bit 31 of `head` set. Patches change colors, texture words and flags, but not the vertices of a
face. The low detail faces have no patches.

## Rules

### Visible side

The game draws a triangle if its corners a, b, c are clockwise on the screen. A quad is two triangles: a, b, c is visible if it is
**counterclockwise**, and d, b, c if it is clockwise. The game tests both, so it can draw only a half of a quad.

### Playback

- The game steps the animations 30 times in a second. After the last frame comes frame 0.
- Spyro 1: each step adds `speed` to a counter. At 64 the next frame starts. `speed` 0: the code of the object moves the counter.
- Spyro 2 and 3: a frame lasts `duration` + 1 units of 1/60 second. If `duration` is 0, the frame stays.
- Between two frames, the game mixes the positions of each vertex (linear). Faces and colors come from the current frame.
- The game can also mix the current frame with frame 0 of a new animation.
