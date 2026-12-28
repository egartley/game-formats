# Ground animation

The [scene](22-scene.md) has lists of animations that change the [ground](41-ground.md). This page describes the lists of texture frames,
texture scroll, vertices, low vertices, colors and low colors. The list for the collision is on the page [Collision](60-collision.md#collision-animation).

- **Time:** all times on this page are in 1/60 second.

## Layout

### Animation

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | group | The game starts and stops animations by this number |
| 0x01 | u8 | flags | Flags of the current step, see Step flags |
| 0x02 | u8 | step | Number of the current step |
| 0x03 | u8 | time | Time to the next step |
| 0x04 | u16 | ground_part | S1: number of the ground part |
| 0x04 | u8 | ground_part | S2 and S3: number of the ground part |
| 0x05 | u8 | first | S2 and S3: number of the first vertex that changes. 0 in color animations |
| 0x06 | u16 | frame_size | Size of a frame in bytes |
| 0x08 | u32 | frames | Offset of the frames from the start of the animation. It is `12 + 8 × number of steps` |
| 0x0C | Step[] | steps | See Step |
| | u8[][frame_size] | frames | See Frame |

### Step (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | flags | See Step flags |
| 0x01 | u8 | duration | Time of this step |
| 0x02 | u8[2] | next | Two numbers of a next step. The game uses the second one if flag 1 is set |
| 0x04 | u8 | mix | Part of `frame_b` in the result, where 256 is all of it. The rest is `frame_a`. If the value is 0, the game only uses `frame_a` |
| 0x05 | u8 | frame_a | Number of the first frame |
| 0x06 | u8 | frame_b | Number of the second frame |
| 0x07 | u8 | hide | S2 and S3: 1 in a vertex animation if this piece of the ground part is hidden in this step, else 0. S1: 0 in all files |

### Frame

| List | Contents |
|---|---|
| Vertices, low vertices | New values for `frame_size / 4` vertices. They start at vertex `first`, in S1 at vertex 0 |
| Low colors | `u8[3]` color, `u8` step. The target index increases by the step before the color is written. |
| Colors | Near color and far color in the same form. The step of the near color is for both. |

### Texture animation

This is the form of the lists of texture frames and texture scroll.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[4] | | `group`, `flags`, `step`, `time`, as in Animation |
| 0x04 | u16 | texture | Number of the [texture](40-textures.md) that changes |
| 0x06 | u16 | position | Texture scroll: current position, 0 to 127. Texture frames: 0 |
| 0x08 | Step[] | steps | 4 bytes each, up to the next animation |

| Offset of the step | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | flags | Bits 0 and 1 are the step flags. Bits 2 to 7 are the time of this step |
| 0x01 | u8[2] | next | Two numbers of a next step. The game uses the second one if flag 1 is set |
| 0x03 | u8 | texture | Texture frames: number of a texture. The game copies the references of this texture to `texture` |
| 0x03 | s8 | distance | Scroll: the game adds this to `position` (modulo 128) |

Scroll moves the texture vertically. The game writes a new v in all [references](40-textures.md) of the texture:

| References | v |
|---|---|
| Whole texture: `far` and `near[0]` of S1, `far` and `near` of S2 and S3 | `position / 4` |
| Upper two quarters | `position / 2` |
| Lower two quarters | `(position / 2 + 32) modulo 64` |
| Row `i` (0 to 3) of the 4 × 4 grid, S1 | `(position / 2 + 16 × i) modulo 64` |

This is `v0`. In S1 `v1` is the same, in S2 and S3 it is 31 more.

## Values

### Step flags

| Flag | Description |
|---|---|
| 1 | The game uses `next[1]`. No step in the files has this flag |
| 2 | The animation stops at this step |
