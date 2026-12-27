# Ground animation

The [scene](22-scene.md) has lists of animations that change the [ground](41-ground.md). This page describes the lists of texture frames,
texture scroll, vertices, low vertices, colors and low colors. The list for the collision is on the page [Collision](60-collision.md#collision-animation).

## Layout

### Animation

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | group | The game starts and stops animations by this number |
| 0x01 | u8 | flags | Flags of the current step |
| 0x02 | u8 | step | Current step |
| 0x03 | u8 | time | Ticks to the next step |
| 0x04 | u16 | ground_part | Spyro 1: part of the ground |
| 0x04 | u8 | ground_part | Spyro 2 and 3: part of the ground |
| 0x05 | u8 | first | Spyro 2 and 3: first vertex. 0 in color animations |
| 0x06 | u16 | frame_size | In bytes |
| 0x08 | u32 | frames | Offset of the frames from the start of the animation: 12 + 8 × number of steps |
| 0x0C | Step[] | | |
| | u8[][frame_size] | | Frames |

### Step (8 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | flags | See Step flags |
| 0x01 | u8 | duration | In ticks |
| 0x02 | u8[2] | next | Next step. Flag 1 selects the second one. |
| 0x04 | u8 | mix | 0: only `frame_a`. Else the part of `frame_b`, 256 = 1.0 |
| 0x05 | u8 | frame_a | |
| 0x06 | u8 | frame_b | |
| 0x07 | u8 | hide | Spyro 1: 0. Spyro 2 and 3: not 0 in a vertex animation: this piece of the ground part is hidden in this step |

### Frame

| List | Contents |
|---|---|
| Vertices, low vertices | New values for `frame_size` / 4 vertices. The first is `first`, in Spyro 1 always 0 |
| Low colors | `u8[3]` color, `u8` step. The target index increases by the step before the color is written. |
| Colors | Near color and far color in the same form. The step of the near color is for both. |

### Texture animation

This is the form of the lists of texture frames and texture scroll.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[4] | | `group`, `flags`, `step`, `time`, as in Animation |
| 0x04 | u16 | texture | [Texture](40-textures.md) that changes |
| 0x06 | u16 | position | Scroll: 0 to 127. Texture frames: 0 |
| 0x08 | Step[] | | 4 bytes each, up to the next animation |

| Offset of the step | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | flags | Bits 0 and 1: see Step flags. Bits 2 to 7: duration in ticks |
| 0x01 | u8[2] | next | Next step. Flag 1 selects the second one. |
| 0x03 | u8 | texture | Texture frames: the game copies the references of this texture to `texture` |
| 0x03 | s8 | distance | Scroll: the game adds this to `position` (modulo 128) |

Scroll moves the texture vertically: v = `position` / 2 for the near references, and `position` / 4 for the far references of Spyro 1 and for the first two
references of Spyro 2 and Spyro 3. The lower half of a texture starts 32 below, modulo 64.

## Values

### Step flags

| Flag | Description |
|---|---|
| 1 | Use `next[1]` |
| 2 | Stop at this step |
