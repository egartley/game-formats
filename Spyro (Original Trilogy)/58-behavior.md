# Behavior of mobys

This page describes the blocks in the [moby data](55-mobys.md#moby-data) that many classes use: enemies, animals, vehicles and invisible helpers.
Appendix F has the fields of each class: [S1](F1-moby-data.md), [S2](F2-moby-data.md), [S3](F3-moby-data.md).

| Subpage | Subject |
|---|---|
| [30 Values of path points](30-path-values.md) | What a class does at a point of its path, ways of the racers |
| [31 Gates, portals and breakable parts](31-gates.md) | Data of these mobys |

Speeds are in position units for each step. A normal step is 1/30 second. When a step takes longer, most functions multiply the speed by 1.5 or 2.

## Layout

### Path

The points that a moby goes to.

| S1 | S2 | S3 | Name | Description |
|---|---|---|---|---|
| 0x00 u8 | 0x00 s16 | 0x00 s16 | count | Number of points |
| 0x01 u8 | 0x02 s16 | 0x02 s16 | current | Number of the point that the moby goes to |
| 0x06 s16 | | | direction | −1 if the numbers of the points go up, 1 if they go down. At the end the moby starts again |
| | 0x0A s16 | 0x0A s16 | step | 1 or −1. The game adds it to `current`, and starts again at the other end. Some classes change its sign to turn the moby |
| | | 0x0C u32 | points_offset | Offset of the points |
| 0x08 | 0x0C | 0x10 | points | s32[4] for each point: x, y, z, `value` |

The moby data has an offset to the path. The path is usually behind the fields of the same moby, but mobys can share one.

The class selects what `value` means: see [Values of path points](30-path-values.md).

### Home

`s32 x, y, z`: the start position of the moby. It goes back there, or it does not go too far from it. The [respawner](56-items.md#respawner)
puts a small animal back there. So it is the first field of these classes.

### Box

See [Box](56-items.md#box). Most enemies attack or wake up when Spyro is in a box. If the half length is 0, there is no box.
In S3 the code can also test the height.

### Fence, S2 and S3

An area with corners, seen from above. Enemies attack Spyro only inside it, or a moby cannot leave it or enter it.
The moby data has an offset to the fence. Behind the header is one record of 28 bytes for each wall.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | side | 1 for a moby that stays inside, 0 for a moby that stays outside. Only the function that finds a wall uses it, not the test of a point |
| 0x01 | u8 | count | Number of walls |
| 0x02 | s16 | radius | Distance from the center to the farthest corner. A point farther away is not in the area |
| 0x04 | s32[2] | center | x, y |

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[2] | size | x, y from this corner to the next one |
| 0x08 | s32[2] | corner | x, y |
| 0x10 | s32[2] | normal | Direction of the wall, turned by a quarter to the right. 1024 = 1 |
| 0x18 | s32 | distance | −(corner · normal) |

The last wall ends at the first corner. With the corners in clockwise order, the normals point into the area.
All fences with `side` 1 are clockwise. With `side` 0 the function finds a wall only if the corners are in counterclockwise order. In S3 most fences
with `side` 0 are clockwise: only the test of a point works with them.

### Wander, S1 (32 bytes)

Small animals that walk around their home and run from Spyro.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[3] | home | See [Home](#home) |
| 0x0C | u8 | speed | Position units for each step |
| 0x0D | u8 | turn | Largest turn for each step. 256 is one turn |
| 0x0E | u8 | radius | Distance to walls |
| 0x0F | u8[2] | time | Shortest and longest time between two turns, in steps |
| 0x11 | u8[2] | angle | Smallest and largest change of the angle at a turn. The direction is random |
| 0x13 | u8 | distance | `distance` × 1024 is a distance. When the animal is farther from home than this, it goes back |
| 0x14 | u8 | zigzag | 0 in all files. Largest angle of a swing to both sides while the animal walks, or 0 if it does not swing |
| 0x15 | u8 | zigzag_step | 0 in all files. Change of the swing in each step |
| 0x17 | u8 | timer | 0 in the file. Steps to the next turn |
| 0x18 | u8 | angle_now | 0 in the file. The angle to which it turns |
| 0x19 | u8 | zigzag_side | 0 in all files. The change is `zigzag_step` × this value |
| 0x1A | u8 | fear | `fear` × 1024 is a distance. The animal runs from Spyro when he is closer than this. It always runs when he is closer than 1100 |
| 0x1B | u8 | runs | 0 in the file. 1 while it runs from Spyro, until the next turn |
| 0x1C | u8 | calm | 0 in the file. Steps in which `fear` has no effect: 20 after the animal turns to its home or away from a wall |
| 0x1D | u8 | free | 0 in the file. Steps in which the animal goes through other mobys: 6 after it hit one |
| 0x1E | s16 | zigzag_angle | 0 in the file. Present swing |

The game does not use byte 0x16. No animal of the game swings: `zigzag` is 0 in all files, and no code sets it. The code would also not swing correctly,
because it reads `zigzag_side` without a sign.

### Wander, S2 (20 bytes) and S3 (24 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[3] | home | See [Home](#home) |
| 0x0C | s16 | radius | Distance to walls |
| 0x0E | u8 | state | 0 in the file. See the next table |
| 0x0F | u8 | timer | 0 in the file. Time to the next turn, in 1/60 second |
| 0x10 | u8 | speed | Position units for each step |
| 0x11 | u8 | turn_step | Largest turn for each step. 256 is one turn |
| 0x12 | u8 | distance | `distance` × 16 is a distance. When the animal is farther from home than this, it goes back |
| 0x13 | u8 | angle | The angle to which it turns. The file has the angle at the start |
| 0x14 | u8[2] | time | Only S3: shortest and longest time between two turns, in 1/60 second. In S2 the time is 30 to 90 |

| `state` | Description |
|---|---|
| 0 | The animal selects a new angle and a new time, then `state` is 1 |
| 1 | It walks until the time is over, then `state` is 0 |
| 2 | S2: it stands and turns to `angle`, then `state` is 1 |
| 3 | S2: it hit another moby. It turns to `angle` with half its speed, then `state` is 1 |

At each turn the angle changes by −32 to 32. When the animal is closer to Spyro than 4096, it turns away from him.

### Hit block, S3 (24 bytes)

How an enemy or another moby flies away after a hit. The class starts it with a speed, then the block changes in each step.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | start_z | 0 in the file: the game writes the z of the moby at the first step. When the moby is more than 200 below it, the game sets `depth` of the moby to −1 |
| 0x04 | s16 | speed | Speed over the ground. 260 in most files, but the start of the hit replaces it |
| 0x06 | s16 | speed_up | Speed up. 120 in most files, but the start of the hit replaces it |
| 0x08 | s16 | effect | Class of the splash that it makes when it falls into water, usually 412. −1 if there is no splash |
| 0x0A | s16 | radius | Distance to walls and mobys, usually 300. If it is 0, there is no test. If it is not 0 and less than `speed`, the game uses `speed` + 8 |
| 0x0C | u16 | flags | See [Movement flags](#movement-flags-s3). 1 in all files |
| 0x0E | u8 | loss | The speed gets smaller by this in each step, usually 12 |
| 0x0F | u8 | gravity | The speed up gets smaller by this in each step, usually 16. The fastest fall is 260 |
| 0x10 | u8 | in_water | 0 in the file. 1 if the moby fell into water. At that moment the game divides `gravity` by 4 and limits the speed down to 90 |
| 0x11 | u8 | angle | 0 in the file. Direction, 256 is one turn |
| 0x12 | u8 | effect_scale | `scale` of the splash, usually 32 |
| 0x13 | u8 | row | Not 0 if the moby plays three animations, one after the other. See below |
| 0x14 | u8 | first | First animation of the row |
| 0x15 | u8 | current | Present animation of the row |
| 0x16 | u8 | timer | Time to the end, in 1/60 second, or 0 if the time has no limit |
| 0x17 | u8 | turn | 0 in all files. The start of some hits writes a random value. How the moby turns in each step. See below |

With `row`, the moby plays animation `first` once. Then it plays the next one until it falls to the ground, and then the last one once. Without `row`
the movement ends when the animation ends.

`turn` has two parts. Each part turns the moby by twice its number in each step (256 is one turn):

| Bits | Angle | Turn forward if the upper bit is 0 | Turn backward if the upper bit is 1 |
|---|---|---|---|
| 4 to 7 | Second byte of `angles` | 2 × bits 5 to 6 | 2 × bits 5 to 7 (8 to 14) |
| 0 to 3 | Third byte of `angles` | 2 × bits 0 to 1 | 2 × bits 0 to 1 |

The game does not read bits 2 and 4.

At a wall the moby flies back like a ball: the angle to the wall stays the same. Its speed is halved. The same happens at another moby. But a basket, a vase or a TNT vase
(classes 200, 201, 207) gets a hit from it.

### Movement flags, S3

The functions that move a moby over the ground take these flags from the class. The hit block has them in its data.

| Bit | Value | Description |
|---|---|---|
| 0 | 0x1 | The tests for walls and mobys are 300 + radius higher, so small steps do not stop the moby |
| 1 | 0x2 | At another moby it slides. Without the bit it stops |
| 2 | 0x4 | It follows the height of the ground, at most 250 in each step |
| 4 | 0x10 | It stops if the ground at the new place is more than 400 higher or lower |
| 5 | 0x20 | At a wall it slides. Without the bit it stops |
| 6 | 0x40 | It stops at a slope that is steeper than about 58 degrees |
| 8 | 0x100 | Only on a path: the moby reaches a point only if the height is also closer than the limit |
| 9 | 0x200 | It stops if the ground at the new place is more than 200 higher |
| 10 | 0x400 | It also tests the line from the old to the new place |
| 12 | 0x1000 | It takes the z of the new place, if bit 2 is 0 |
| 13 | 0x2000 | It does not go below 0x400 in x, y or z. The hit block always sets it |
| 14 | 0x4000 | No test for other mobys |
| 15 | 0x8000 | Hit block only: at the ground it jumps up again with 2/3 of its speed, if it is not less than 2 × `gravity` |
| 16 | 0x10000 | The speed stays the same when a step takes longer |
| 17 | 0x20000 | Only on a path: the moby skips a point that is more than a quarter turn away from its direction |

The game does not read bits 3, 7 and 11.

### Flight block, S3 (16 bytes)

For mobys that fly or swim along a path in all directions. The [path](#path) is in another field.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | pitch | Direction up and down, 4096 is one turn. −1 if the game takes both directions from `angles` of the moby |
| 0x02 | s16 | yaw | Direction, 4096 is one turn |
| 0x04 | s16 | speed | Position units for each step |
| 0x06 | s16 | turn | Largest turn for each step. 4096 is one turn |
| 0x08 | s16 | pitch_speed | Present turn up and down |
| 0x0A | s16 | yaw_speed | Present turn |
| 0x0C | s16 | reach | Distance in position units. When the moby is closer to a point than this, it goes to the next point |
| 0x0E | u16 | skip | Not 0 if the moby skips a point that is more than a quarter turn away from its direction |

### Texture of a beam, S2 and S3 (8 bytes)

Beams of light, for example of the bosses, are drawn as a strip of translucent faces. The record is the start of a
[texture](40-textures.md) of the ground. The moby data of an attacker often has the textures, and the mobys of its attacks use them.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[2] | u0, v0 | First corner |
| 0x02 | u16 | clut | Palette |
| 0x04 | u8[2] | u1, v1 | Opposite corner |
| 0x06 | u16 | page | Texture page. Bit 15: translucent |

## Rules

- When a moby gets a hit, it tells the mobys of its [group](55-mobys.md#groups) by their `state`.
