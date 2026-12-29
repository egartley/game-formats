# Scene

This page describes the groups of the [level script](20-script.md) that set up the scene.

## Scene settings (group 3A)

Each archive has this group two times, with the same contents.

| Op | Operand | Description |
|---|---|---|
| 2A | s16[3], u16 | Start position of the camera x, y, z. The u16 is 0x8000 in all files and is not used. |
| 3C | DrawSettings | Distances for world sections |
| 3D | PoolSizes | Sizes of the memory pools |
| 66 | u8[3] | Red, green, blue of the fog color. The game uses it when it loads the [textures](40-textures.md#fog-rows). 0x84, 0x84, 0x84 in all archives except `WRSX01`, which has 0, 0, 0. |

### DrawSettings (14 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u16 | near_distance | Limit for near polygons. See [Visibility](42-world-model.md#visibility). |
| 0x02 | u16 | draw_distance | Limit for all polygons |
| 0x04 | u16 | near_texture_distance | From here on, far textures replace near textures |
| 0x06 | u16 | subdivide_distance | The game can divide polygons nearer than this. 1 to 0x7FF become 0x1000. |
| 0x08 | u16 | fog_levels | Number of fog levels |
| 0x0A | u16 | fog_distance | Distance at which fog starts |
| 0x0C | u16 | press_buttons | Controller buttons that count only in the first frame. The others count while the player holds them. |

### PoolSizes (36 bytes)

Each value is a number of records, unless the description says bytes.

| Offset | Type | Description | Record size |
|---|---|---|---|
| 0x00 | u16 | Animations | 0x10 |
| 0x02 | u16 | Skeleton nodes | 0x74 |
| 0x04 | u16 | Resources | 0x1C |
| 0x06 | u16 | Objects | 0x1B4 |
| 0x08 | u16 | References from objects to resources | 0x0C |
| 0x0A | u16 | Zones | 0x30 |
| 0x0C | u16 | Visible objects | |
| 0x0E | u16 | Characters of text on the screen, minimum 300 | 0x06 |
| 0x10 | u32 | Bytes for states, transitions, lists and collision boxes | |
| 0x14 | u32 | Bytes for the GPU packets of one frame, rounded down to a multiple of 8 | |
| 0x18 | u16 | Depth list entries | 0x08 |
| 0x1A | u16 | Surface marks, such as footprints (guess) | 0x28 |
| 0x1C | u16 | [Collision shapes](B-runtime.md#collision-shape-0xa0-bytes) of objects | 0xA0 |
| 0x1E | u16 | Objects that follow a [path](25-state-movement.md#path) | 0x14 |
| 0x20 | u16 | Active objects | |
| 0x22 | u16 | 0 in all files. Not used. | |

## World section (group 20)

A world section is one part of the level geometry. Each group places one world model.

| Op | Operand | Description |
|---|---|---|
| 24 | u32 offset, u32 size | [World model](42-world-model.md) in member 4 |
| 21 | u32 | Section number |
| 11 | u16[3] | Rotation x, y, z |
| 12 | u32[3] | Scale x, y, z |
| 10 | s32[3] | Position x, y, z |
| 38 | u16 | Depth bias of the player in this section. The game uses only the low byte. 0, except in section 1 of `WVDT01` (0x19) and section 2 of `WFFC01` (0x28). |
| 42 | s8 | 1 in all sections. Not used. |
| 62 | | No effect |

## Data references

These groups only give the location of data. Each operand is `u32 offset, u32 size`.

| Group | Op | Data | Member |
|---|---|---|---|
| 28 | 29, one for each image | [Texture](40-textures.md) (TIM), loaded in this order | 3 |
| 35 | 36 | [Collision mesh](60-collision.md) | 4 |
| 46 | 47 | [Recorded input](73-input.md) | 4 |
| 48 | 49, with 7 pairs | [Text](72-text.md), one pair for each language setting | 3 |

## Example

Draw settings of `WVDT01`:

```
40 1F    near_distance          8000
00 7D    draw_distance          32000
00 14    near_texture_distance  5120
00 10    subdivide_distance     0x1000
10 00    fog_levels             16
00 18    fog_distance           6144
F8 09    press_buttons          0x09F8
```

## Unknown

See [Appendix D](D-unknown.md#level-script).
