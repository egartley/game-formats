# Animations

An animation moves the bones of a [skin](50-skins.md). It gives the rotation of each bone, the position of some bones, and the weights of the
[vertex sets](50-skins.md#skinsets-16-bytes) for each moment. The records are in the table of animations of an [EDB](12-edb.md).
[Animation modes](52-animation-modes.md) say which animation follows another one.

- **Two blocks:** the record gives the offsets of the animation and of its second block. The second block has the channels of the bones.
- **Channel:** one number that changes with the time, for example the x of a position. It is stored as a chain of polynomials.
- **Frame:** the unit of time. `rate` gives the number of frames in a second.

## Layout

### Animation (144 + 4 × frames bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | class | 102 |
| 0x04 | u32 | number | `0x83000000 + index`. The game replaces it with the relative offset of the second block. |
| 0x08 | u32 | zero | 0 |
| 0x0C | u16 | rate | Frames in a second. 30 in most animations. |
| 0x0E | u16 | frames | Number of frames |
| 0x10 | u32 | flags | See Movement flags |
| 0x14 | u8 | bone_count | Same as in the skin |
| 0x15 | u8 | position_count | Number of bones with a position: the number of bits in `position_mask` |
| 0x16 | u16 | weight_count | Same as in the skin |
| 0x18 | u16 | shape_count | |
| 0x1A | u16 | index | Index of the record |
| 0x1C | u32 | runtime | 0. The game stores an address here. |
| 0x20 | u32 | file | Hashcode of the EDB that has the skin, or 0xFFFFFFFF if the skin is in the same file |
| 0x24 | u32 | skin | Hashcode of the skin, or 0xFFFFFFFF. See Skin of an animation. |
| 0x28 | u32 | weight_file | 0xFFFFFFFF in all files. Otherwise the hashcode of the EDB for `weight_animation`. |
| 0x2C | u32 | weight_animation | Hashcode of the animation with the weights: the animation itself, or 0xFFFFFFFF |
| 0x30 | s32 | shapes | Relative offset of the shape block |
| 0x34 | s32 | weights | Relative offset of the channels of the weights: one for each weight. 0 if there are none. |
| 0x38 | s32 | move | Relative offset of a position and rotation that replace the origin for flag 4000 (guess). 0 in all files. |
| 0x3C | u8 | tag_mask | Bit `n` is 1 if the animation has the additional data `n` |
| 0x3D | s24 | tags | Offset of the tags, relative to the position of `tag_mask` |
| 0x40 | f32[3] | box_min | Lowest corner of a box. See Box. |
| 0x4C | f32 | zero | 0 |
| 0x50 | f32[3] | box_max | Highest corner |
| 0x5C | f32 | zero | 0 |
| 0x60 | u8[16] | position_mask | Bit `i` is 1 if bone `i` has a position. Bit 0 is the lowest bit of the first byte. |
| 0x70 | f32[3] | end_position | Position of bone 0 at the frame `frames`. See End of an animation. |
| 0x7C | f32 | zero | 0 |
| 0x80 | f32[4] | end_rotation | Rotation of bone 0 at the same moment: a unit quaternion x, y, z, w |
| 0x90 | u32[frames] | runtime | 0. The game stores the addresses of calculated frames here. |

### Second block

It is a Channels structure for the bones, in the order of the bones. A bone with a bit in `position_mask` has six channels, the others have three:

1. Position x, y and z, if the bone has a position
2. Rotation x, y and z

Zeros fill the space after it to a multiple of 16 bytes, or to the end of the section.

### Channels

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | values | Offset of the values from the start of this structure, in units of 4 bytes |
| 0x02 | Channel[] | channels | The number of channels is known from the place where the structure is used |
| | f32[] | values | Coefficients of all channels, one channel after another |

Two bytes 0 are before `values` if its position needs them.

### Channel (4 + 6 × index_count + 2 × segment_count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | value_count | Number of values. The values of the next channel start after them. |
| 0x02 | u16 | size | Size of this structure in units of 2 bytes |
| 0x04 | ChannelIndex[index_count] | index | `index_count` is `(frames − 1) >> 7` |
| | u16[] | segments | See Segments. They go to the end of the structure. |

### ChannelIndex (6 bytes)

Entry `k` makes it possible to start at frame `128 × (k + 1)`. It describes the segment that contains this frame.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | value | Number of values of this channel before the segment |
| 0x02 | u16 | start | Frame where the segment starts |
| 0x04 | u16 | segment | Offset of the segment from the start of the channel, in units of 2 bytes |

### Shape block (4 + 24 × shape_count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | channels | Relative offset of the Channels structure, with six channels for each shape: position x, y, z and rotation x, y, z. 0 if there are no shapes. |
| 0x04 | AnimShape[shape_count] | shapes | |

### AnimShape (24 bytes)

A volume that moves with the animation, for example for an attack (guess). The fields are those of a [shape](42-entities.md#shape-48-bytes), but the position and the rotation are in channels.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | hashcode | |
| 0x04 | u16 | flags | See [Shapes](60-collision.md#shapes) |
| 0x06 | u8 | form | See [Forms](42-entities.md#forms) |
| 0x07 | u8 | zero | 0 |
| 0x08 | f32[3] | size | |
| 0x14 | s32 | active | Relative offset of a u8 for each frame, or 0. See Shapes. |

### Tags

One entry for each bit in `tag_mask`.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | tag | Number of the bit |
| 0x01 | s24 | offset | Offset of the data, relative to the position of `tag` |

### Start, tag 0 (32 bytes)

Animations with movement flags have it.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | f32[3] | position | Position of bone 0 at frame 0 |
| 0x0C | f32 | zero | 0 |
| 0x10 | f32[4] | rotation | Rotation of bone 0 at frame 0 |

### Sounds, tag 1 (4 + 44 × count bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | count | |
| 0x04 | AnimSound[count] | | The structure of a [sound](21-map-objects.md#sound-44-bytes) in a map. Its last field is not a zone, but the frame where the sound starts. |

The position, the flags and the distances are 0. The sound starts at the position of the object.

### Bones, tag 3 (16 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[16] | bones | A bit for each bone, in the order of `position_mask`. The game uses it to change only a part of the body (guess). |

## Values

### Movement flags

The game does not use these parts of the movement of bone 0 for the pose. It moves the object with them.

| Flag | Description |
|---|---|
| 100, 200, 400 | Position in x, y and z |
| 800, 1000, 2000 | Rotation around x, y and z |
| 4000 | The movement starts at `move` (guess). `move` is 0 in all files. |
| 8000, FF | Not used (guess). Only a few animations have them. |

### Segments

| Bits | Contents |
|---|---|
| 0 to 5 | Bit `i` is 1 if the segment has a coefficient for `t` to the power `i`. The lowest power is first. |
| 6 to 15 | Length in frames |

Only the values 1, 3, 7, F, 1F and 3F occur in the bits 0 to 5.

## Rules

### Value of a channel

1. Take the frame `t` as a whole number, from 0 to `frames − 1`.
2. Start at the first segment, or at an entry of `index` if `t` is 128 or larger. A segment ends at its start plus its length. The next one starts there.
3. Go to the first segment whose end is not lower than `t`. Skip the values of the segments before it.
4. Calculate `c0 + c1 · t + c2 · t² + c3 · t³ + c4 · t⁴ + c5 · t⁵`. `t` is the frame in the animation, not in the segment.

The sum of the lengths is `frames − 1`. Animation 14 of `c69_r4z.edb` has one segment with the length 1021, which is −3 in 10 bits. The game reads it as 1021,
so this channel is wrong until the next entry of `index`.

### Between two frames

The game calculates the complete frames `t` and `t + 1` and mixes them: positions and weights linearly, rotations with a spherical interpolation.
It uses the shorter way between two rotations. If the time is nearly a whole or a half frame, the game rounds it to that value.

A repeated animation mixes the last frame with the first one. Others stop at the last frame.

### Rotation

The channels give x, y and z of a unit quaternion. The sign of w is in z:

- If `z` is 2.0 or larger, subtract 4.0 from it. w is `−√(1 − x² − y² − z²)`.
- Otherwise, w is `√(1 − x² − y² − z²)`.

The rotation matrix of a quaternion is the usual one. For a vector `v`, its first row is
`(1 − 2(y² + z²)) · v.x + 2(xy − zw) · v.y + 2(xz + yw) · v.z`.

### Pose

1. The rotation of a bone is relative to its parent.
2. The position of a bone is also relative to its parent. A bone without a position uses `offsets` of the skin. Bone 0 is at the origin if it has no position.
3. Calculate the bones and the vertices with the rules in [Position of a vertex](50-skins.md#position-of-a-vertex).

### Movement of an object

For the flags 800, 1000 and 2000, the game calculates three angles from the rotation of bone 0. It sets the angles with a flag to 0 in the pose,
and uses only these angles for the object. For the flags 800 and 1000, the angles are those of `rotation = R(y) × R(x) × R(z)`.

### End of an animation

The movement between the last frame and the end is also part of the animation, because the last frame is `frames − 1`. `end_position` is the position of
bone 0 in the last frame. In many animations that move the object, it is the position after one more step of the same length.
A repeated animation needs this to move with a constant speed.

### Skin of an animation

If `skin` in the record of the [EDB](13-edb-records.md#animation-32-bytes) is not 0xFFFFFFFF, it is the correct one. `skin` in the animation is the same, or 0xFFFFFFFF.
Otherwise, `file` and `skin` in the animation give a skin in another file. Some animations have no skin.

An animation also works with a different skin. See [Different skeletons](50-skins.md#different-skeletons).

### Shapes

The game first looks for a shape in the animation. If the animation does not have it, the game uses the shape of the skin.
The position is in the model. It includes the movement of bone 0.
The byte of the current frame in `active` is added to the result. The values are 0, 10 and 40 (guess: the attack is active at these frames).

### Box

The box contains the model in all frames. The movement and rotation of bone 0 are not included in most animations.
In some animations, it does not fit to the model.

## Example

`butterfl.edb`, animation 0. Offsets are from the start of the file.

```
0BD0  02 01 00 00 00 00 00 83    class 102, number
      ...
0BDC  1E 00 19 00            rate 30, frames 25
0BE0  00 00 00 00            flags             0
0BE4  03 01 00 00            bone_count 3, position_count 1, weight_count 0
0BE8  00 00 00 00            shape_count 0, index 0
      ...
0C30  01 00 00 00 ...        position_mask     bone 0 has a position

0CD0  1A 00                  values            0xCD0 + 4 × 0x1A = 0xD38
0CD2  01 00 03 00 01 06      bone 0, position x: one value, size 3. Segment: length 24, a constant
0CD8  18 00 07 00            bone 0, position y: 24 values, size 7
0CDC  5F 01 BF 01 BF 01 5F 01 83 00    segments: lengths 5, 6, 6, 5 and 2, masks 1F, 3F, 3F, 1F and 3
      ...
0D38  00 00 00 00            position x        0.0 in all frames
0D3C  B6 E8 35 3E            position y        c0 = 0.1776: the value at frame 0
0D40  3C 9D C7 BD            c1 = −0.0975
      ...
```

At frame 6, position y is −0.0628. Bone 0 then has the rotation 0.1305, 0, 0, 0.9914.

## Unknown

See [Appendix D](D-unknown.md#animations).
