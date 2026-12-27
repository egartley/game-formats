# Behavior of objects

Blocks in the [object data](55-objects.md#object-data) that many classes use: enemies, animals, vehicles and invisible helpers.
Appendix F has the fields of each class: [Spyro 1](F1-object-data.md), [Spyro 2](F2-object-data.md), [Spyro 3](F3-object-data.md).

## Layout

### Path

The points that an object goes to. The class selects what `value` means: see [Value of a path point](#value-of-a-path-point).

| Spyro 1 | Spyro 2 | Spyro 3 | Name | Description |
|---|---|---|---|---|
| 0x00 u8 | 0x00 s16 | 0x00 s16 | count | Number of points |
| 0x01 u8 | 0x02 s16 | 0x02 s16 | current | The point that the object goes to |
| 0x06 s16 | | | direction | −1: the numbers go up. 1: they go down. At the end the object starts again |
| | 0x0A s16 | 0x0A s16 | step | 1 or −1. The game adds it to `current`, and starts again at the other end. Some classes change its sign to turn the object |
| | | 0x0C u32 | points | Offset of the points |
| 0x08 | 0x0C | 0x10 | | s32[4] for each point: x, y, z, value |

The object data has an offset to the path. The path is usually behind the fields of the same object, but objects can share one.

### Value of a path point

The functions that move an object along a path do not read `value`. 0 is the usual value: nothing special. These classes read it:

| Class | Meaning |
|---|---|
| **Spyro 1** | |
| 23 (bull), 33 (egg thief) | Speed. 0: the usual speed |
| 159, 161, 293, 294 (thieves, Gnasty Gnorc) | Bits 2 to 11: speed, 0 = the usual speed. Bits 0 to 1: not 0 = it jumps here. The number selects the height |
| **Spyro 2** | |
| 26 (kangaroo) | Bits that select the points where it jumps, or stops (4) |
| 374 (sailing boat) | Speed |
| 97 (Icebuilder), 377 (bird), 441 (hunter) | Not 0: it waits, throws its object, or goes to an object |
| 137 (hunter with a bow) | Number of the next object + 1. 0: none |
| 178 (hippo child) | Bits 0 to 2: 1 = jump, 2 and 4 = other states. Bits 8 to 17: speed of the jump, 0 = 0xA0. Bit 4: he stops, and a new try starts here |
| 196 (calf) | Two points with the same number belong together |
| 264 (thief with a turban) | 0x200, 0x100: jump to the next point, forwards or backwards. 0x400, 0x800: the next or the last point is the number in bits 0 to 7 |
| 361 (creature in a tub) | Number of the object, from 1, at this point |
| 371 (trolley) | A switch: bits 0 to 6 = number of the rail that it goes on. 0x80: to the other side. 0x100: always. 0x200: it leans. Class 268 sets 0x100 when the switch is on |
| 422 (Bombo) | 0: near Spyro he does not go lower than 0x400 above him. Not 0: he uses the height of the point |
| 393 (Shorty) | Bit 17: jump. Bit 18: he stops here |
| 165, 444 (hunter) | 0x1000: end of this part of the way |
| 494 | Bit 0: the object goes to the point with this number next. Other numbers: it jumps. Above 10: speed of the jump |
| 487 (Agent Zero) | Bits 0 to 2: 0 = new speed in bits 8 and up, 1 = jump, 2, 3 and 5 = he stops, in three different ways. Bits 8 to 17 of a jump: its speed, 0 = 0x8C |
| 578 (gemcutter) | Bits 0 to 2: 1 = he stops and talks, 2 = jump, 3 = he waits until Spyro is near, 4 = another state. Bits 8 to 17: speed of the jump, 0 = 0xA0 |
| 460 to 467 | See [Power-up gate](#power-up-gate-spyro-2) |
| 594 (flying saucer), 1046 | Bit 17: it goes on along path number bits 8 to 15, from the point in bits 0 to 7. Bit 16: the same, by chance |
| **Spyro 3** | |
| 9, 11, 44 (path 9C), 70, 222, 249, 305, 317, 432, 527 | Bit 0: jump to the next point. It is the way on which the character leaves |
| 38, 41, 425 (Bianca) | Not 0: a sound |
| 43 (blue Rhynoc), 88, 253, 582 | 1: jump to the next point |
| 44 (Crazy Ed, path 3C) | Bit 0: jump. Bits 1 to 2: 1, 2 = he stops here, 3 = end of the way |
| 103, 379, 552, 560 (racers) | See [Way of a racer](#way-of-a-racer-spyro-3) |
| 117 (hunter) | Not 0: the camera path never starts at this point |
| 126 (Billy), 130 | Bit 0: jump. Bit n, 1 to 9: he stops here for step n of the task. 0x1000: end of the way |
| 135 (Bartholomew) | 1: he jumps to this point. 2 to 5: he stops here for a step of his task |
| 140 (submarine) | Not 0: it does not shoot here. Bit 1: it goes back to state 0 |
| 167 (hummingbird) | Not 0: end of this part of the way |
| 217 (Sun with glasses) | Bit 0: it stops here |
| 61, 374, 576, 605 | Not 0: the next state starts here |
| 230 (thief in a whirlwind) | Bits 8 to 9 not 0: it goes on along the path with this number, from 1, from the point in bits 0 to 7. At a point before the last one only by chance. 1: jump. 0x1000: it waits here for Spyro |
| 243 (Zoe) | Not 0: the camera is free again |
| 282 (snowball) | 1: it rolls, with a sound, and the camera shakes |
| 362 (wolf) | Bit 0: jump. Bits 4 to 19: speed of the jump, 0 = the usual speed. Bit 1: he changes his behavior, once |
| 416 (hunter) | Bit 0: jump |
| 487 (dog) | Not 0: end of the way, he stops |
| 517 (thief in a whirlwind) | Speed. 0: no change |
| 538 | Not 0: the next step starts here |
| 610 (butterfly) | Not 0: it can change to the other path, 08 or 0C, by chance. It goes on from the nearest point |
| 637 (yellow Rhynoc) | 1, 2: animation 0 or 2. 3: he stops |
| 962 (ride in Dino Mines) | Bits 0 to 7: 1, 2 = how it waits. Bits 8 to 15: number of the group of enemies |
| 978 (slide) | 0: the usual speed. 1: twice this speed |

### Values that have no effect

In these classes `value` is not always 0, but no code reads it.

| Class | Why it is there |
|---|---|
| **Spyro 1** | |
| 184, 186, 286 | Copy of a path of class 33 |
| 100, 101 | Copy of a path of class 293 or 294 |
| 162 | 2 or 3 at one point. Not known |
| **Spyro 2** | |
| 80 | Copy of a path of class 97 |
| 182 | Copy of a path of class 178 |
| 192 | Copy of a path of class 196 |
| 392 | Copy of a path of class 393 |
| 33, 35, 53, 94, 102, 119, 138, 181, 187, 496 | Not known |
| **Spyro 3** | |
| 518, 667 | Point of the race where the object goes away. The code uses the same number in the object data (08, 24) |
| 584 (thief in a whirlwind) | Number of a point on the other path (04, 0C). The code does not use it, and uses only path 04 |
| 136, 154, 189, 316, 468, 505, 999 | Not known |

Each object has its own copy of a path, with all the values, also if its class does not use them.

### Way of a racer (Spyro 3)

The classes 103, 379, 552 and 560 follow one main path. Other paths leave it and come back. `value` has four parts:

| Bits | Description |
|---|---|
| 0 to 7 | Point of the new path |
| 8 to 15 | Number of the new path. If bits 0 to 15 are 0, the racer stays on its path. In class 560 number 0 is also "no change" |
| 16 to 20 | Number of the trick that starts here. 0: none. In class 379 bits 16 to 21 |
| 24 to 31 | Not 0: speed. Class 379 adds twice the number to its speed |

Classes 103 and 552 leave the path by chance. At the last point they always do. The number selects the field with the path: path n is at 0x4C + 4n
(379, 552), 0x384 + 4n (560) or 0x148 + 4n (103). In class 560 the paths at 0xBC to 0xCC have only the number of the trick.

### Home

`s32 x, y, z`: the start position of the object. It goes back there, or it does not go too far from it. The [respawner](56-items.md#respawner)
puts a small animal back there. So it is the first field of these classes.

### Box

See [Box](56-items.md#box). Most enemies attack or wake up when Spyro is in a box. The half length 0 means that there is no box.
In Spyro 3 the code can also test the height.

### Fence, Spyro 2 and Spyro 3

An area with corners, seen from above. Enemies attack Spyro only inside it, or an object cannot leave or enter it.
The object data has an offset to the fence. Behind the header is one record of 28 bytes for each wall.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8 | side | 0: the function that finds a wall works for an object that stays outside. 1: for an object that stays inside. The test of a point does not use it |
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
All fences with `side` 1 are clockwise.

### Wander, Spyro 1 (32 bytes)

Small animals that walk around their home and run from Spyro.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[3] | home | |
| 0x0C | u8 | speed | Position units for each step |
| 0x0D | u8 | turn | Turn for each step, 256 is one turn |
| 0x0E | u8 | radius | Distance to walls |
| 0x0F | u8[2] | time | Shortest and longest time between two turns |
| 0x11 | u8[2] | angle | Smallest and largest turn |
| 0x13 | u8 | distance | × 1024: farther from home than this, the animal goes back |
| 0x14 | u8 | zigzag | 0 in all files. Largest angle of a swing to both sides while it walks. 0: none |
| 0x15 | u8 | zigzag_step | 0 in all files. Change of the swing in each step |
| 0x17 | u8 | timer | 0 in the file. Time to the next turn |
| 0x18 | u8 | angle_now | 0 in the file. The angle to which it turns |
| 0x19 | u8 | zigzag_side | 0 in all files. The change is `zigzag_step` × this value |
| 0x1A | u8 | fear | × 1024: closer than this, it runs from Spyro. 0: only closer than 1100 |
| 0x1B | u8 | runs | 0 in the file. 1: it runs from Spyro until the next turn |
| 0x1C | u8 | calm | 0 in the file. After it turns to its home or away from a wall, `fear` has no effect for 20 steps |
| 0x1D | u8 | free | 0 in the file. While it is not 0, it goes through other objects, for 6 steps after it hit one |
| 0x1E | s16 | zigzag_angle | 0 in the file. Present swing |

Byte 0x16 is not used. No animal of the game swings: `zigzag` is 0 in all files, and no code sets it. The code would also not swing correctly,
because it reads `zigzag_side` without a sign.

### Wander, Spyro 2 (20 bytes) and Spyro 3 (24 bytes)

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32[3] | home | |
| 0x0C | s16 | radius | Distance to walls |
| 0x0E | u8 | state | 0 in the file |
| 0x0F | u8 | timer | 0 in the file. Time to the next turn |
| 0x10 | u8 | speed | Position units for each step |
| 0x11 | u8 | turn_step | Turn for each step, 256 is one turn |
| 0x12 | u8 | distance | × 16: farther from home than this, the animal goes back |
| 0x13 | u8 | angle | The angle to which it turns. The file has the angle at the start |
| 0x14 | u8[2] | time | Only Spyro 3: shortest and longest time between two turns. In Spyro 2 the time is 30 to 90 |

At each turn the angle changes by −32 to 32. Closer to Spyro than 4096, the animal turns away from him.

### Hit block, Spyro 3 (24 bytes)

How an enemy or an object flies away after a hit. The class starts it with a speed, then the block changes in each step.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | start_z | 0 in the file: the game writes the z of the object at the first step. 200 below it, the game sets `depth` of the object to −1 |
| 0x04 | s16 | speed | Speed over the ground. 260 in most files, but the start of the hit replaces it |
| 0x06 | s16 | speed_up | Speed up. 120 in most files, but the start of the hit replaces it |
| 0x08 | s16 | effect | Class of the splash that it makes when it falls into water, usually 412. −1: none |
| 0x0A | s16 | radius | Distance to walls and objects, usually 300. If it is not 0 and less than `speed`, the game uses `speed` + 8 |
| 0x0C | u16 | flags | See [Movement flags](#movement-flags-spyro-3). 1 in all files |
| 0x0E | u8 | loss | The speed gets smaller by this in each step, usually 12 |
| 0x0F | u8 | gravity | The speed up gets smaller by this in each step, usually 16. The fastest fall is 260 |
| 0x10 | u8 | in_water | 0 in the file. 1: it fell into water. `gravity` is then a quarter, and the speed down is at most 90 at that moment |
| 0x11 | u8 | angle | 0 in the file. Direction, 256 is one turn |
| 0x12 | u8 | effect_scale | `scale` of the splash, usually 32 |
| 0x13 | u8 | row | Not 0: it plays several animations, one after the other |
| 0x14 | u8 | first | First animation of the row |
| 0x15 | u8 | current | Present animation of the row |
| 0x16 | u8 | timer | Time to the end |
| 0x17 | u8 | turn | 0 in all files. The start of some hits writes a random value. How the object turns in each step, see below |

`turn` has two parts. Each part turns the object by twice its number in each step (256 is one turn):

| Bits | Angle | Turn forwards | Turn backwards |
|---|---|---|---|
| 4 to 7 | Second byte of `angles` | Bit 7 is 0: 2 × bits 5 to 6 | Bit 7 is 1: 2 × bits 5 to 7 (8 to 14) |
| 0 to 3 | Third byte of `angles` | Bit 3 is 0: 2 × bits 0 to 1 | Bit 3 is 1: 2 × bits 0 to 1 |

At a wall the object turns to go along the wall, and its speed is halved. The same happens at another object. But a basket, a vase or a TNT vase
(classes 200, 201, 207) gets a hit from it.

### Movement flags, Spyro 3

The functions that move an object over the ground take these flags from the class. The hit block has them in its data.

| Bit | Value | Description |
|---|---|---|
| 0 | 0x1 | The tests for walls and objects are 300 + radius higher, so small steps do not stop the object |
| 1 | 0x2 | At another object it slides. Without the bit it stops |
| 2 | 0x4 | It follows the height of the ground, at most 250 in each step |
| 4 | 0x10 | It stops if the ground at the new place is more than 400 higher or lower |
| 5 | 0x20 | At a wall it slides. Without the bit it stops |
| 6 | 0x40 | It stops at a slope that is steeper than about 58 degrees |
| 9 | 0x200 | It stops if the ground at the new place is more than 200 higher |
| 10 | 0x400 | It also tests the line from the old to the new place |
| 12 | 0x1000 | It takes the z of the new place |
| 13 | 0x2000 | It does not go below 0x400 in x, y or z. The hit block always sets it |
| 14 | 0x4000 | No test for other objects |
| 15 | 0x8000 | Hit block only: at the ground it jumps up again with 2/3 of its speed, if it is not less than 2 × `gravity` |

The move does not read bits 3, 7, 8 and 11.

### Flight block, Spyro 3 (16 bytes)

For objects that fly or swim along a path in all directions. The [path](#path) is in another field.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s16 | pitch | Direction up and down, 4096 is one turn. −1: the game takes the angles of the object |
| 0x02 | s16 | yaw | Direction, 4096 is one turn |
| 0x04 | s16 | speed | Position units for each step |
| 0x06 | s16 | turn | Largest turn for each step |
| 0x08 | s16 | pitch_speed | Present turn up and down |
| 0x0A | s16 | yaw_speed | Present turn |
| 0x0C | s16 | reach | Closer than this to a point, the object goes to the next point |
| 0x0E | u16 | skip | Not 0: a point behind the object is skipped |

### Power-up gate, Spyro 2

The classes 460 to 467: two pyramids that give Spyro a power for a short time. The classes are different only in their look.
Each defeated enemy with a value in `difficulty` gives its spirits to the gate. The gate opens when there are enough of them.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | path_count | |
| 0x04 | u32[path_count] | paths | Offsets of the [paths](#path) of the spirits. If the `value` of the last point is −1, the path ends at the gate, and the game puts this point there. Else the spirit goes on along path `value` & 0xFF from point `value` >> 8. |
| 0x58 | u32 | time | Duration in frames. Kind 1: a counter of the game. Kind 5: start speed of the jump upwards. 0: 0x1900 |
| 0x60 | u32 | kind | See the table |
| 0x64 | u32 | needed | Number of spirits. The game shows it at the gate |

The bytes between the paths and 0x58 are 0. The `content` of the object is the class of the picture in the gate:

| kind | content | Power | Levels |
|---|---|---|---|
| 0 | 11 | Invincibility: nothing hurts Spyro, also not lava | Skelos Badlands, Shady Oasis |
| 1 | 12 | Supercharge | Idol Springs, Hurricos, Fracture Hills, Robotica Farms |
| 2 | 13 | Superfly | Glimmer, Crystal Glacier, Magma Cone, Metropolis |
| 3 | 15 | Superflame | Aquaria Towers, Sunny Beach, Zephyr, Scorch |
| 4 | | An object of class 14 in the mouth of Spyro | None |
| 5 | 19 | One high jump, at once | Colossus, Breeze Harbor, Mystic Marsh |
| 7 | 20 | Superfreeze | Cloud Temples |
| 10 | 15 | Superflame without a time limit | Dragon Shores |

### Power-up gate, Spyro 3

Class 460. It is always open: there are no spirits.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u32 | time | Duration in frames |
| 0x04 | u32 | pause | 0 in the file. The gate is off for this time |
| 0x08 | u32 | kind | See the table |

| kind | Power | Levels |
|---|---|---|
| 0 | Invincibility: nothing hurts Spyro | Evening Lake Home, Lost Fleet |
| 1 | Supercharge | None |
| 2 | Superfly | Sunrise Spring Home, Cloud Spires, Crystal Islands |
| 3 | Superfire | Midday Garden Home, Bamboo Terrace, Charmed Ridge |
| 10 | Superfire without a time limit | None |
| 11 | The powers of 2 and 3 together | Fireworks Factory, Super Bonus Round |

On the difficulty easy, superfly is 120 frames longer until the task of the level is done.

### Portal, Spyro 3

Class 988, an object of its own. The [portal](44-portals.md) of the level data has the view.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | level | [Level number](11-wad.md#entry-numbers) |
| 0x04 | s32 | both_sides | 1: it is visible from both sides |
| 0x08 | s32 | eggs | Eggs that open it. 0: none |
| 0x0C | s32 | price | Number of the price of Moneybags. −1: none |
| 0x10 | s32 | animation | [Ground animation](42-ground-animation.md) that starts when it opens. −1: none |

### Gate of a sublevel, Spyro 3

Class 1022. There is one on each side of the way.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | Box | enter | Spyro goes to the other sublevel here |
| 0x18 | Box | zone | In this box the game loads the other sublevel |
| 0x30 | s32 | other_gate | Object, the gate in the other sublevel |
| 0x34 | s32 | to | Number of the other sublevel. 0: the main part |
| 0x38 | s32 | enter_height | Height of box `enter` |
| 0x3C | s32 | zone_height | Height of box `zone` |
| 0x40 | s32 | from | Number of its own sublevel |
| 0x44 | s32 | state | State of Spyro after the change. 0: 3 (he falls). 1: 7. Only in the gates of Cloud Spires that lead to sublevel 2 |
| 0x48 | s32 | flag | Number of a byte in the block at 0x80071570, which is part of the saved game. If it is 0, Spyro comes out in front of the playable character at the gate, who then talks to him. −1: none. Only gates that lead back to the main part have one |

### Breakable part of the level, Spyro 3 (0x28 bytes)

Class 999. It waits until Spyro hits a breakable [surface](60-collision.md). Then it makes the pieces and shows the broken part.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | s32 | surface | Number of the surface |
| 0x04 | s32 | animation | [Ground animation](42-ground-animation.md) that shows the broken part |
| 0x08 | s32 | hits | The attacks that break it, bits as in `hits` of the object. −1: all |
| 0x0C | s16 | class | Class of the pieces. −1: none |
| 0x0E | s16 | count | Number of the pieces |
| 0x10 | s32 | kind | 0: fragments that fly away. 1: objects at `points`. 2: one object for each point of `path` |
| 0x14 | s32 | points | Offset of the points: s32[3] for each piece |
| 0x18 | s32 | way | 1: the part breaks when Spyro comes down on it in state 0xF, not by a hit. 2: as 0. Only in entry 118 |
| 0x1C | s32 | path | Offset of a path, for `kind` 2 |
| 0x20 | s32 | sound | Common sound. −1: none |
| 0x24 | s32 | after_egg | 1: it is already broken when Spyro has the first egg of the level |

### Texture of a beam, Spyro 2 and Spyro 3 (8 bytes)

Beams of light, for example of the bosses, are drawn as a strip of translucent faces. The record is the start of a
[texture](40-textures.md) of the ground. The object data of an attacker often has the textures, and the objects of its attacks use them.

| Offset | Type | Name | Description |
|---|---|---|---|
| 0x00 | u8[2] | u0, v0 | First corner |
| 0x02 | u16 | clut | Palette |
| 0x04 | u8[2] | u1, v1 | Opposite corner |
| 0x06 | u16 | page | Texture page. Bit 15: translucent |

### Single fields

| Name in Appendix F | Description |
|---|---|
| object | Number of another object of the scene. −1: none. Example: the object that must be gone first, or that starts to move |
| animation | `group` of [ground animations](42-ground-animation.md) that the object starts or stops |
| range | Distance to Spyro, × 1024 position units |
| limit | A value that the code compares with a distance, a time or a count |
| timer | The code counts it down, in frames |
| sound | Number of the sound that the object plays now. −1: none |
| mode | The code has a case for each value |
| flags | Bits |
| counter | Counter on the screen, for example the hits that an enemy can take. −1: none |
| group | Number of a [group](55-objects.md#groups) |
| pointer | Offset of other data, for example a path of another object or a counter for a group |

## Rules

- Spyro 1: an object is active in the same way as in the [other games](55-objects.md#active-objects).
- When an object gets a hit, it tells the objects of its [group](55-objects.md#groups) by their `state`.
